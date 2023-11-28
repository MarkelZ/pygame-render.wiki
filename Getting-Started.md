In this section, we will cover the basic usage of `pygame-render`.

If you prefer to look at working examples, check out the [`examples/`](https://github.com/MarkelZ/pygame_render/tree/main/examples) directory.

## Drawing a sprite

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

We will now add some code where we have `# Game logic here!`.

Let's first clear the screen with magenta color (255, 0, 255):

```py
engine.clear(255, 0, 255)
```

Now, draw the sprite at position (100, 100) in screen-pixel coordinates:

```py
engine.render(tex, engine.screen, position=(100, 100))
```

and lastly, we need to call `flip` to show it on the screen:

```
pygame.display.flip()
```

Done! If you run the script, you should see the sprite on the screen at position (100, 100).
The resulting code should be very similar to [`examples/example1.py`](https://github.com/MarkelZ/pygame-render/blob/main/examples/example1.py).

## Applying transformations to the sprite

## Spritesheet animations

## Layers

## Shaders

## UBOs

## sampler2D uniforms
