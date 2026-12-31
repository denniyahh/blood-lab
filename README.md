# blood-lab

Experiments in [Blood](https://github.com/anomalyco/blood), an early pre-alpha
language. Everything here is pinned to Blood 0.0.28 and is for learning, not
for real use.

## Projects

- `build-queue-model/` models three jobs that share one or two build turns,
  and checks its rules by exploring every reachable state:
  - no more builds run than there are turns;
  - the oldest waiter starts first, so a waiter is passed by two builds at most;
  - a job killed while it runs or waits leaves something behind, and one sweep
    cleans it up;
  - a killed job that asks again joins at the back;
  - a waiter always gets its turn, unless it is killed first.

  Each rule has a control test that switches it off and expects a failure.
  Not modelled yet: waiting for free memory, giving up the wait after a time
  limit, and a waiter that has stalled without being killed.

## Running

Install Blood 0.0.28 and Clang 16 or newer, then in a project folder:

```sh
blood check
blood test
```
