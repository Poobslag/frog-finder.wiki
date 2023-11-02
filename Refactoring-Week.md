Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * BeachBallTweak throws an error in the editor scene/resources/packed_scene.cpp:92 - Condition "nc == 0" is true. Returning: nullptr seemingly because of Godot #74253. This may be because of a circular reference or something. Try to find a workaround.

