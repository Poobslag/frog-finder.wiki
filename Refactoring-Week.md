Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Change spacing in `",Callable`. It should have a space.

----

  * Replace `emit_signal("foo")` calls with `foo.emit`
  * Does Godot 4 follow different signal naming conventions? `_on_main_menu_panel` instead of `_on_MainMenuPanel`? If so, we should either make our older conventions more enforced, or change our code to follow the new conventions.
  * Godot 4 lets you export a node type directly. It handles the nodepath behind the scenes and you just get a node. See if you can replace all of your NodePath exports with this.
