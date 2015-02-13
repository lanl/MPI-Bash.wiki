MPI-Bash documentation
======================

MPI-Bash adds a number of [MPI](http://www.mpi-forum.org/) commands and a number of [Libcircle](http://hpc.github.io/libcircle/) commands to [GNU Bash](http://www.gnu.org/software/bash/).  The following documents are intended to help you learn how to compile MPI-Bash (and its companion, Circle-Bash) and how to use those to write parallel shell scripts.

* [Introductory material](https://github.com/losalamos/MPI-Bash/blob/master/README.md)
* [MPI functions supported](https://github.com/losalamos/MPI-Bash/wiki/MPI-Bash-Functions)
* [Libcircle functions supported](https://github.com/losalamos/MPI-Bash/wiki/Circle-Bash-Functions)
* Sample MPI-Bash scripts:
  - [Examples of MPI functions](https://github.com/losalamos/MPI-Bash/blob/master/examples/testmpi)
  - [Examples of Libcircle functions](https://github.com/losalamos/MPI-Bash/blob/master/examples/testcircle)
  - [MPI ping-pong benchmark](https://github.com/losalamos/MPI-Bash/blob/master/examples/pingpong)
* [Copyright and license](https://github.com/losalamos/MPI-Bash/blob/master/LICENSE.md)

MPI-Bash includes parallel version of a few Unix commands, which are implemented as scripts that wrap the sequential versions of the commands.  These are intended to be useful in their own right as high-performance tools as well as further examples of how to write MPI-Bash scripts.

* `mbcp` ([manual page](https://github.com/losalamos/MPI-Bash/wiki/mbcp) and [MPI-Bash script](https://github.com/losalamos/MPI-Bash/blob/master/commands/mbcp))
* `mbtar` ([manual page](https://github.com/losalamos/MPI-Bash/wiki/mbtar) and [MPI-Bash script](https://github.com/losalamos/MPI-Bash/blob/master/commands/mbtar))
* `mbxz` ([manual page](https://github.com/losalamos/MPI-Bash/wiki/mbxz) and [MPI-Bash script](https://github.com/losalamos/MPI-Bash/blob/master/commands/mbxz))
