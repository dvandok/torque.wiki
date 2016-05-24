I've spend several days on a bug chase in Torque 4.2.10. It was a
worthy adversary, but thanks to the unique scale of our production
set-up it could not hide for very long. The following is a
distillation of the notes taken along the way.

# Prelude

The preparations to move from the ancient (but proven) Torque
2.3.8 to a new 4.2.10 installation had taken a very long time,
mostly because of a plan to add some functionality for using Linux
*cgroups* to isolate the user jobs. I had been playing around with
that on a miniature installation until I was confident that it
would work. The other reason it had taken longer than I wanted was
because of the anxiety of changing a 4000+ core production facility
that has a 90+ percent occupancy at all times, operating as a
partner in CERN's WLCG collaboration for high-throughput grid
computing. Some of that anxiety was due to the high number of local
odds and ends for monitoring, accounting and the like, that were
tailor made for the old system and probably needed to be updated.

After some deliberation the plan was to ease into the new installation
by adding a second head node and piecemeal transitioning worker
nodes. If all went smoothly the entire transition would last only a
week, two at the most.

The way the grid systems work is that worldwide incoming users go
through a front end node called a Compute Element, from which jobs
are submitted to the Torque head node. As long as none of our four
CEs pointed to the new Torque installation, it was going to be very
quiet. That would change the moment I reconfigured our first CE to
start submitting to `korf`, the Torque 4 head node. A dozen or so
worker nodes were ready to accept incoming work.

Almost as soon as I flipped the switch, the `pbs_server` process
crashed with a segmentation violation.

A good number of jobs had come in and were started. I restarted the
server. It crashed again. Restarted again a few times. More jobs
came in. After a while all the nodes were full of work and the
queue had a few hundred more waiting. The server stayed up. But
after a while it would crash again.

# Finding the first bug

A segmentation violation is always a bug, as simple as that. The
big question was why we were bitten by this one and others
weren't. That is still an open question.

Segmentation violations are a mixed blessing for debugging. On the
one hand, they are easy to trap in a debugger; on the other hand,
the memory corruption that leads to the violation could happen much
sooner in the execution and that trail may have gone cold by the
time the debugger comes into action.

By this time I had learned that I could trigger the bug by deleting
jobs with `qdel` that had failed to run earlier and were now for
some reason blocking the starting of more jobs. In retrospect this
makes sense as the problem ultimately has to do with job starts,
something I was not yet aware of at that moment. I restarted the
server in the foreground under control of `gdb`, cranked the
logging all the way up to 7

    qmgr -c 'set server log_level = 7'

and started deleting hanging jobs.

As soon as the SEGV happened I looked at the backtrace. The smoking
gun was a `strdup()` call with a NULL pointer argument. This was
happening when the server tried to run a job, that apparently had a
flag set on it that indicated that the files were already staged
in, but did not have the `exec_host` attribute set, which according
to the comments in the code should not happen.

