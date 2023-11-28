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
# Main game loop
clock = pygame.time.Clock()
running = True
while running:
    # Tick the clock at 60 frames per second
    clock.tick(60)

    # 
    # 

    # Process events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
```