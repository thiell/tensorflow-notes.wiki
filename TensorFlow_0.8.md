This page contains some notes on TensorFlow 0.8 installation on XStream.

April 25, 2016

## Prerequisite

### Dependencies

* recent git that supports `--recurse-submodules` (installed with EasyBuild)
* Java 1.8 (installed with EasyBuild)
* GCC 4.9 (already available on XStream through EasyBuild)
* Python 2.7 (idem)

### Bazel

See [[TensorFlow_0.7.1]]

## TensorFlow from source

### Use the source, Luke!

```console
$ git clone --recurse-submodules https://github.com/tensorflow/tensorflow
$ cd tensorflow
$ git checkout r0.8
```

Will build latest stable 0.8.

### Patching

The main work here is to find the working changes to be made in CROSSTOOL file.

```diff
diff --git a/third_party/gpus/crosstool/CROSSTOOL b/third_party/gpus/crosstool/CROSSTOOL
index a9f26f5..39ebdae 100644
--- a/third_party/gpus/crosstool/CROSSTOOL
+++ b/third_party/gpus/crosstool/CROSSTOOL
@@ -38,10 +38,10 @@ toolchain {
   target_system_name: "local"
   toolchain_identifier: "local_linux"
 
-  tool_path { name: "ar" path: "/usr/bin/ar" }
-  tool_path { name: "compat-ld" path: "/usr/bin/ld" }
-  tool_path { name: "cpp" path: "/usr/bin/cpp" }
-  tool_path { name: "dwp" path: "/usr/bin/dwp" }
+  tool_path { name: "ar" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/ar" }
+  tool_path { name: "compat-ld" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/ld" }
+  tool_path { name: "cpp" path: "/global/software/Core/GCC/4.9.2-binutils-2.25/bin/cpp" }
+  tool_path { name: "dwp" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/dwp" }
   # As part of the TensorFlow release, we place some cuda-related compilation
   # files in third_party/gpus/crosstool/clang/bin, and this relative
   # path, combined with the rest of our Bazel configuration causes our
@@ -50,28 +50,44 @@ toolchain {
   # Use "-std=c++11" for nvcc. For consistency, force both the host compiler
   # and the device compiler to use "-std=c++11".
   cxx_flag: "-std=c++11"
+  #linker_flag: "-lstdc++"
+  #linker_flag: "-B/usr/bin/"
+  cxx_flag: "-D_MWAITXINTRIN_H_INCLUDED"
+  cxx_flag: "-D__STRICT_ANSI__"
+  linker_flag: "-B/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin"
+
+  linker_flag: "-L/global/software/Core/GCC/4.9.2-binutils-2.25/lib64"
   linker_flag: "-lstdc++"
-  linker_flag: "-B/usr/bin/"
+  linker_flag: "-Wl,-rpath,/global/software/Core/GCC/4.9.2-binutils-2.25/lib64"
+  linker_flag: "-L/global/software/MPI/GCC/4.9.2/OpenMPI/1.8.5/Python/2.7.9/lib/"
+  linker_flag: "-L/global/software/Compiler/GCC/4.9.2/PCRE/8.36/lib"
+  linker_flag: "-lm"
+  linker_flag: "-lrt"
 
   # TODO(bazel-team): In theory, the path here ought to exactly match the path
   # used by gcc. That works because bazel currently doesn't track files at
   # absolute locations and has no remote execution, yet. However, this will need
   # to be fixed, maybe with auto-detection?
-  cxx_builtin_include_directory: "/usr/lib/gcc/"
-  cxx_builtin_include_directory: "/usr/local/include"
+  #cxx_builtin_include_directory: "/usr/lib/gcc/"
+  #cxx_builtin_include_directory: "/usr/local/include"
+  cxx_builtin_include_directory: "/global/software/Core/GCC/4.9.2-binutils-2.25/lib/gcc/x86_64-unknown-linux-gnu/4.9.2/include"
+  cxx_builtin_include_directory: "/global/software/Core/GCC/4.9.2-binutils-2.25/lib/gcc/x86_64-unknown-linux-gnu/4.9.2/include-fixed"
+  cxx_builtin_include_directory: "/global/software/Core/GCC/4.9.2-binutils-2.25/include/c++/4.9.2"
+  cxx_builtin_include_directory: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin"
   cxx_builtin_include_directory: "/usr/include"
-  tool_path { name: "gcov" path: "/usr/bin/gcov" }
+  cxx_builtin_include_directory: "/global/software/Core/CUDA/7.5.18/include"
+  tool_path { name: "gcov" path: "/global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcov" }
 
   # C(++) compiles invoke the compiler (as that is the one knowing where
   # to find libraries), but we provide LD so other rules can invoke the linker.
-  tool_path { name: "ld" path: "/usr/bin/ld" }
+  tool_path { name: "ld" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/ld" }
 
-  tool_path { name: "nm" path: "/usr/bin/nm" }
-  tool_path { name: "objcopy" path: "/usr/bin/objcopy" }
+  tool_path { name: "nm" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/nm" }
+  tool_path { name: "objcopy" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/objcopy" }
   objcopy_embed_flag: "-I"
   objcopy_embed_flag: "binary"
-  tool_path { name: "objdump" path: "/usr/bin/objdump" }
-  tool_path { name: "strip" path: "/usr/bin/strip" }
+  tool_path { name: "objdump" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/objdump" }
+  tool_path { name: "strip" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/strip" }
 
   # Anticipated future default.
   unfiltered_cxx_flag: "-no-canonical-prefixes"
diff --git a/third_party/gpus/crosstool/clang/bin/crosstool_wrapper_driver_is_not_gcc b/third_party/gpus/crosstool/clang/bin/crosstool_wrapper_driver_is_not_gcc
index 04ab50c..0528fcd 100755
--- a/third_party/gpus/crosstool/clang/bin/crosstool_wrapper_driver_is_not_gcc
+++ b/third_party/gpus/crosstool/clang/bin/crosstool_wrapper_driver_is_not_gcc
@@ -1,4 +1,4 @@
-#!/usr/bin/env python2
+#!/usr/bin/python
 # Copyright 2015 Google Inc. All Rights Reserved.
 #
 # Licensed under the Apache License, Version 2.0 (the "License");
@@ -45,13 +45,18 @@ import pipes
 
 # "configure" uses the specific format to substitute the following string.
 # If you change it, make sure you modify "configure" as well.
-CPU_COMPILER = ('/usr/bin/gcc')
-GCC_HOST_COMPILER_PATH = ('/usr/bin/gcc')
+# Unofficial setting. DO NOT SUBMIT!!!
+# Unofficial setting. DO NOT SUBMIT!!!
+CPU_COMPILER = ('/global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcc')
+# Unofficial setting. DO NOT SUBMIT!!!
+# Unofficial setting. DO NOT SUBMIT!!!
+GCC_HOST_COMPILER_PATH = ('/global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcc')
 
 CURRENT_DIR = os.path.dirname(sys.argv[0])
-NVCC_PATH = CURRENT_DIR + '/../../../cuda/bin/nvcc'
-LLVM_HOST_COMPILER_PATH = ('/usr/bin/gcc')
-PREFIX_DIR = os.path.dirname(GCC_HOST_COMPILER_PATH)
+NVCC_PATH = '/global/software/Core/CUDA/7.5.18/bin/nvcc'
+LLVM_HOST_COMPILER_PATH = ('/global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcc')
+PREFIX_DIR = '/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/'
+
 
 def Log(s):
   print 'gpus/crosstool: {0}'.format(s)
@@ -250,7 +255,10 @@ def InvokeNvcc(argv, log=False):
 
   # "configure" uses the specific format to substitute the following string.
   # If you change it, make sure you modify "configure" as well.
-  supported_cuda_compute_capabilities = [ "3.5", "5.2" ]
+  # Optimized for XStream/K80
+  # Unofficial setting. DO NOT SUBMIT!!!
+  # Unofficial setting. DO NOT SUBMIT!!!
+  supported_cuda_compute_capabilities = ["3.7",]
   nvccopts = ''
   for capability in supported_cuda_compute_capabilities:
     capability = capability.replace('.', '')
```

