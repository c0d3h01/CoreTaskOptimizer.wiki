There is no runtime configuration file. Policies are defined in code and require a rebuild to change.

## Where to Edit

- Task patterns and groups: `src/main.cpp` in the `config` namespace
- Retry behavior: `MAX_RETRIES` and `RETRY_DELAY_MS`
- Core detection and defaults: `CPUTopology`

## What You Can Change

- Add or remove task name patterns
- Change nice values or SCHED_FIFO priority
- Adjust the performance core threshold
- Change IO priority class for background tasks

After editing, rebuild the binary and package a new module zip.
