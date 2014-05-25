Welcome to the MiniGL wiki!

# Getting started with MiniGL

To build a game with MiniGL, you must create a class which inherits from `Gosu::Window` and implement some methods like in the example below:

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