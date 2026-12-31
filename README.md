# blood-lab

Experiments in [Blood](https://github.com/anomalyco/blood), an early pre-alpha
language. Everything here is pinned to Blood 0.0.28 and is for learning, not
for real use.

## Projects

- `build-queue-model/` models jobs that share one build turn and checks, by
  exploring every reachable state, that only one build runs at a time and that
  a waiting job always gets its turn.

## Running

Install Blood 0.0.28 and Clang 16 or newer, then in a project folder:

```sh
blood check
blood test
```
