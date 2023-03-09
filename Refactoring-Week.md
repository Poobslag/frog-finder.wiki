Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Sort `card-arrangements.gd` fields (public/private are out of order)
  * `IntermissionPanel` should use onready variables for things like `$Creatures`
  * `RunningShark` and `RunningFrog` could use more comments, for stuff like `PINCER_DISTANCE`
  * Frog's `move()` method has a slightly ambiguous name, and could be something like `update_position`
  * Remove redundant parentheses from running-shark.gd line 102; `... < BITE_DISTANCE):`
----
  * IntermissionPanel's `_spawn_shark` and `_spawn_frog` method have identical code for generating the spawn point
  * Running frog animation should face right, not left
  * IntermissionPanelDemo's "show card" key doesn't work anymore