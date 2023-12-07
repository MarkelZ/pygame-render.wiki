This section covers the basic usage of `pygame-render`.

If you prefer to look at working examples, check out the [`examples/`](https://github.com/MarkelZ/pygame_render/tree/main/examples) directory.

# Drawing a sprite

We will start by importing `pygame`, as well as the `RenderEngine` class from `pygame_render`:
```py
import pygame
from pygame_render import RenderEngine
```

Next, initialize pygame:
```py
pygame.init()
```

Now we can create the render engine by specifying the screen resolution, we will do 900x600:

```py
engine = RenderEngine(900, 600)
```

Let's store an image called `sprite.png` in the directory where this script is located. 
We can load this image with the `load_texture` function:

```py
sprite = engine.load_texture('sprite.png')
```

We will now make a game-loop:

```py
clock = pygame.time.Clock()
running = True
while running:
    # Tick the clock at 60 frames per second
    clock.tick(60)

    # Game logic here!
    # ...

    # Process events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
```

We will be adding some code where we have `# Game logic here!`.

Let's first clear the screen with magenta color (255, 0, 255):

```py
engine.clear(255, 0, 255)
```

Now, draw the sprite at position (100, 100) in screen-pixel coordinates:

```py
engine.render(sprite, engine.screen, position=(100, 100))
```

and lastly, we need to call `flip` to show it on the screen:

```
pygame.display.flip()
```

Done! If you run the script, you should see the sprite on the screen at position (100, 100).
The resulting code should be very similar to [`examples/example1.py`](https://github.com/MarkelZ/pygame-render/blob/main/examples/example1.py).

# Applying transformations to the sprite

The function `RenderEngine.render` takes these parameters:

- `tex (Texture)`: The texture to render.
- `layer (Layer)`: The layer to render onto.
- `position (tuple[float, float])`: The position (x, y) where the texture will be rendered. Default is (0, 0).
- `scale (tuple[float, float] | float)`: The scaling factor for the texture. Can be a tuple (x, y) or a scalar. Default is (1.0, 1.0).
- `angle (float)`: The rotation angle in degrees. Default is 0.0.
- `flip (tuple[bool, bool] | bool)`: Whether to flip the texture. Can be a tuple (flip x axis, flip y axis) or a boolean (flip x axis). Default is (False, False).
- `section (pygame.Rect | None)`: The section of the texture to render. If None, the entire texture is rendered. Default is None.
- `shader (Shader)`: The shader program to use for rendering. If None, a default shader is used. Default is None.

We can use position, scale, and angle to transform the sprite. 
For example, we can draw the sprite at position (200, 200), scaled up by a factor of 2, and with an angle of 45 degrees:

```py
engine.render(sprite, engine.screen, position=(200, 200), scale=2, angle=45)
```

You can run the script again to see the difference.

The `flip` parameter can be used to specify whether we want to flip the texture. We can set `flip=(True, False)` to flip it horizontally, `flip=(False, True)` to flip it vertically, and `flip=(True, True)` to flip both axes.

The `section` parameter can be used to specify a subsection of the sprite that you want to render.
For example, if you set `section = pygame.Rect(0, 0, 10, 10)`, then you will only render a 10x10 subsection of the sprite.
This is particularly useful for rendering individual frames of an animation using a sprite sheet, like in [`examples/example3.py`](https://github.com/MarkelZ/pygame-render/blob/main/examples/example3.py). You can also pass a rectangle that is larger than the original texture,
in which case the engine will repeat the texture, which is useful for filling a background with a tiling texture for example.

# Layers

Look at [`examples/example5.py`](https://github.com/MarkelZ/pygame-render/blob/main/examples/example5.py).

# Shaders

Look at [`examples/example2.py`](https://github.com/MarkelZ/pygame-render/blob/main/examples/example2.py).

# Uniform blocks (send an array of uniforms)

Look at [`examples/example4.py`](https://github.com/MarkelZ/pygame-render/blob/main/examples/example4.py).

# `sampler2D` uniforms (send textures as uniforms)

Look at [`examples/example6.py`](https://github.com/MarkelZ/pygame-render/blob/main/examples/example6.py).
