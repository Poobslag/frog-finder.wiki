Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Replace connect calls like `PlayerData.connect("world_index_changed", Callable(self, "_on_player_data_world_index_changed"))` with `PlayerData.world_index_changed.connect(_on_player_data_world_index_changed)`.
  * Centralize world info into a config file: see [#244](https://github.com/Poobslag/frog-finder/issues/244)
  * Random demos like 'BackgroundDemo' shouldn't play music, unless they have specific code to do so. Currently, MusicPlayer is a singleton and loads in every scene, playing music.
  * Code warning: `_update_caches: AnimationMixer: 'show', Value Track: '.:rotation' has different interpolation types for rotation between some animations which may be blended together. Blending prioritizes angle interpolation, so the blending result uses the shortest path referenced to the initial (RESET animation) value.`