### Bazel

References:
* https://github.com/stanford-rc/sherlock/issues/23
* https://github.com/bazelbuild/bazel/issues/760
* http://bazel.io/docs/install.html (not much)

Most of the following is probably not needed but better safe than sorry.

```
$ module load GCC git Java
$ echo $JAVA_HOME
/global/software/Core/Java/1.8.0_74
$ export CXX=$(which c++)
$ echo $CXX
/global/software/Core/GCC/4.9.2-binutils-2.25/bin/c++
$ export CC=$(which gcc)
$ echo $CC
/global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcc
$ export LDFLAGS="-L$EBROOTGCC/lib -L$EBROOTGCC/lib64"
$ echo $LDFLAGS
-L/global/software/Core/GCC/4.9.2-binutils-2.25/lib -L/global/software/Core/GCC/4.9.2-binutils-2.25/lib64
$ export CXXFLAGS="-L$EBROOTGCC/lib -L$EBROOTGCC/lib64"
$ echo $CXXFLAGS
-L/global/software/Core/GCC/4.9.2-binutils-2.25/lib -L/global/software/Core/GCC/4.9.2-binutils-2.25/lib64
```

Required change to build, Diff for bazel 0.2.0:

```diff
diff --git a/scripts/bootstrap/buildenv.sh b/scripts/bootstrap/buildenv.sh
index 63d0897..54820a0 100755
--- a/scripts/bootstrap/buildenv.sh
+++ b/scripts/bootstrap/buildenv.sh
@@ -53,7 +53,7 @@ function tempdir() {
   local tmp=${TMPDIR:-/tmp}
   local DIR="$(mktemp -d ${tmp%%/}/bazel.XXXXXXXX)"
   mkdir -p "${DIR}"
-  atexit "rm -fr ${DIR}"
+  #atexit "rm -fr ${DIR}"
   NEW_TMPDIR="${DIR}"
 }
 tempdir
diff --git a/tools/cpp/CROSSTOOL b/tools/cpp/CROSSTOOL
index 269edea..e6de252 100644
--- a/tools/cpp/CROSSTOOL
+++ b/tools/cpp/CROSSTOOL
@@ -85,18 +85,24 @@ toolchain {
   toolchain_identifier: "local_linux"
 
   tool_path { name: "ar" path: "/usr/bin/ar" }
-  tool_path { name: "compat-ld" path: "/usr/bin/ld" }
-  tool_path { name: "cpp" path: "/usr/bin/cpp" }
+  tool_path { name: "compat-ld" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/ld" }
+  tool_path { name: "cpp" path: "/global/software/Core/GCC/4.9.2-binutils-2.25/bin/cpp" }
   tool_path { name: "dwp" path: "/usr/bin/dwp" }
-  tool_path { name: "gcc" path: "/usr/bin/gcc" }
+  tool_path { name: "gcc" path: "/global/software/Core/GCC/4.9.2-binutils-2.25/bin/gcc" }
+  linker_flag: "-Wl,-R/global/software/Core/GCC/4.9.2-binutils-2.25/lib64"
   cxx_flag: "-std=c++0x"
   linker_flag: "-lstdc++"
-  linker_flag: "-B/usr/bin/"
+  #linker_flag: "-B/usr/bin/"
+  linker_flag: "-B/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin"
 
   # TODO(bazel-team): In theory, the path here ought to exactly match the path
   # used by gcc. That works because bazel currently doesn't track files at
   # absolute locations and has no remote execution, yet. However, this will need
   # to be fixed, maybe with auto-detection?
+  cxx_builtin_include_directory: "/global/software/Core/GCC/4.9.2-binutils-2.25/lib/gcc/x86_64-unknown-linux-gnu/4.9.2/include"
+  cxx_builtin_include_directory: "/global/software/Core/GCC/4.9.2-binutils-2.25/lib/gcc/x86_64-unknown-linux-gnu/4.9.2/include-fixed"
+  cxx_builtin_include_directory: "/global/software/Core/GCC/4.9.2-binutils-2.25/include/c++/4.9.2"
+  cxx_builtin_include_directory: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin"
   cxx_builtin_include_directory: "/usr/lib/gcc/"
   cxx_builtin_include_directory: "/usr/local/include"
   cxx_builtin_include_directory: "/usr/include"
@@ -104,7 +110,7 @@ toolchain {
 
   # C(++) compiles invoke the compiler (as that is the one knowing where
   # to find libraries), but we provide LD so other rules can invoke the linker.
-  tool_path { name: "ld" path: "/usr/bin/ld" }
+  tool_path { name: "ld" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/ld" }
 
   tool_path { name: "nm" path: "/usr/bin/nm" }
   tool_path { name: "objcopy" path: "/usr/bin/objcopy" }

```

Installation:

```console
$ ./output/bazel build --jobs=10 scripts/packages:install.sh
$ mkdir -p /global/software/extras/bazel/0.2.0/etc
$ ./bazel-bin/scripts/packages/install.sh --prefix=/global/software/extras/bazel/0.2.0 --bazelrc=/global/software/extras/bazel/0.2.0/etc/bazelrc
```
