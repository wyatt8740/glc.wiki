# Frequently Asked Questions
## Can I record audio using OSS?

Yes! You will just have to emulate ALSA. Example instructions can be found on the [Arch Linux wiki](http://wiki.archlinux.org/index.php/Open_Sound_System#Instructions).
## Errors
## ERROR: ld.so: object 'libglc-hook.so' from LD_PRELOAD cannot be preloaded: ignored.

You probably used glc-build.sh script to install '''glc''' into non-standard location. Besides correct '''PATH''' environment variable you need to provide '''LD_LIBRARY_PATH''' value. glc-build.sh instructs you about those variables:
```
info  : Installing glc...
info  : Done :)
info  : You may need to add following lines to your .bashrc:
export PATH="${PATH}:/home/pyry/tmp/glc/bin"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:/home/pyry/tmp/glc/lib64:/home/pyry/tmp/glc/lib32"
```