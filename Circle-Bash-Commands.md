
circle_abort
============

**circle_abort**

Terminate queue processing. 


Exit Status:

<blockquote>Returns 0 unless an error occurs. </blockquote>


circle_begin
============

**circle_begin**

Begin creation and processing of the distributed work queue. 


Exit Status:

<blockquote>Returns 0 unless an error occurs. </blockquote>


circle_cb_create
================

**circle_cb_create** [func]

Register a function that will create work when asked. 


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>FUNC</dt>
  <dd>User-defined callback function that will invoke circle_enqueue when called </dd>


</dl>

If FUNC is omitted, no function will be associated with work creation. This can be used to nullify a previous circle_cb_create invocation. 


Exit Status:

<blockquote>Returns 0 unless an invalid function is given or an error occurs. </blockquote>


circle_cb_process
=================

**circle_cb_process** [func]

Register a function that will process work when asked. 


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>FUNC</dt>
  <dd>User-defined callback function that will invoke circle_enqueue when called </dd>


</dl>

If FUNC is omitted, no function will be associated with work processing. This can be used to nullify a previous circle_cb_process invocation. 


Exit Status:

<blockquote>Returns 0 unless an invalid function is given or an error occurs. </blockquote>


circle_checkpoint
=================

**circle_checkpoint**

Checkpoint a work queue to disk. 

Write a file called circle${circle_rank}.txt containing the current queue state of rank ${circle_rank}.  On a later run, a worker can invoke circle_read_restarts to repopulate its queue from such a checkpoint file. 


Exit Status:

<blockquote>Returns 0 unless an error occurs. </blockquote>


circle_dequeue
==============

**circle_dequeue** var

Dequeue work from the distributed queue into a variable. 


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>VAR</dt>
  <dd>Variable in which to receive previously enqueued "work" </dd>


</dl>


Exit Status:

<blockquote>Returns 0 unless an error occurs. </blockquote>


circle_enable_logging
=====================

**circle_enable_logging** log_level

Change Libcircle's logging verbosity 


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>LOG_LEVEL</dt>
  <dd>"fatal", "error", "warning", "info", or "debug" </dd>


</dl>


Exit Status:

<blockquote>Returns 0 unless an invalid option is given. </blockquote>


circle_enqueue
==============

**circle_enqueue** work

Enqueue work onto the distributed queue. 


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>WORK</dt>
  <dd>"Work" as represented by an arbitrary string of limited size (generally around 4KB) </dd>


</dl>


Exit Status:

<blockquote>Returns 0 unless an error occurs. </blockquote>


circle_finalize
===============

**circle_finalize**

Finalize Circle-Bash. 

Invoke CIRCLE_finalize(). 


Exit Status:

<blockquote>Always succeeds. </blockquote>


circle_read_restarts
====================

**circle_read_restarts**

Repopulate a work queue from a disk checkpoint. 

Read queue contents from a file called circle${circle_rank}.txt, which was previously produced by circle_checkpoint. 


Exit Status:

<blockquote>Returns 0 unless an error occurs. </blockquote>


circle_set_options
==================

**circle_set_options** [flag...]

Change Libcircle's run-time behavior. 


Arguments:

<dl style="margin: 0ex 2em 0ex 2em">
  <dt>FLAG</dt>
  <dd>"split_random", "split_equal", or "create_global" </dd>


</dl>

Multiple flags can be provided (space-separated).  If no flags are provided, Libcircle reverts to its default options. 


Exit Status:

<blockquote>Returns 0 unless an invalid option is given. </blockquote>

