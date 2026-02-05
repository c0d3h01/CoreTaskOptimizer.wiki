## Safety Features

- Pattern validation and length limits to avoid regex abuse
- PID checks against `/proc` before applying syscalls
- Exceptions are caught and logged instead of crashing
- Retry logic reduces transient syscall failures

## Known Limits

- Matching uses `/proc/<pid>/comm` not full command line
- Topology detection only probes cpu0 through cpu15
- The 2 GHz performance threshold is heuristic
- Real time scheduling may be blocked by kernel policy

## Risk Notes

- Aggressive real time or affinity policies can starve other tasks
- Some devices may show reduced performance under heavy load

If you need a more conservative profile, edit the policy values in `src/main.cpp`.
