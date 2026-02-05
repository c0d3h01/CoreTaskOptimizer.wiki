## Does it run continuously

No. It runs once after boot and exits.

## Why are some tasks not affected

The module matches `/proc/<pid>/comm` with regular expressions. If the comm name does not match the pattern, the task is skipped.

## Why do I see SCHED_FIFO failures in the log

Some kernels restrict real time scheduling even for root. The module logs the failure and continues.

## Does it change governors or thermal limits

No. It only changes per thread scheduling, nice values, IO class, and CPU affinity.

## How do I disable it

Disable or remove the module in Magisk, KernelSU, or APatch, then reboot.
