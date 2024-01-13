This extension expects the steam-audio lib to be placed in `src/lib/steamaudio` in order to compile.
Check the Makefile for an example install.

To compile a proper debug build, you'll likely want to do:
```bash 
scons target=template_debug dev_build=true debug_symbols=true
```
This will create a libgodot-steam-audio binary, but keep in mind that it will have an extra `.dev` in the
name.