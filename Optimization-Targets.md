This page lists the exact task name patterns and policies applied to each group.

## High Priority Group

Patterns:
- `servicemanag`
- `zygote`
- `system_server`
- `surfaceflinger`
- `kblockd`
- `writeback`
- `Input`
- `composer`

Policy:
- Nice -10
- Performance core affinity
- Applied to all threads of each matching process

## Real Time Group

Patterns:
- `kgsl_worker_thread`
- `crtc_commit`
- `crtc_event`
- `pp_event`
- `fts_wq`
- `nvt_ts_work`

Policy:
- SCHED_FIFO priority 50
- Performance core affinity
- Applied to all threads of each matching process

## Background Group

Patterns:
- `f2fs_gc`
- `wlan_logging_th`

Policy:
- Nice 5
- Efficiency core affinity
- IO priority class 3
- Applied to all threads of each matching process

## Notes

- Patterns are matched as regular expressions
- Matching is based on `/proc/<pid>/comm`, not full command line
