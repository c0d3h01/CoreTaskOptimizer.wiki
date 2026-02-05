## Log Files

- Main log: `/data/adb/modules/task_optimizer/logs/main.log`
- Error log: `/data/adb/modules/task_optimizer/logs/error.log`

## Rotation

- The main log rotates when it exceeds 1 MB
- The old file is renamed to `main.log.old`

## Typical Log Entries

- Start and end markers for each run
- Per group progress lines
- Failures with the thread id and operation name

## Quick Checks

- Confirm the module folder exists and matches the module id
- Confirm `service.sh` ran after boot
- Check for SCHED_FIFO or permission errors in `error.log`

If issues persist, see Troubleshooting.
