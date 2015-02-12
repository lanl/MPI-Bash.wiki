MPI-Bash Commands
==================
mpi_abort
---------

**mpi_abort** [n]

Abort all processes in the MPI job and exit the shell. 
Exits not only the caller's shell (with a status of N) but also all remote shells that are part of the same MPI job.  If N is omitted, the exit status is that of the last command executed. 
This command should be used only in extreme circumstances.  It is better for each process to exit normally on its own. 

mpi_allreduce
-------------

**mpi_allreduce** [-O operation] number name

Reduce numbers from all processes in an MPI job to a single number. 

Options:


<dl style="margin: 0ex 2em 0ex 2em">
  <dt>-O OPERATION</dt>
  <dd>Operation to perform.  Must be one of "max", "min", "sum", "prod", "land", "band", "lor", "bor", "lxor", "bxor", "maxloc", or "minloc" (default: "sum"). </dd>

</dl>


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>NUMBER</dt>
  <dd>Integer to use in the allreduce operation. </dd>

  <dt>NAME</dt>
  <dd>Array variable in which to receive the result and, in the case of maxloc and minloc, the associated rank. </dd>

</dl>

In an all-reduce operation, each process i presents a number, a[i]. Once all processes in the MPI job have presented their number, the command returns a[0]+a[1]+...+a[n-1] to all ranks.  The -O option enables "+" to be replaced with other operations. 
All-reduces can be useful for reaching global agreement (e.g., of a termination condition). 

Exit Status:

> Returns 0 unless an invalid option is given or an error occurs. 

mpi_barrier
-----------

**mpi_barrier**

Synchronizes all of the processes in the MPI job. 
No process will return from mpi_barrier until all processes have called mpi_barrier. 

Exit Status:

> Returns 0 unless an invalid option is given or an error occurs. 

mpi_bcast
---------

**mpi_bcast** [message] name

Broadcast a message to all processes in the same MPI job. 

Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>MESSAGE</dt>
  <dd>String to broadcast from one process to all the others. </dd>

  <dt>NAME</dt>
  <dd>Scalar variable in which to receive the broadcast message. </dd>

</dl>

Exactly one process in the MPI job must specify a message to broadcast.  No process will return from mpi_bcast until all processes have called mpi_bcast. 

Exit Status:

> Returns 0 unless an invalid option is given or an error occurs. 

mpi_comm_rank
-------------

**mpi_comm_rank** name

Return the process's rank in the MPI job. 

Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>NAME</dt>
  <dd>Scalar variable in which to receive the rank </dd>

</dl>


Exit Status:

> Returns 0 unless an invalid option is given. 

mpi_comm_size
-------------

**mpi_comm_size** name

Return the total number of ranks in the MPI job. 

Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>NAME</dt>
  <dd>Scalar variable in which to receive the number of ranks </dd>

</dl>


Exit Status:

> Returns 0 unless an invalid option is given. 

mpi_exscan
----------

**mpi_exscan** [-O operation] number name

Perform an exclusive scan across all processes in the same MPI job. 
<dl style="margin: 0ex 2em 0ex 2em">
  <dt>-O OPERATION</dt>
  <dd>Operation to perform.  Must be one of "max", "min", "sum", "prod", "land", "band", "lor", "bor", "lxor", "bxor", "maxloc", or "minloc" (default: "sum"). </dd>

</dl>


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>NUMBER</dt>
  <dd>Integer to use in the scan operation. </dd>

  <dt>NAME</dt>
  <dd>Array variable in which to receive the result and, in the case of maxloc and minloc, the associated rank. </dd>

</dl>

In a exclusive-scan operation, each process i presents a number, a[i]. Once all processes in the MPI job have presented their number, the command assigns a[0] to NAME on rank 1, a[0]+a[1] to NAME on rank 2, a[0]+a[1]+a[2] to NAME on rank 3, and so forth.  No assignment is performed on rank 0.  The -O option enables "+" to be replaced with other operations. 
Exclusive scans can be useful for assigning a unique index to each process in the MPI job. 

Exit Status:

> Returns 0 unless an invalid option is given or an error occurs. 

mpi_finalize
------------

**mpi_finalize**

Finalize MPI and MPI-Bash. 
Invoke MPI_Finalize(). 

Exit Status:

> Always succeeds.  However, the MPI standard does not define what happens after MPI_Finalize() is called.  Consequently, the shell or shell script should exit immediately after mpi_finalize returns. 

mpi_init
--------

**mpi_init**

Initialize MPI and MPI-Bash. 
Invoke MPI_Init() then load all of the other MPI-Bash builtins. 

Exit Status:

> Returns success if MPI successfully initialized and all MPI-Bash builtins were loaded into the shell. 

mpi_recv
--------

**mpi_recv** [-t tag] rank name

Receive a message from a remote process in the same MPI job. 

Options:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>-t TAG</dt>
  <dd>Receive only messages sent using tag TAG (default: 0). TAG must be either a nonnegative integer or the string "any" to receive messages sent using any tag. </dd>

</dl>


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>RANK</dt>
  <dd>Receive only messages sent from sender RANK.  RANK must either be in the range [0, $(mpi_comm_size)-1] or be the string "any" to receive messages from any sender. </dd>

  <dt>NAME</dt>
  <dd>Array variable in which to receive the message, sender rank, and tag. </dd>

</dl>


Exit Status:

> Returns 0 unless an invalid option is given or an error occurs. 

mpi_scan
--------

**mpi_scan** [-O operation] number name

Perform an inclusive scan across all processes in the same MPI job. 
<dl style="margin: 0ex 2em 0ex 2em">
  <dt>-O OPERATION</dt>
  <dd>Operation to perform.  Must be one of "max", "min", "sum", "prod", "land", "band", "lor", "bor", "lxor", "bxor", "maxloc", or "minloc" (default: "sum"). </dd>

</dl>


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>NUMBER</dt>
  <dd>Integer to use in the scan operation. </dd>

  <dt>NAME</dt>
  <dd>Array variable in which to receive the result and, in the case of maxloc and minloc, the associated rank. </dd>

</dl>

In an inclusive-scan operation, each process i presents a number, a[i].  Once all processes in the MPI job have presented their number, the command returns a[0] to rank 0, a[0]+a[1] to rank 1, a[0]+a[1]+a[2] to rank 2, and so forth.  The -O option enables "+" to be replaced with other operations. 
Inclusive scans can be useful for assigning a unique index to each process in the MPI job. 

Exit Status:

> Returns 0 unless an invalid option is given or an error occurs. 

mpi_send
--------

**mpi_send** [-t tag] rank message

Send a message to a remote process in the same MPI job. 

Options:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>-t TAG</dt>
  <dd>Send the message using tag TAG (default: 0).  TAG must be a nonnegative integer. </dd>

</dl>


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>RANK</dt>
  <dd>Whom to send the message to.  RANK must be an integer in the range [0, $(mpi_comm_size)-1]. </dd>

  <dt>MESSAGE</dt>
  <dd>String to send to rank RANK. </dd>

</dl>


Exit Status:

> Returns 0 unless an invalid option is given or an error occurs. 
