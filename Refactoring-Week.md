Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Avoid 'yield(get_tree().create_timer' calls, they are susceptible to warnings and bugs when scenes unload
  * Comment signals and signal parameters
  * Replace `#` with `##` for method/field documentation
  * PlayerData should be an autoload singleton.
  * Replace/remove CuteButton. It's only used in one place (the ByeBye hand)
  * Remove unused `_id` https://github.com/Poobslag/frog-finder/blob/main/project/src/main/running-frog.gd#L99