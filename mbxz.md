Name
====

mbxz&mdash;Compress a file in parallel with MPI-Bash

Synopsis
========

**mbxz** [**-k**] [**-f**] [**-S** *.suf*] [**-C** *check*] [**-0** ... **-9**] [**-e**] [**-M** *limit*] [**-q**] [**-v**] [**-Q**] *input_file*...

Description
===========

**mbxz** is a parallel version of the standard **xz** command, designed to compress large files by distributing the work across a set of computers that share a filesystem.
**mbxz** is a **bash** script that uses MPI-Bash functions for communication.  It should therefore be run like any other MPI program (typically with **mpirun** or **mpiexec**).

Options
=======

**mbxz** accepts many of **xz**'s options:

<dl>
  <dt><strong>-k</strong></dt>
  <dd>Don't delete the input file(s).</dd>

  <dt><strong>-f</strong></dt>
  <dd>If the target file already exists, delete it before compressing.</dd>

  <dt><strong>-S</strong> <it>.suf</it></dt>
  <dd>When compressing, use <it>.suf</it> as the suffix for the target file instead of <strong>.xz</strong>.</dd>

  <dt><strong>-C</strong> <it>check</it></dt>
  <dd>Specify the type of the integrity check.</dd>

  <dt><strong>-0</strong> ... <strong>-9</strong></dt>
  <dd>Select a compression preset level.  The default is <strong>-6</strong>.</dd>

  <dt><strong>-e</strong></dt>
  <dd>Use a slower variant of the selected compression preset level (<strong>-0</strong> ... <strong>-9</strong>) to hopefully get a little bit better compression ratio, but with bad luck this can also make it worse. Compressor memory usage increases a little at preset levels <strong>-0</strong> ... <strong>-3</strong>.</dd>

  <dt><strong>-M</strong> <it>limit</it></dt>
  <dd>Set a memory usage limit for compression.</dd>

  <dt><strong>-q</strong></dt>
  <dd>Suppress warnings and notices.  Specify this twice to suppress errors, too.</dd>

  <dt><strong>-v</strong></dt>
  <dd>Be verbose.  Specifying <strong>-v</strong> twice will give even more verbose output.</dd>

  <dt><strong>-Q</strong></dt>
  <dd>Don't set the exit status to 2 even if a condition worth a warning was detected.  This option doesn't affect the verbosity level, thus both <strong>-q</strong> and <strong>-Q</strong> have to be used to not display warnings and to not alter the exit status.</dd>
</dl>

See the **xz** manual page for further explanations of many of those options.
At least one source file must be specified on the command line.
Apart from supporting fewer options, **mbxz** differs from **xz** in that it can only compress, not decompress, files.

Examples
========

Use 128 processes to compress a large file:

* `mpirun -np 128 mbxz -v /scratch/me/my_gigantic_file`



Bugs
====

I sometimes see segmentation faults when MPI-Bash programs exit.  I don't know why.

Author
======

Scott Pakin, *pakin@lanl.gov*

Copyright
=========

Copyright &copy; 2017 Los Alamos National Security, LLC

See also
========

*xz*(1), *mpirun*(1), MPI-Bash <<https://github.com/losalamos/MPI-Bash>>
