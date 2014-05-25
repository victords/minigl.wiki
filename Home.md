Welcome to the MiniGL wiki!

# Getting started with MiniGL

## Installation

MiniGL is available from RubyGems, so all you will need to do is:

```
gem install minigl
```

WARNING: RubyGems has a dependency on the Gosu gem, which has its own dependencies for building and installation (click [here](https://github.com/jlnr/gosu/wiki/Getting-Started-on-Linux) for details). If you have problems when building Gosu, you could try the following command before running `gem install minigl` again:

```
gem install gosu -v 0.7
```

## A First Game

To build a game with MiniGL, you must create a class which inherits from `Gosu::Window` and implement some methods like in the example below:

```ruby
# file: game.rb

require 'minigl'
include AGL

class MyGame < Gosu::Window
  def initialize
    super 800, 600, false # creating a 800 x 600 window, not full screen
    Game.initialize self  # initializing MiniGL for this window
  end

  def update
    # game logic here
  end

  def draw
    # drawing logic here
  end
end

game = MyGame.new
game.show
```

By running the code above, you should see a 800 x 600 window completely filled with black. Note the `include AGL` in the beginning of the file. It is recommended to include this module so you can refer easily to the MiniGL classes (yes, the main MiniGL namespace is "AGL", for historical reasons, I'd say). In this example, the only class from the `AGL` module is `Game`.

### Drawing an Image

OK, a black window isn't properly a game, so let's add something to it. Loading and drawing images with MiniGL is pretty easy, but it requires that your project follows a certain directory hierarchy. Basically, in the same directory as the executable ruby file, you should place a directory called "data". Inside of "data", you must create a directory for each type of resource, i.e., images, sounds, fonts, etc. For images, the directory must be named "img"; for sound effects, it must be "sound/se"; and for songs, it must be "sound/bgm". The example below illustrates a possible directory hierarchy for a MiniGL project:

```
.
|- game.rb
|- data
   |- img
      |- img1.png
      |- img2.png
   |- sound
      |- se
         |- se1.wav
      |- bgm
         |- bgm1.ogg
```

So, let's say we want to draw "img1.png" in the top left corner of the screen. We need to add the following code to the `MyGame` class:

```ruby
...
def initialize
  ...
  @img = Res.img :img1 # loading
end
...
def draw
  @img.draw 0, 0, 0    # drawing
end
...
```

That's it! Some points to be observed:
  * If you want to use subdirectories inside of "img" to better organize your images, then all you need to do to access files in the subdirectory is to pass the argument to `Res.img` with underscores replacing each "/" in the path to the file. For example, to load the file "img/sprite/1.png", you would write:

```ruby
@img = Res.img :sprite_1
```

Please note that this implies that your file names must not have underscores.

  * When drawing an image, three coordinates are given, x, y and z. The top left corner represents x = 0 and y = 0. The x coordinate raises from left to right and y raises from top to bottom. The z coordinate defines the order in which images are painted, so images with higher z indices will cover images with lower z indices. If two images are drawn in the same z coordinate, the order of drawing is the same as of the calls to the `draw` method.