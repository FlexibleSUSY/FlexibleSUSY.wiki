# Profiling
## Using `callgrind`

To profile an executable with the `callgrind` tool, run

```bash
valgrind \
    --tool=callgrind \
    --separate-threads=yes \
    --dump-instr=yes \
    --simulate-cache=yes \
    --collect-jumps=yes \
    --log-file=valgrind.log \
    --callgrind-out-file=callgrind.log \
    <executable> <args>
```

For example:

```bash
valgrind \
    --tool=callgrind \
    --separate-threads=yes \
    --dump-instr=yes \
    --simulate-cache=yes \
    --collect-jumps=yes \
    --log-file=valgrind.log \
    --callgrind-out-file=callgrind.log \
    models/SM/run_SM.x \
    --slha-input-file=model_files/SM/LesHouches.in.SM \
    --slha-output-file=model_files/SM/LesHouches.out.SM
```

The `callgrind` output file `callgrind.log` can be viewed with `kcachegrind`

    kcachegrind callgrind.log
