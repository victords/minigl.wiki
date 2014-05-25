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
class MyGame < Gosu::Window
  def initialize
    super 800, 600, false # creating a 800 x 600 window, not full screen
    Game.initialize       # initializing the MiniGL functionalities
  end
  
  def update
    # game logic here
  end
  
  def draw
    # drawing logic here
  end
end
```