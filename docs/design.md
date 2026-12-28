# Design notes


- The project is split into a small core and a thin command line wrapper. The core has no knowledge of the terminal and can be used as a library.

- Errors are returned as exceptions with short, actionable messages rather than stack traces.

## Trade-offs

- clarity over cleverness
- explicit options instead of magic defaults
- fast startup time matters for a command line tool
