Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * `RunningShark` and `RunningFrog` could use more comments, for stuff like `PINCER_DISTANCE`
  * `IntermissionPanel` should use onready variables for things like `$Creatures`
  * Running frog animation should face right, not left
  * Frog's `move()` method has a slightly ambiguous name, and could be something like `update_position`
  * Sort `card-arrangements.gd` fields (public/private are out of order)
  * Remove redundant parentheses from running-shark.gd line 102; `... < BITE_DISTANCE):`
  * IntermissionPanelDemo's "show card" key doesn't work anymore
  * IntermissionPanel's `_spawn_shark` and `_spawn_frog` method have identical code for generating the spawn point