- A task requires a number of vCPUs. Every CPU core runs exactly one vCPU. A physical CPU has a number of cores. A task can run at most one physical CPU, but on many cores.
- Florian: Every CPU has the same frequency. This assumption might not hold; I have to check.

- Linus
   - LOP is calculated by number of requested CPUs instead of cores.
   - A job reserves a multiple of hosts and tries to be as less wasteful as possible -> best fit of servers