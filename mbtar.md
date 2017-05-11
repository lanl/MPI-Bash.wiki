Name
====

mbtar&mdash;Archive files in parallel with MPI-Bash

Synopsis
========

**mbtar** **-c** [**-C** *dir*] [**-T** *list_file*] [**-v**] **-f** *output.tar* *input_file*...

Description
===========

**mbtar** is a parallel version of the standard **tar** command, designed to archive large files or large numbers of files&mdash;or even large numbers of large files&mdash;by distributing the work across a set of computers that share a filesystem.
**mbtar** is a **bash** script that uses MPI-Bash functions for communication.  It should therefore be run like any other MPI program (typically with **mpirun** or **mpiexec**).

Options
=======

**mbtar** accepts only a subset of **tar**'s options:

<dl>
  <dt><strong>-c</strong></dt>
  <dd>Create a new archive.</dd>

  <dt><strong>-C</strong> <it>dir</it></dt>
  <dd>Change to directory <it>dir</it>.</dd>

  <dt><strong>-T</strong> <it>file</it></dt>
  <dd>Get names to extract or create from <it>file</it>.</dd>

  <dt><strong>-v</strong></dt>
  <dd>Verbosely list files processed.</dd>

  <dt><strong>-f</strong> <it>archive</it></dt>
  <dd>Use archive file <it>archive</it>.</dd>
</dl>

In addition, at least one source file or directory must be specified on the command line.
Apart from supporting many fewer options, **mbtar** differs from **tar** in that it can only create an archive and that this archive must be an ordinary disk files.  (Writing to standard output, for example, does not work.)  Consequently, the **-c** and **-f** options are *mandatory* in **mbtar**.

Examples
========

Use 128 processes to archive a large directory into a single file:

* `mpirun -np 128 mbtar -c -v -f archive.tar jumbo_dir`



Bugs
====

I sometimes see segmentation faults when MPI-Bash programs exit.  I don't know why.

Notes
=====

**mbtar** requires Circle-Bash (MPI-Bash with Libcircle extensions) to operate.

Author
======

Scott Pakin, *pakin@lanl.gov*

Copyright
=========

Copyright &copy; 2017 Los Alamos National Security, LLC

See also
========

*tar*(1), *mpirun*(1), MPI-Bash <<https://github.com/losalamos/MPI-Bash>>
