# DRAKVUF on a macOS guest: evidence

Logs and screenshots for the macOS guest support proposed in the `macos-guest` branch of this repository.
Nothing in this branch is code: it only holds output of the work, captured on 2026-12-11 unless stated.

Guest: macOS Tahoe 26.7.3 (build 25G342, `xnu-12377.161.15.701.48~2`), Xen 4.22 HVM, 8 vCPUs, host Xeon E5-2683 v4.
DRAKVUF: `macos-guest` rebased on upstream `main` at 1a1fa532, plugins `procmon`, `filetracer`, `socketmon`, `ptracemon` loaded together.
The guest runs a small shell script in Terminal (`id`, `uname`, `touch`, `cat`, `mv`, `rm`, `nc`).

## Screenshots (`screenshots/`)
- `01-guest-desktop-before-tracing.png`: guest desktop before DRAKVUF starts
- `02-guest-terminal-t15.png`, `03-guest-terminal-t30-under-drakvuf.png`: the script running while DRAKVUF traces the VM

## Logs (`logs/`)
| file | content |
|---|---|
| `procmon-demo-execs.log` | every `__mac_execve` of the script, with full image path and command line |
| `procmon-first-60-events.log` | first events of the run (launchd, xpcproxy, fork/exec/exit) |
| `procmon-signals.log` | `psignal_internal` events with sender, target and signal |
| `filetracer-demo-file.log` | create, open, write, close, rename and removal of `/tmp/drakvuf-demo` at the VFS layer |
| `socketmon-demo.log` | DNS sends by mDNSResponder and the `nc` TCP connect to 10.0.0.1:80 |
| `trace-full-first-3000-lines.log` | raw output of the four plugins together |
| `syscalls-sample.txt`, `mach-msg2-sample.txt` | BSD syscalls and decoded `mach_msg2_trap` (MIG routine, receiving process) |
| `procmon-launch-trace.log` | process launches seen during a guest boot of an earlier run |
| `bench-results.txt` | cost of tracing at 8, 4 and 2 vCPUs |
