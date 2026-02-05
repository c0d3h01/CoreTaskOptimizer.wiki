# Overview

## At A Glance

Core Task Optimizer is a native C++ binary packaged as a Magisk style module. It runs once after boot, scans `/proc`, and applies scheduling, affinity, and IO priority policies to selected system tasks.

## Design Principles

- Use direct syscalls for low overhead and accuracy
- Operate on threads, not just processes
- Keep behavior deterministic and easy to audit
- Fail safely and log every error

## Policy Summary

- High priority group: nice -10 and performance core affinity
- Real time group: SCHED_FIFO priority 50 and performance core affinity
- Background group: nice 5, efficiency core affinity, IO class 3

## Scope

Included:
- System server and UI critical tasks
- GPU and input related worker threads
- Storage and logging background tasks

Excluded:
- App specific per package tuning
- Thermal, governor, or power HAL control
- Continuous runtime monitoring

For exact patterns and policies, see Optimization Targets.
