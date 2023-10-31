Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Order autoload singletons. Alphabetical is fine.
  * Rename IntermissionPanel/Creatures; it now has other things like beach balls sometimes. Turbo Fat calls this 'obstacles'
  * Alphabetize IntermissionPanel keys (KEY_H is out of order)
  * frodoku-rules.gd shouldn't repeat the three `compare_by` method names in so many places. It made a bug harder to fix.
  * A [few places](https://github.com/Poobslag/frog-finder/commit/0863e5cfeba156d27749ccc6f73f8c5ea1feb329) had block comments starting with '#' instead of '##'. Add this to our delint rules.
  * BeachBallTweak throws an error in the editor `scene/resources/packed_scene.cpp:92 - Condition "nc == 0" is true. Returning: nullptr` seemingly because of [Godot #74253](https://github.com/godotengine/godot/issues/74253). This may be because of a circular reference or something. Try to find a workaround.
  * Godot 4 won't let you export for Windows without making the version number something like '1.21.0.0'. Update our 'generate-export-presets' script to do this for us.