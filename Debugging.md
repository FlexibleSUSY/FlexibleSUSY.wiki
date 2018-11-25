# Debugging

## Using `gdb`

```bash
gdb --args executable executables_command_line_arguments
```

e.g. something like

```bash
gdb --args run_MRSSM2.x --slha-input-file=LesHouches.in.MRSSM2
```

To run the code inside `gdb`, type

    run

and after it crashes, type

    where

to see the history of function calls that led to a crash.

## Using `valgrind`

To debug an executable with `valgrind`, run

```bash
valgrind --log-file=valgrind.log <executable> <args>
```

For example:

```bash
valgrind --log-file=valgrind.log \
    models/SM/run_SM.x \
    --slha-input-file=model_files/SM/LesHouches.in.SM \
    --slha-output-file=model_files/SM/LesHouches.out.SM
```
