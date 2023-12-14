Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Replace connect calls like `PlayerData.connect("world_index_changed", Callable(self, "_on_player_data_world_index_changed"))` with `PlayerData.world_index_changed.connect(_on_player_data_world_index_changed)`.
  * Centralize world info into a config file: see [#244](https://github.com/Poobslag/frog-finder/issues/244)
  * Random demos like 'BackgroundDemo' shouldn't play music, unless they have specific code to do so. Currently, MusicPlayer is a singleton and loads in every scene, playing music.
  * `SUPER_PANIC_DURATION` is used in a weird way; `randf_range(SUPER_PANIC_DURATION, 5.0)` only makes sense if it's a number slightly below 5.0 which defeats the purpose of a constant