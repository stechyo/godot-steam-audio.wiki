This extension expects the steam-audio lib to be placed in `src/lib/steamaudio` in order to compile.
Check the [Makefile](https://github.com/stechyo/godot-steam-audio/blob/master/Makefile) for an example install.
The official steam-audio binaries (libphonon.so, phonon.dll, etc) must also be in `project/addons/godot-steam-audio/bin`.

To compile a proper debug build, you'll likely want to do:
```bash 
scons target=template_debug debug_symbols=true
```

This project uses [clang-format](https://clang.llvm.org/docs/ClangFormat.html) to ensure that C++ code style is consistent. Pull requests that are not formatted with its tool and the [provided config](https://github.com/stechyo/godot-steam-audio/blob/master/.clang-format) will not be accepted until the formatting is corrected.