#### SWIG issue

```diff
--- /home/stanford/srcc/users/sthiell/.cache/bazel/_bazel_sthiell/5e260662229168b59cd6cbe4a0e8fb8a/tensorflow/bazel-out/host/bin/tensorflow/swig.ORIG   2016-04-24 21:18:22.916862197 -0700
+++ /home/stanford/srcc/users/sthiell/.cache/bazel/_bazel_sthiell/5e260662229168b59cd6cbe4a0e8fb8a/tensorflow/bazel-out/host/bin/tensorflow/swig    2016-04-24 21:15:11.783341427 -0700
@@ -21,5 +21,7 @@
   SWIG=`cat $SWIG_PATH`
 fi
 
+export LD_LIBRARY_PATH=/global/software/Compiler/GCC/4.9.2/PCRE/8.36/lib:$LD_LIBRARY_PATH
+
 # If this line fails, rerun configure to set the path to swig correctly
 "$SWIG" "$@"
```

### Loaded modules

```
Currently Loaded Modules:
  1) GCC/4.9.2-binutils-2.25        6) FFTW/3.3.4                                    11) foss/2015.05      16) expat/2.1.0      21) Tcl/8.6.3        26) SWIG/3.0.7-Python-2.7.9
  2) OpenBLAS/0.2.14-LAPACK-3.5.0   7) ScaLAPACK/2.0.2-OpenBLAS-0.2.14-LAPACK-3.5.0  12) Perl/5.20.1-bare  17) bzip2/1.0.6      22) SQLite/3.8.8.1   27) CUDA/7.5.18
  3) numactl/2.0.10                 8) binutils/2.25                                 13) GNU/4.9.2-2.25    18) zlib/1.2.8       23) Tk/8.6.3-no-X11  28) cuDNN/4.0
  4) hwloc/1.10.1                   9) git/2.4.1                                     14) bazel/0.2.0       19) ncurses/5.9      24) GMP/6.0.0a       29) gettext/0.19.4
  5) OpenMPI/1.8.5                 10) Java/1.8.0_74                                 15) cURL/7.45.0       20) libreadline/6.3  25) Python/2.7.9     30) PCRE/8.36
```


