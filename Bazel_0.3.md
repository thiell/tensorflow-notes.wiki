## bazel_xstream.patch

```diff
diff --git a/tools/cpp/CROSSTOOL b/tools/cpp/CROSSTOOL
index 122569e..1397a4c 100644
--- a/tools/cpp/CROSSTOOL
+++ b/tools/cpp/CROSSTOOL
@@ -86,34 +86,40 @@ toolchain {
   target_system_name: "local"
   toolchain_identifier: "local_linux"
 
-  tool_path { name: "ar" path: "/usr/bin/ar" }
-  tool_path { name: "compat-ld" path: "/usr/bin/ld" }
-  tool_path { name: "cpp" path: "/usr/bin/cpp" }
-  tool_path { name: "dwp" path: "/usr/bin/dwp" }
-  tool_path { name: "gcc" path: "/usr/bin/gcc" }
+  tool_path { name: "ar" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/ar" }
+  tool_path { name: "compat-ld" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/ld" }
+  tool_path { name: "cpp" path: "/global/software/Core/GCC/4.9.2-binutils-2.25/bin/cpp" }
+  tool_path { name: "dwp" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/dwp" }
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
-  tool_path { name: "gcov" path: "/usr/bin/gcov" }
+  tool_path { name: "gcov" path: "/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin/gcov" }
 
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
diff --git a/tools/cpp/cc_configure.bzl b/tools/cpp/cc_configure.bzl
index 13c027b..86b6245 100644
--- a/tools/cpp/cc_configure.bzl
+++ b/tools/cpp/cc_configure.bzl
@@ -232,7 +232,7 @@ def _crosstool_content(repository_ctx, cc, cpu_value, darwin):
           ] if darwin else [
               "-B" + str(repository_ctx.path(cc).dirname),
               # Always have -B/usr/bin, see https://github.com/bazelbuild/bazel/issues/760.
-              "-B/usr/bin",
+              "-B/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin",
               # Have gcc return the exit code from ld.
               "-pass-exit-codes",
               # Stamp the binary with a unique identifier.
@@ -270,7 +270,7 @@ def _crosstool_content(repository_ctx, cc, cpu_value, darwin):
           "-Wl,-z,-relro,-z,now",
           "-B" + str(repository_ctx.path(cc).dirname),
           # Always have -B/usr/bin, see https://github.com/bazelbuild/bazel/issues/760.
-          "-B/usr/bin",
+          "-B/global/software/Compiler/GCC/4.9.2/binutils/2.25/bin",
       ]) + (
           _add_option_if_supported(repository_ctx, cc, "-Wunused-but-set-parameter") +
           # has false positives
```