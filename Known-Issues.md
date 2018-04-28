## Linux

If you are running into a `MediaException` that says `Could not create player!`, then it is highly likely that you are missing `libavcodec.so` and `libavformat.so` or their versions are not supported. This can be fixed by following the instructions [here](https://github.com/AlmasB/FXGLGames/issues/1).

## Ubuntu 16.04 AnimationTimer runs too fast

Run the JVM with `-Dquantum.mutithreaded=false`

## Q: I get an error `X` when I run my game.

A: FXGL has a relatively robust exception handling mechanism. First, read what the error type is, then read what the error message is. It is highly likely that you can fix the issue given that information. If not, contact details are below.

## Contact Details

Contact details are found [here](https://github.com/AlmasB/FXGL/wiki/Contact)