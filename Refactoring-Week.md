Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Centralize world info into a config file: see [#244](https://github.com/Poobslag/frog-finder/issues/244)
  * `SUPER_PANIC_DURATION` is used in a weird way; `randf_range(SUPER_PANIC_DURATION, 5.0)` only makes sense if it's a number slightly below 5.0 which defeats the purpose of a constant