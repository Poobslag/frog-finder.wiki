Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Apply consistent syntax for godot issues
  * Remove `randf() >`, `randf <` calls. Only use `randf() <=`
  * Fix functions missing type hint.
  * Godot #58285 is closed, see if we can remove the workarounds.
  * Fix `MIN_VOLUME` comparisons to use `is_equal_approx`
  * Fix code ordering using [regexes pioneered in Turbo Fat](https://github.com/Poobslag/turbofat/wiki/guidelines#code-order).
--------------------------------------------------------------------------------
  * All levels are named '...LevelRules.tscn' except for Fruit Maze, which is just 'FruitMazeRules.tscn'. Maybe that's better, but they should all be the same
  * Resolve "Blend File Format" warning
  * IntermissionPanel doesn't use rounded-style-box.tres, it uses its own thing. Is this deliberate? It seems like an oversight
  * Remove Godot #58285 workaround
--------------------------------------------------------------------------------
  * GameplayPanel should be in its own scene, like IntermissionPanel and MainMenu Panel.
  * MusicPlayer references 'Tween' instead of 'SceneTreeTween' in its comments... and its code!!
--------------------------------------------------------------------------------
  * 64c8db62416892 broke a lot of code because it called `show_front` before the onready variables were initialized. We fixed this in the short term by moving the `show_front` calls after the card is initialized, but a better design would be to have a field like `front_shown` and `back_shown` which you set, and which then show the appropriate sprite in `_ready()`.