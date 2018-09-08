# Debugging

`gdb --args executable executables_command_line_arguments`

e.g. something like

`gdb --args run_MRSSM2.x --slha-input-file=LesHouches.in.MRSSM2`

To run the code, type

`run`

and after it crashes, type

`where`

to see the history of function calls that led to a crash.
