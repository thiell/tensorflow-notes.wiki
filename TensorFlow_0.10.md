```
[sthiell@xs-0023 ~/tensorflow_0.10/tensorflow]$ module list

Currently Loaded Modules:
  1) GCC/4.9.2-binutils-2.25   6) zlib/1.2.8      11) OpenBLAS/0.2.14-LAPACK-3.5.0                  16) git/2.4.1        21) SQLite/3.8.8.1           26) CUDA/7.5.18
  2) cURL/7.40.0               7) binutils/2.25   12) FFTW/3.3.4                                    17) bzip2/1.0.6      22) Tk/8.6.3-no-X11          27) cuDNN/5.1-CUDA-7.5.18
  3) expat/2.1.0               8) numactl/2.0.10  13) ScaLAPACK/2.0.2-OpenBLAS-0.2.14-LAPACK-3.5.0  18) libreadline/6.3  23) GMP/6.0.0a               28) PCRE/8.36
  4) gettext/0.19.4            9) hwloc/1.10.1    14) foss/2015.05                                  19) ncurses/5.9      24) Python/2.7.9             29) GNU/4.9.2-2.25
  5) Perl/5.20.1-bare         10) OpenMPI/1.8.5   15) Java/1.8.0_74                                 20) Tcl/8.6.3        25) SWIG/3.0.7-Python-2.7.9  30) bazel/0.3.1
```

```
[sthiell@xs-0023 ~/tensorflow_0.10/tensorflow]$ ./configure 
Please specify the location of python. [Default is /global/software/MPI/GCC/4.9.2-binutils-2.25/OpenMPI/1.8.5/Python/2.7.9/bin/python]: 
Do you wish to build TensorFlow with Google Cloud Platform support? [y/N] n
No Google Cloud Platform support will be enabled for TensorFlow
Do you wish to build TensorFlow with GPU support? [y/N] y
GPU support will be enabled for TensorFlow
Please specify which gcc should be used by nvcc as the host compiler. [Default is /global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcc]: 
Please specify the Cuda SDK version you want to use, e.g. 7.0. [Leave empty to use system default]: 7.5.18
Please specify the location where CUDA 7.5.18 toolkit is installed. Refer to README.md for more details. [Default is /usr/local/cuda]: /global/software/Core/CUDA/7.5.18
Please specify the Cudnn version you want to use. [Leave empty to use system default]: 5.1.3
Please specify the location where cuDNN 5.1.3 library is installed. Refer to README.md for more details. [Default is /global/software/Core/CUDA/7.5.18]: /global/software/Core/cuDNN/5.1-CUDA-7.5.18
Please specify a list of comma-separated Cuda compute capabilities you want to build with.
You can find the compute capability of your device at: https://developer.nvidia.com/cuda-gpus.
Please note that each additional compute capability significantly increases your build time and binary size.
[Default is: "3.5,5.2"]: 3.7
WARNING: Output base '/home/stanford/srcc/users/sthiell/.cache/bazel/_bazel_sthiell/2a1b98729d2f817402a27341162b0ab6' is on NFS. This may lead to surprising failures and undetermined behavior.
Found stale PID file (pid=153110). Server probably died abruptly, continuing...
..
INFO: Starting clean (this may take a while). Consider using --expunge_async if the clean takes more than several minutes.
ERROR: /home/stanford/srcc/users/sthiell/.cache/bazel/_bazel_sthiell/2a1b98729d2f817402a27341162b0ab6/server (Directory not empty).
WARNING: Output base '/home/stanford/srcc/users/sthiell/.cache/bazel/_bazel_sthiell/2a1b98729d2f817402a27341162b0ab6' is on NFS. This may lead to surprising failures and undetermined behavior.
..

```