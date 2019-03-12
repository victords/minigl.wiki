This is the unofficial MiniGL tutorial!

MiniGL aims for a fast 2D game development with Ruby.
Considering you have already set up your environment with Ruby, Gosu, MiniGL
and other dependencies, I will try to shortly introduce the basics of MiniGL
features separatedly. This page will cover the following:

  * [Basic Structure](#basic-structure)
  * Shapes and Images
  * Keyboard and Mouse
  * GUI and User Input
  * Sounds
  * Sprites
  * Physics
  * Maps
  * Threading

## <a name="basic-structure">Basic Structure</a>

To build a game with MiniGL, you must create a class which inherits from `MiniGL::GameWindow` and implement the following methods:

```ruby
# file: basic.rb
require 'minigl'

# including MiniGL module so we can easily call its classes
include MiniGL

# defining a few constants we will use as window size
WINDOW_WIDTH = 1066
WINDOW_HEIGHT = 600

class MyGame < GameWindow
  def initialize
    # this method is called once when the game begins,
    # here we will initialize everything we need from start

    # creating a wide windowed game
    super WINDOW_WIDTH, WINDOW_HEIGHT, false
  end

  def update
    # this method is called for every update in the game logics
    # as events, positions, status variables,  calculations, etc.
  end

  def draw
    # this method is called after updates for refreshing the game graphics
  end
end

game = MyGame.new
game.show
```