### Configuring
```
Please specify the location of python. [Default is /global/software/MPI/GCC/4.9.2/OpenMPI/1.8.5/Python/2.7.9/bin/python]: 
Do you wish to build TensorFlow with GPU support? [y/N] y
GPU support will be enabled for TensorFlow
Please specify the Cuda SDK version you want to use, e.g. 7.0. [Leave empty to use system default]: 7.5.18
Please specify the location where CUDA 7.5.18 toolkit is installed. Refer to README.md for more details. [Default is /usr/local/cuda]: /global/software/Core/CUDA/7.5.18
Please specify the Cudnn version you want to use. [Leave empty to use system default]: 4
Please specify the location where cuDNN 4 library is installed. Refer to README.md for more details. [Default is /global/software/Core/CUDA/7.5.18]: /global/software/Core/cuDNN/4.0
Please specify a list of comma-separated Cuda compute capabilities you want to build with.
You can find the compute capability of your device at: https://developer.nvidia.com/cuda-gpus.
Please note that each additional compute capability significantly increases your build time and binary size.
[Default is: "3.5,5.2"]: 3.7
Setting up Cuda include
Setting up Cuda lib64
Setting up Cuda bin
Setting up Cuda nvvm
Configuration finished
```

### Build, create wheel package

```
$ bazel  build -c opt --config=cuda --spawn_strategy=standalone --jobs 16 --verbose_failures //tensorflow/cc:tutorials_example_trainer
$ bazel-bin/tensorflow/cc/tutorials_example_trainer --use_gpu
$ bazel build -c opt --config=cuda  --verbose_failures //tensorflow/tools/pip_package:build_pip_package
$ pip2.7 install --user wheel
$ bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg
```

### Installation

```
$ mkdir /global/software/extras/tensorflow/0.8
$ pip2.7 install --upgrade --target=/global/software/extras/tensorflow/0.8 /tmp/tensorflow_pkg/tensorflow-0.8.0-py2-none-any.whl 
You are using pip version 7.0.1, however version 8.1.1 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
Processing /tmp/tensorflow_pkg/tensorflow-0.8.0-py2-none-any.whl
Collecting six>=1.10.0 (from tensorflow==0.8.0)
  Downloading six-1.10.0-py2.py3-none-any.whl
Collecting protobuf==3.0.0b2 (from tensorflow==0.8.0)
  Downloading protobuf-3.0.0b2-py2.py3-none-any.whl (326kB)
    100% |████████████████████████████████| 327kB 950kB/s 
Collecting wheel (from tensorflow==0.8.0)
  Downloading wheel-0.29.0-py2.py3-none-any.whl (66kB)
    100% |████████████████████████████████| 69kB 1.7MB/s 
Collecting numpy>=1.8.2 (from tensorflow==0.8.0)
  Downloading numpy-1.11.0.tar.gz (4.2MB)
    100% |████████████████████████████████| 4.2MB 128kB/s 
Collecting setuptools (from protobuf==3.0.0b2->tensorflow==0.8.0)
  Downloading setuptools-20.9.0-py2.py3-none-any.whl (508kB)
    100% |████████████████████████████████| 512kB 760kB/s 
Building wheels for collected packages: numpy
  Running setup.py bdist_wheel for numpy
  Stored in directory: /home/stanford/srcc/users/sthiell/.cache/pip/wheels/d9/cc/5c/f60303cc48ac18e6bd359aa88e4fa50e8bd88fc7e9f001cfd8
Successfully built numpy
Installing collected packages: six, setuptools, protobuf, wheel, numpy, tensorflow
Successfully installed numpy-1.9.2 protobuf setuptools-16.0 six-1.9.0 tensorflow wheel-0.29.0
$ touch /global/software/extras/tensorflow/0.8/google/__init__.py
```

### Module creation


```
$ cat /opt/modulefiles/tensorflow/0.8
#%Module1.0

proc ModulesHelp { } {
        puts stderr "\t Google TensorFlow "
        }

module-whatis   "Description: Google TensorFlow is an Open Source Software Library for Machine Intelligence (foss/2015.05 CUDA/7.5.18 cuDNN/4.0)"

set root /global/software/extras/tensorflow/0.7.1

if { ![ is-loaded foss/2015.05 ] } {
    module load foss/2015.05
}

if { ![ is-loaded Python/2.7.9 ] } {
    module load Python/2.7.9
}

if { ![ is-loaded CUDA/7.5.18 ] } {
    module load CUDA/7.5.18
}

if { ![ is-loaded cuDNN/4.0 ] } {
    module load cuDNN/4.0
}

prepend-path PYTHONPATH /global/software/extras/tensorflow/0.8
```