Name
====

mbcp&mdash;Copy files in parallel with MPI-Bash

Synopsis
========

**mbcp** [**-r**] [**-v**] [**-n**] [**-P**] [**-p**] [**-a**] *source file*|*source directory*... *target file*|*target directory*

Description
===========

**mbcp** is a parallel version of the standard **cp** command, designed to copy large files or large numbers of files&mdash;or even large numbers of large files&mdash;by distributing the work across a set of computers that share a filesystem.  It can copy

* a single file to a single file,
* a single directory to a single directory, or
* one or more files and/or directories to a directory.

**mbcp** is a **bash** script that uses MPI-Bash functions for communication.  It should therefore be run like any other MPI program (typically with **mpirun** or **mpiexec**).

Options
=======

**mbcp** accepts only a subset of **cp**'s options:

<dl>
  <dt><strong>-r</strong></dt>
  <dd>Copy directories recursively.</dd>

  <dt><strong>-v</strong></dt>
  <dd>Explain what is being done.</dd>

  <dt><strong>-n</strong></dt>
  <dd>Do not overwrite an existing file.</dd>

  <dt><strong>-P</strong></dt>
  <dd>Never follow symbolic links in <it>source</it>.</dd>

  <dt><strong>-p</strong></dt>
  <dd>Preserve file mode, ownership, and timestamps.</dd>

  <dt><strong>-a</strong></dt>
  <dd>Same as <strong>-P</strong> <strong>-p</strong> <strong>-r</strong>.</dd>
</dl>

In addition, at least one source file or directory and exactly one target file or directory must be specified on the command line.

Examples
========

Use 16 processes to copy one file to another:

* `mpirun -np 16 mbcp my_giant_file their_giant_file.BAK`


Use 128 processes to copy one directory to another, with verbose reporting:

* `mpirun -np 128 mbcp -r -v /scratch/me/big /usr/projects/myproj/big`




Bugs
====

I sometimes see segmentation faults when MPI-Bash programs exit.  I don't know why.

Notes
=====

**mbcp** requires Circle-Bash (MPI-Bash with Libcircle extensions) to operate.

Author
======

Scott Pakin, *pakin@lanl.gov*

Copyright
=========

Copyright &copy; 2015 Los Alamos National Security, LLC

See also
========

*cp*(1), *mpirun*(1), MPI-Bash <<https://github.com/losalamos/MPI-Bash>>