Going through the server log file looking for the job that was
involved in the crash, I found earlier mentions where indeed it had
been scheduled, and the files were indeed staged. Logging onto the
worker node in question I did find the staged job file, but oddly
it was owned by root (where other job files were owned by the
submitting user, `atlb000` and such). The logging further showed
that actually running the job had gone wrong because of a
miscommunication between the server and the mom, often after
several successful attempts with other jobs within the same second
(the log doesn't have sub-second time resolution).

As this finding showed some promise I went through the code looking
for hints with regards to the `exec_host` attribute. Sure enough,
the logging also mentioned a couple of calls to the `free_nodes`
function which removes the slot assignments on the worker nodes
from the job, because it had failed to start. One of the calls came
from a function `release_node_allocation`, which goes on to clear
the `exec_host` but doesn't clear the `StagedIn` flag.

It wasn't long after that I wrote two small patches to

1.  [safeguard against calling `strdup()` on a NULL pointer](https://github.com/adaptivecomputing/torque/commit/e70a03e0f60b4ccd7addb7606031256239f667dd) and
2.  [clear](https://github.com/adaptivecomputing/torque/commit/848a5e0cadfd0a16496e34c19b269973c660e744) [the `StagedIn` flag along with the `exec\_host` attribute](https://github.com/adaptivecomputing/torque/commit/a4cb5bcde7131ee4a0aef81c5946ef92c32a7a25).

That would put a stop to the crashes once and for all.

# The bug behind the bug

We were not out of the woods yet. Even though the server would stay
up, there was an alarming number of jobs failing to start due to
the aforementioned communication error.

This is what's seen on the mom:

    05/12/2016 14:15:10;0080;   pbs_mom.40298;Req;dis_request_read;decoding command ReadyToCommit from PBS_Server
    05/12/2016 14:15:10;0008;   pbs_mom.40298;Job;mom_process_request;request type ReadyToCommit from host korf.nikhef.nl received
    05/12/2016 14:15:10;0008;   pbs_mom.40298;Job;mom_process_request;request type ReadyToCommit from host korf.nikhef.nl allowed
    05/12/2016 14:15:10;0008;   pbs_mom.40298;Job;mom_dispatch_request;dispatching request ReadyToCommit on sd=10
    05/12/2016 14:15:10;0008;   pbs_mom.40298;Job;323387.korf.nikhef.nl;ready to commit job
    05/12/2016 14:15:10;0008;   pbs_mom.40298;Job;323387.korf.nikhef.nl;ready to commit job completed
    05/12/2016 14:15:10;0080;   pbs_mom.40298;Req;dis_request_read;decoding command Disconnect from PBS_Server
    05/12/2016 14:15:10;0080;   pbs_mom.40298;Req;dis_request_read;decoding command Connect from 
    05/12/2016 14:15:10;0080;   pbs_mom.40298;Req;dis_request_read;No support for requested service: 0 from 
    05/12/2016 14:15:10;0080;   pbs_mom.40298;Req;req_reject;Reject reply code=15005(Unknown request MSG=cannot decode message), aux=0, type=Connect, from @
    05/12/2016 14:15:10;0002;   pbs_mom.40298;node;close_conn;Closing connection 10 and calling its accompanying function on close

The corresponding logging on the server:

    05/12/2016 14:15:12;0008;PBS_Server.31867;Job;323387.korf.nikhef.nl;Job Run at request of root@korf.nikhef.nl
    05/12/2016 14:15:12;0002;PBS_Server.31858;Job;323385.korf.nikhef.nl;child reported success for job after 0 seconds (dest=wn-mars-048.farm.nikhef.nl), rc=0
    05/12/2016 14:15:12;0001;PBS_Server.31899;Svr;PBS_Server;LOG_WARNING::Unknown request (15005) in send_job_work, send_job commit failed, rc=15005 (Unknown request: Unknown request MSG=cannot decode message)
    05/12/2016 14:15:12;0001;PBS_Server.31899;Svr;PBS_Server;LOG_CRITICAL::Unknown request (15005) in send_job_work, child failed in commit request for job 323387.korf.nikhef.nl
    05/12/2016 14:15:12;0002;PBS_Server.31899;Job;323387.korf.nikhef.nl;child reported failure for job after 0 seconds (dest=wn-mars-048.farm.nikhef.nl), rc=-2
    05/12/2016 14:15:12;0008;PBS_Server.31899;Job;323387.korf.nikhef.nl;unable to run job, MOM rejected/timeout
    05/12/2016 14:15:12;0002;PBS_Server.31899;Req;dis_reply_write;DIS reply failure, -1
    05/12/2016 14:15:12;0008;PBS_Server.31899;Job;323387.korf.nikhef.nl;unable to run job, send to MOM '194.171.101.177' failed

Since there are often multiple requests coming in at the same time
it's hard to pick apart what's what. For instance, the Disconnect
request on the 7th line in the mom logs is probably innocuous. But
what is not right is the Connect request right thereafter. Although
a connect request seems innocent, it is in fact utterly out of
place as they are not used anywhere. The code for Connect is '0'
which is a hint something else may be going on. The lines after
that show that further data in the request is not filled in, such
as the user and host (hence the lonely '@' sign).

# Checking out mom

At this point it may be worth mentioning that I spent a couple of
days fruitlessly homing in on the communication error on the mom
side. I suspected that in some cases data would not be immediately
available for reading, leading to `EAGAIN` errors and subsequently
to malformed input. But that was not the case at all. The strange
'Connect' message was really coming from the server, which became
clear when I made the mom print all incoming message data on
`stderr`.

I added logging code to the Torque library and installed it on
on of the worker nodes.

    export LD_LIBRARY_PATH=/root/torquedebug:
    ln -s libtorque.so.2.0.0 libtorque.so.2
    PBSDEBUG=1 /root/torquedebug/pbs_mom -q -d /var/lib/torque 2>&1 | tee torquedebug

The debugging stream gave some insights once the problem manifested itself:

    going to decode request header, current lead =
    +22+592+10PBS_Server
    trying to read 54 bytes from socket 8
    (I got 54 bytes from 8)
    going to decode request header, current lead =
    +2+62+10PBS_Server+1+22+221527592.korf.nikhef.nl+0+0
    trying to write 10 bytes to socket 8 (wrote 10)
    trying to read 10 bytes from socket 8
    (I got 10 bytes from 8)
    going to decode request header, current lead =
    +2+0+0+1
    trying to write 60 bytes to socket 8 (wrote 60)
    trying to read 607 bytes from socket 8

In order to pick apart the strings with all the pluses in them it's
useful to understand the DIS protocol (Data Is Strings). It is
explained in the [source code](https://github.com/adaptivecomputing/torque/blob/master/src/lib/Libdis/disrsi.c). Note that the first `+2` is already
read before the above lines were printed; it represents the
protocol number and it is always 2. The next `+2` represents the
protocol version which is also 2, so every communication string
starts this way. 

The first message is then followed by `2+59` which indicates the request type (59)
which is a Disconnect.

The next line has `+6` so the the request type is 6 (DeleteJob). It
contains who made the request (`PBS_server`) and the job id
(1527592.korf.nikhef.nl).

The next request header reads just `+2+0+0+1`, so it decodes as a
request type 0 (Connect) without any additional data.

This proved that there actually was a stray connect request coming
in from the server. So it was back to the server for further
debugging.

# Requests are replies?

The same strategy for producing debugging output applies to the
server.

    export LD_LIBRARY_PATH=/root/torquedebug:
    PBSDEBUG=1 ./pbs_server -d /var/lib/torque 2>&1 | tee pbslog

This showed some interesting lines such as:

    TCP write of 10 bytes (+2+2+0+0+1) [sock=10] failed, errno=9 (Bad file descriptor)

These lines corresponded with the server log:

    PBS_Server.31899;Req;dis_reply_write;DIS reply failure, -1

Notice how this DIS reply looks remarkably like the bad requests
on the mom. Picking apart the code for `reply_ack` makes clear that
this is precisely what is going on. There is a line like this in
the logs for every time a job get started. The bad file descriptor
indicates that the file descriptor was already closed at that
time.

Grepping through the code for `reply_ack` shows myriad places where
this function is called, so I had to look closer. I had a hunch
this related to running jobs so I zoomed in on `req_runjob.c`.

The `req_runjob()` function receives a `batch_request` structure
pointer which holds the data concerning the job to start. In our
case the jobs are run asynchronously (request type AsyrunJob
(23)) and an `ack` is sent at the earliest opportunity. A duplicate
of the request is created to pass down through more functions, but
the flag `rq_noreply` is set to indicate no further ack/deny should
be sent.

The next function in the chain is `check_and_run_job`, which passes
the request on to `svr_startjob`, which either will call
`svr_strtjob2` directly, passing the request, or—and this is always
the case in our setup—pass control to `svr_stagein` to make sure
the mom receives the files to be staged in before running.

Now it gets interesting: the `svr_stageing` function creates
*another* `batch_request`, type CopyFiles (54), by calling
`cpy_stage` to do the actual staging. If all is well it passes this
new request to `post_stagein`, where the original request is now
out of scope. But `post_stagein` calls `svr_strtjob2` and passes
the CopyFiles request to it as if it were a AsyrunJob request.

At this pont the CopyFiles request is done and dealt with. The file
descriptor associated with the request is closed. So when
`svr_strtjob2` finally does the `reply_ack`, not only is it a
response to a request that already had a response, it is the wrong
response, and a response shouldn't be sent at all!

Most of the time this would result in harmless DIS reply errors,
since the file descriptor was closed. But the nature of file
descriptors is that they're simply integers, and heavily reused. So
when multiple communication channels are open to the mom, for
instance during a burst of job starts, One of these acks may
accidentally find itself on a socket right in the middle of
somebody else's job start protocol and wreak havoc.

A [simple fix](https://github.com/dvandok/torque/commit/22701b2db48f716ac7004282b4d17a24857a0bd3) was written to mitigate the situation, but there is
currently not much that can be done about the original request going
out of scope.

# Other bugs found in the fallout

The issue that job starts got interrupted between 'ready to commit'
and 'commit' left them hanging on the moms. Since maui already made
the reservation for the job, Torque would try several times to
start the same job on the same mom, but then the mom would claim
the job was already running (which wasn't true). But the files were
already staged. A restart of the mom would result in the attempt to
run these jobs anyway.

In the function `send_job_work`, a comment mentions that if failure
occurs, pbs<sub>mom</sub> should purge the job and pbs<sub>server</sub> should set job
state to idle with an error message. It is clear that the mom does
no such thing.

After accumulating several such jobs on multiple worker nodes and
restarting the moms, they open many sockets to the server to
deal with these 'stray jobs'. At some point the total number of
open file descriptors on the server may rise above 1024, the magic
ceiling of `FD_SETSIZE` (see [select](http://pubs.opengroup.org/onlinepubs/007908799/xsh/select.html)) on Linux, and there is a
`select()` call in `socket_wait_for_write`. At that point, the
server would become catatonic.

Now that the real issue of the stray reply/request is addressed,
the other bugs may not manifest themselves anymore. But it is still
a good idea to fix them.

# Closing remarks and acknowledgments

Bugs that manifest as the result of special circumstances and rare
interactions are very hard to deal with.  But with enough data and
a plethora of events they can be found and analysed. Because of our
involvement in the WLCG collaboration, we always have enough
workload to create the right circumstances for the bug to pop
up. In the end, each time I needed another event I just added
another free worker node to the pool, and with 12 cores per node
this almost guaranteed an immediate occurrence.

I remarked that it is still an open question why we found this bug
before anyone else. There are several factors that need to come
together to activate it. One of them is that jobs need to be run
asynchronously, which in our setup is apparently the case. We have
a setting in our maui.cfg file that says:

    RMCFG[0] ASYNCJOBSTART=TRUE

where the default for this setting is `FALSE`.

If this setting is widely used in the community is not known at
this point.
