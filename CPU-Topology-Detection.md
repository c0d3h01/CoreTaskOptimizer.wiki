The module discovers performance and efficiency cores by reading sysfs max frequency per core.

## Algorithm

- Read `/sys/devices/system/cpu/cpuX/cpufreq/cpuinfo_max_freq` for cpu0 through cpu15
- Count each readable core as present
- If max frequency is greater than 2,000,000, classify as performance
- Otherwise classify as efficiency

## Fallback Defaults

If detection fails, these defaults are used:

- Performance cores: 4, 5, 6, 7
- Efficiency cores: 0, 1, 2, 3
- Total cores: 8

## Limitations

- Only cpu0 to cpu15 are probed
- The 2 GHz threshold is a heuristic and may not match every SoC

If you need custom behavior, adjust the logic in `src/main.cpp`.
