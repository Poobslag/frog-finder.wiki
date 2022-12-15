Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

 * Remove unused `_id` https://github.com/Poobslag/frog-finder/blob/main/project/src/main/running-frog.gd#L99
 * Comment signals and signal parameters
 * Replace `#` with `##` for method/field documentation
 * Replace/remove CuteButton. It's only used in one place (the ByeBye hand)
----
 * Avoid 'yield(get_tree().create_timer' calls, they are susceptible to warnings and bugs when scenes unload
----
 * PlayerData should be an autoload singleton.
