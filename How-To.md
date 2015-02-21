This is the official MiniGL 2.x tutorial!

MiniGL aims for a fast **2D game** development with Ruby. So let's go through a fast tutorial on how to get a game running with MiniGL.

## Installation

MiniGL is available from RubyGems, so all you will need to do is:

```
gem install minigl
```

**WARNING**: MiniGL has a dependency on the Gosu gem, which has its own dependencies for building and installation (click [here](https://github.com/jlnr/gosu/wiki/Getting-Started-on-Linux) for details). After you install these dependencies, try running `gem install minigl` again. On Windows, the installation should run seamlessly.

## Testing

To make sure that everything went smoothly in the installation, you should run some tests. In order to do that, you must first navigate to the gem's root directory. The path should be something like `<YOUR_RUBY_HOME>/gems/ruby-<VERSION>/gems/minigl-<VERSION>`.

Once you get there, you may execute two different tests: the unit tests and the "game" tests. To run unit tests, simply do:

```
rake test
```

The output must show 0 errors and 0 failures, of course. The "game" tests are simply three very basic "games" provided along with the gem itself. Run them with:

```
ruby test/game.rb
```

and

```
ruby test/iso_game.rb
```

and also

```
ruby test/mov_game.rb
```

If the window opens and shows some image and text, in the first case, a green isometric map in the second, and some ramps, an elevator and a controllable square in the last, then it's all right. Let's get to the real work!

**NOTICE**: you can generate HTML documentation for MiniGL by running, in the same directory above:

```
rake doc
```

A "doc" folder will be created. Inside of it, open "index.html" for the documentation home page. Or, you could just access [this page](http://www.rubydoc.info/gems/minigl).

## A First Game

To build a game with MiniGL, you must create a class which inherits from `MiniGL::GameWindow` and implement some methods like in the example below:

```ruby
# file: game.rb

require 'minigl'
include MiniGL

class MyGame < GameWindow
  def initialize
    super 800, 600, false # creating a 800 x 600 window, not full screen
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

By running the code above, you should see a 800 x 600 window completely filled with black. Note the `include MiniGL` in the beginning of the file. It is recommended to include this module so you can refer easily to the MiniGL classes. The only class from the `MiniGL` module used above is `GameWindow`.

### Drawing an Image

OK, a black window isn't properly a game, so let's add something to it. Loading and drawing images with MiniGL is pretty easy. Suppose you have the following directory structure for your project:

```
.
|- game.rb
|- data
   |- img
      |- img1.png
      |- img2.png
   |- sound
      |- se1.wav
   |- song
      |- bgm1.ogg
```

Then, let's say we want to draw "img1.png" in the top left corner of the screen. We need to add the following code to the `MyGame` class:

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

That's it! The details of how this works will come in the next section. For now, let's take note that, when drawing an image, three coordinates are given, x, y and z. The top left corner represents x = 0 and y = 0. The x coordinate raises from left to right and y raises from top to bottom. The z coordinate defines the order in which images are painted, so images with higher z indices will cover images with lower z indices. If two images are drawn in the same z coordinate, the order of drawing is the same as of the calls to the `draw` method.

### Resource Management

You might be wondering what is that `Res` thing that we use for loading images. It is actually a class (from the `MiniGL` namespace) which takes care of loading and unloading not only images but other types of resources, like sounds, songs, and fonts too. Most of its methods have some parameters with default values, so let's take a look at the ones related to images:

```ruby
# Inside of the Res class...
def img id, global = false, tileable = false, ext = '.png'
  ...
end
```

The first parameter, `id`, is a symbol representing the path to the image, relative to a predefined directory. In the example of the previous section, we specified the file "data/img/img1.png" by simply providing `:img1`. That's because the default directory in which `Res` will look for images is "data/img". Furthermore, the default extension for images, as seen above, is ".png". The default directory can be changed via the `Res.prefix=` and `Res.img_dir=` methods.

`global` is more related to the resource management purposes: one of the advantages of using `Res` rather than loading images in the "gosu" way, is that when you ask to load an image that has already been loaded, it doesn't do all the processing again, it just returns a reference to the previously loaded image. But suppose you have a game with various stages, each stage with a different scenario and different creatures. You might not want the sprites for those "specific" creatures to be in memory during the whole execution time of the game. So, when the player leaves the stage, you call `Res.clear` and all non-global images will be released. Images loaded with `global` set to `true` - a good example for that are elements of the game interface, like buttons or cursors -, though, will remain in memory.

The `tileable` parameter basically encapsulates an option provided by Gosu. When you want an image to be used as tiles, i.e., you will draw this image many times, sibe by side, then you will want to set `tileable` to `true`. This is **not** exactly the same as loading a **tileset**, which we will cover later.

Finally, the `ext` parameter represents the extension for the file being loaded (note that you didn't need to provide it in the symbol). The default is PNG because it's the most common format that supports alpha (opacity), and most sprites in a game will make use of that. For backgrounds, though, you might want to load some JPGs, so you just need to go a little further in the method call.

### User Input

Now that we have drawn our image, let's make the game a bit more interactive (actually, it is not interactive at all by this moment). You can easily handle user input from the mouse and keyboard with MiniGL (and a joystick module is under construction...). All you need is to use the methods from the `KB` and `Mouse` classes (again, from `MiniGL`).

First, let's say you want to move the image according to the arrow keys pressed by the user. We will need variables for the x and y coordinates, and we'll change those variables as the keys are pressed. Look:

```ruby
class MyGame ...
  def initialize
    ...
    @x = 0
    @y = 0
  end
  
  def update
    KB.update
    @y -= 1 if KB.key_down? Gosu::KbUp
    @x += 1 if KB.key_down? Gosu::KbRight
    @y += 1 if KB.key_down? Gosu::KbDown
    @x -= 1 if KB.key_down? Gosu::KbLeft
  end
  
  def draw
    @img.draw @x, @y, 0
  end
end
```

We added just seven lines and now the player freely controls the position of the image! Notice the following:
* You must call `KB.update` to have the keyboard events refreshed in every frame.
* The parameter for the `key_down?` method (and other methods of `KB` that we will see later) is a constant declared in the Gosu namespace. I didn't change that because there are lots of constants like that, and I felt it would be a waste of memory with little gain. You may include the `Gosu` namespace as well, to make it easier to type.

Good, but not really impressive, as you could easily check if a key is down using Gosu's `Window#is_key_down?` method. However, the `KB` class becomes really handy when you have to check for other kinds of events on the keyboard: whether the key has been pressed in the current frame, whether it's been released in the current frame, whether it's been continuously held down in the last frames... The only method provided by Gosu is `is_key_down?`, whereas MiniGL provides, alongside `KB.key_down?`, these:
* `KB.key_pressed?`: returns `true` if the key passed as argument has been pressed in the current frame, i.e., it is down now, but wasn't down in the previous frame.
* `KB.key_released?`: the opposite of `key_pressed?`, returns `true` if the key was down in the previous frame and is not currently down.
* `KB.key_held?`: returns `true` if the key has been held down for an initial delay, and respects a given interval in frames. The initial delay is defined by `G.kb_held_delay` and the interval is `G.kb_held_interval`.

Okay, now let's take a look in the `Mouse` class. Say you want to draw the image in the point where the user clicks. Well, that will be easy:

```ruby
class MyGame ...
  ...
  def needs_cursor?
    true
  end
  
  def update
    ...
    Mouse.update
    if Mouse.button_pressed? :left
      @x = Mouse.x - @img.width / 2
      @y = Mouse.y - @img.height / 2
    end
  end
end
```

And it's done. Clarifying the details:
* The `needs_cursor?` method is also provided by Gosu, and simply defines whether the default system cursor will appear over the game window. In this case we had it enabled to allow the user to see where he is clicking.
* The same rule of `KB.update` applies to `Mouse.update`.
* We used `@img.width` and `@img.height` to place the image nicely centered on the point where the click happened.
* Differently from the `KB` methods, the `Mouse` methods receive a neat symbol indicating which mouse button to check. The available values are `:left`, `:middle` and `:right`.

Using the `Mouse.button_down?` and `Mouse.button_released?` methods, you can check the same kinds of events we already described for the keyboard. Moreover, the `Mouse` class provides a `double_click?` method, which allows you to check for a double click on any of the three mouse buttons! Finally, there's also an `over?` method, to which you pass parameters of a rectangular area (x coordinate, y coordinate, width and height), and it returns whether the mouse cursor is over - inside - the given area.

### User controls

What if we wanted to provide the user with the possibility to return the sprite to its starting position? We could create something like a "Restart" button to achieve that. In fact, that's what we'll do, because it gets really simple to do that with MiniGL. Let's add some code to our game:

```ruby
...
  def initialize
    ...
    @font = Res.font :font1, 20
    @btn = Button.new(600, 550, @font, "Restart", :btn) {
      @x = @y = 0
    }
  end
  ...
  def update
    ...
    @btn.update
  end

  def draw
    @btn.draw
  end
...
```

And that's all for now! Notice we have introduced two features of MiniGL here: the fonts and the buttons. The `Res.font` method actually returns a `Gosu::Font` object, which offers some simple methods to draw texts. The first argument for `Res.font` is the name of the font file, using the same pattern as in `Res.img` (but the default directory now is 'data/font', which can be changed by the `Res.prefix` and `Res.font_dir` attributes). The default extension is '.ttf', so it wasn't provided in this case (if your font file is not a TTF file, use the fourth parameter to specify the extension). The second argument is the size to load the font, in pixels (this will correspond approximately to the height of the tallest characters drawn).

And then, there's the `Button`. This class provides a really handy way to create functional buttons, whose actions are defined very easily via a block passed to the constructor. The other arguments are, in order:
* The x-coordinate to draw the button at.
* The y-coordinate to draw the button at.
* The `Font` object that will be used to draw the button's text.
* The text of the button.
* The image of the button. This image must have a specific format: it will be loaded as four images placed vertically in a column. For example, if you want your button to appear as a 100 x 30 rectangle, you should draw four 100 x 30 rectangles vertically adjacent to each other, resulting in a 100 x 120 pixels image. But why draw it four times? Actually, each of the four images is used for a different state of the button. The first is the normal state, the second is the mouse-hover state, the third is the clicked state and the last is the disabled state. Just draw four different colored rectangles for the image, test the game and see what happens (to test the disabled image, you will need to set the button's `enabled` attribute to `false`)!

As we're talking about user controls, let me introduce one of the greatest features provided by MiniGL (in my humble opinion): the `TextField`. It is exactly what it sounds like: a text input where you freely type and the characters show up as you do it, and there's a blinking cursor indicating where the character will be inserted. With MiniGL, you can include such component in your game with a minimal effort:

```ruby
...
  def initialize
    ...
    @txt = TextField.new 600, 10, @font, :textField
  end
  ...
  def update
    ...
    @txt.update
  end

  def draw
    @txt.draw
  end
...
```

It looks a lot like the way you use a Button. However, there's a lot of additional optional parameters, both for buttons and text fields, which you can provide to the constructor to get a more customized experience (things like the color of the text, an image for the cursor, character limit... you can find information about all of them in the [documentation](http://www.rubydoc.info/gems/minigl) of the gem). The image for the TextField is mandatory, but, for testing, a simple white rectangle will do.

**Important**: the text field is very nice and all, but for now it will work more nicely with english or brazilian portuguese keyboards, because detecting keyboard layouts and adapting the set of Gosu key codes to these layouts is quite hard, and I haven't found a good way to do that so far.&nbsp;&nbsp;:(  
The default layout assumed is 'en-us', but you can change it to 'pt-br' via the constructor or the `locale` attribute. For basic input like letters and numbers, though, you should have no problem.

### Writing Text

Another common element in a game screen is text. I have showed you components which have text associated with them, but haven't showed how to draw simple, static text into the screen. So, let's get to it: the `TextHelper` class will help us. With `TextHelper`, you can easily draw a line of text, one or more paragraphs, align text to the left, center or right, and even draw justified text! Check this out:

```
...
  def initialize
    ...
    @th = TextHelper.new @font
  end
  ...
  def draw
    ...
    @th.write_line "Here's some left-aligned text...", 10, 200, :left, 0xffffff
    @th.write_line "...and some centered text...", 400, 240, :center, 0xffffff
    @th.write_line "...and some right-aligned text too!", 790, 280, :right, 0xffffff
    @th.write_breaking "This is a justified paragraph. Yeah, that's right, you define a width and all lines will have that same width.\nWell, except for the last line in each paragraph...", 10, 320, 300, :justified, 0xffffff
  end
...
```

Test the game and you will be amazed by how the text distributes on the screen! And it is just that easy. As you may have noticed, you may include line breaks in the text passed to `write_breaking`, but don't do that for `write_line` (an error will be thrown).

For `write_line`, you can specify the color and alpha of the text, as well as two possible effects: shadow and border. The following two lines will draw a white text with a red border and a blue text with a partially transparent black shadow:

```
@th.write_line 'Bordered text', 0, 0, :left, 0xffffff, :border, 0xff0000, 2
@th.write_line 'Shadowed text', 0, 50, :left, 0x0000ff, :shadow, 0, 3, 0x80
```

The sixth argument is the effect type; the seventh is the effect color; the eighth is the effect size (i.e., the thickness of the border or the distance between the text and the shadow); finally, the ninth is the opacity of the border or shadow. The tenth argument will be the text opacity.

For `write_breaking`, for now, you can't specify effects, but you can specify the color and opacity of the text, via the sixth and seventh arguments. The fourth parameter of this method is the maximum width for the lines.

The coordinates for drawing the text (second and third parameters of both methods) work as follows:

* If the mode is :left, the first coordinate will be the left limit for the text (all the text will be drawn from this point to the right).
* If the mode is :center, the first coordinate will be the center of the text (it will be equally distributed to the left and to the right of this point).
* If the mode is :right, the first coordinate will be the right limit for the text (all the text will be drawn from this point to the left).
* If the mode is :justified, the first coordinate works the same as for :left.
The second coordinate is, for all modes, the upper limit of the text (all text will be drawn from this point down).