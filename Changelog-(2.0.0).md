Here is a detailed list of what has changed from MiniGL version 1.3.10 to version 2.0.0:

* The namespace containing all classes and modules is now called `MiniGL`.
* The main class for the game now must inherit `MiniGL::GameWindow` instead of `Gosu::Window`.
* A new class, `G`, keeps references to important objects and constants, such as the game window itself.
* The `Res` class now offers much more control over the default paths for resources.
* The `Sprite` class now offers a `visible?` method.
* The `Effect` class now offers the capability of playing a sound upon object creation.
* The `Ramp` class and the `Movement` module have been improved, providing a much more realistic interaction between objects and ramps. Additionally, the `cycle` method from `Movement` now offers a better syntax.
* The `TextHelper` class now offers the possibility of drawing shadowed and bordered text.
* Two new form components have been added: `ProgressBar` and `DropDownList`.
* The `Button` class now offers control over the text color in different button states, and exposes some basic attributes.
* The key detection of the `TextField` has been a little flexibilized, allowing for english or brazilian portuguese keyboard layouts (still not completely covered...).

Although it has been a lot of improvements, some others are already planned, and will come also in the 2.x series.

This new version brought some bug fixes and code improvements as well, so that it more closely complies with the Ruby best practices.