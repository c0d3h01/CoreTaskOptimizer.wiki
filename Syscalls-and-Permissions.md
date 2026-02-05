Core Task Optimizer uses direct Linux syscalls. These require root and kernel support.

## Syscalls Used

- `sched_setaffinity` to pin threads to specific cores
- `sched_setscheduler` with `SCHED_FIFO` for real time priorities
- `setpriority` for nice adjustments
- `ioprio_set` for IO priority class changes

## Permissions

- The binary must run as root
- Some kernels restrict real time scheduling even for root
- IO priority changes may be ignored on some kernels

## Failure Handling

- Each syscall is retried up to 3 times
- Failures are logged to `/data/adb/modules/task_optimizer/logs/error.log`
- The module continues even if some operations fail
