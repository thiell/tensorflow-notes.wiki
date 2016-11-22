## bazel 0.3+ is required

See [[Bazel_0.3]].

## crosstool patch

```diff
diff --git a/third_party/gpus/crosstool/CROSSTOOL.tpl b/third_party/gpus/crosstool/CROSSTOOL.tpl
index a367aa8..8a40d42 100644
--- a/third_party/gpus/crosstool/CROSSTOOL.tpl
+++ b/third_party/gpus/crosstool/CROSSTOOL.tpl
@@ -42,10 +42,10 @@ toolchain {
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
   # files in @local_config_cuda//crosstool/clang/bin, and this relative
   # path, combined with the rest of our Bazel configuration causes our
@@ -54,28 +54,44 @@ toolchain {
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
```

## crosstool_wrapper.patch

```diff
diff --git a/third_party/gpus/crosstool/clang/bin/crosstool_wrapper_driver_is_not_gcc b/third_party/gpus/crosstool/clang/bin/crosstool_wrapper_driver_is_not_gcc
index 7e76331..210285f 100755
--- a/third_party/gpus/crosstool/clang/bin/crosstool_wrapper_driver_is_not_gcc
+++ b/third_party/gpus/crosstool/clang/bin/crosstool_wrapper_driver_is_not_gcc
@@ -45,13 +45,13 @@ import pipes
 
 # "configure" uses the specific format to substitute the following string.
 # If you change it, make sure you modify "configure" as well.
-CPU_COMPILER = ('/usr/bin/gcc')
-GCC_HOST_COMPILER_PATH = ('/usr/bin/gcc')
+CPU_COMPILER = ('/global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcc') 
+GCC_HOST_COMPILER_PATH = ('/global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcc')
 
 CURRENT_DIR = os.path.dirname(sys.argv[0])
-NVCC_PATH = CURRENT_DIR + '/../../../cuda/bin/nvcc'
-LLVM_HOST_COMPILER_PATH = ('/usr/bin/gcc')
-PREFIX_DIR = os.path.dirname(GCC_HOST_COMPILER_PATH)
+NVCC_PATH = '/global/software/Core/CUDA/7.5.18/bin/nvcc'
+LLVM_HOST_COMPILER_PATH = ('/global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcc')
+PREFIX_DIR = '/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/'
 
 def Log(s):
   print 'gpus/crosstool: {0}'.format(s)
@@ -250,7 +250,8 @@ def InvokeNvcc(argv, log=False):
 
   # "configure" uses the specific format to substitute the following string.
   # If you change it, make sure you modify "configure" as well.
-  supported_cuda_compute_capabilities = [ "3.5", "5.2" ]
+  # Optimized for XStream/K80
+  supported_cuda_compute_capabilities = ["3.7",]
   nvccopts = ''
   for capability in supported_cuda_compute_capabilities:
     capability = capability.replace('.', '')
```


## module dependencies

```
[sthiell@xs-0023 ~/tensorflow_0.10/tensorflow]$ module list

Currently Loaded Modules:
  1) GCC/4.9.2-binutils-2.25   6) zlib/1.2.8      11) OpenBLAS/0.2.14-LAPACK-3.5.0                  16) git/2.4.1        21) SQLite/3.8.8.1           26) CUDA/7.5.18
  2) cURL/7.40.0               7) binutils/2.25   12) FFTW/3.3.4                                    17) bzip2/1.0.6      22) Tk/8.6.3-no-X11          27) cuDNN/5.1-CUDA-7.5.18
  3) expat/2.1.0               8) numactl/2.0.10  13) ScaLAPACK/2.0.2-OpenBLAS-0.2.14-LAPACK-3.5.0  18) libreadline/6.3  23) GMP/6.0.0a               28) PCRE/8.36
  4) gettext/0.19.4            9) hwloc/1.10.1    14) foss/2015.05                                  19) ncurses/5.9      24) Python/2.7.9             29) GNU/4.9.2-2.25
  5) Perl/5.20.1-bare         10) OpenMPI/1.8.5   15) Java/1.8.0_74                                 20) Tcl/8.6.3        25) SWIG/3.0.7-Python-2.7.9  30) bazel/0.3.1
```

## configure step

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

Same as [[TensorFlow_0.8]] for the rest.