## Requirements

- Root access with Magisk, KernelSU, or APatch
- Android 8.0 or newer recommended
- A kernel that permits `sched_setscheduler`, `sched_setaffinity`, and `ioprio_set`

## Install From Zip

1. Download the module zip from your release source
2. Open Magisk, KernelSU, or APatch
3. Install the zip and reboot

## Verify Installation

- Wait for boot to complete, then wait another 30 seconds
- Check `/data/adb/modules/task_optimizer/logs/main.log`
- Look for `=== Starting Advanced System Optimization ===`

## Uninstall

Disable or remove the module in your root manager, then reboot.
