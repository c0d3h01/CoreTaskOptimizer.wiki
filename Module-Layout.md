## Key Files

- `module.prop` module metadata and id
- `service.sh` boot entry point
- `bin/` compiled binaries per ABI
- `src/` C++ source code
- `CMakeLists.txt` build configuration
- `build.sh` Android build helper

## Boot Script Behavior

`service.sh` waits for `sys.boot_completed`, sleeps 30 seconds, creates the log directory, and runs the binary.
