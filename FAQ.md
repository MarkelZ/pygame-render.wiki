# I have a memory leak, how can I fix it?

One way that memory leaks are commonly introduced with this engine is by forgetting to free the data of a temporary texture.

For example, if you want to render some text onto the screen to show the FPS of the game, you may be doing this:

1. Use `pygame` to draw text with the current FPS on a `Surface` object.
2. Turn the `Surface` object into a OpenGL `Texture` object using this engine's `surface_to_texture` function.
3. Render the texture with the engine's `render_texture` method.

Since you are creating a new texture in every frame of the game, you will have a memory leak unless you free the data of the temporary textures. To do so, you need to call `release` on the texture after you render it:

```py
texture.release()
```

You can also call `release()` on other objects, such as `Shader` and `Layer`.

# Can I repeat a tileable texture?

Yes! When drawing a texture with `render`, you can set the `section` argument to a `pygame.Rect` rectangle that is larger than the texture itself. For example, if you assign `section` the dimensions of the screen, the engine will repeat the texture to cover the whole screen:

```py
engine.render(texture, engine.screen, section=pygame.Rect(0, 0, screen_width, screen_height))
```

# Why does my game run so slowly?

If your game runs slowly but in [`examples/example2.py`](https://github.com/MarkelZ/pygame-render/blob/main/examples/example2.py) you can 
render 1000 sprites at 60+ FPS, chances are that you are performing an expensive operation in every frame. This may include:

- Calling `surface_to_texture` in every frame with large textures.
- Calling `load_texture` in every frame.
- Calling `load_shader_from_path` in every frame.
- Allocating a lot of memory in the fragment shader.

To solve these issues, load all the resources during initialization.

If the problem persists, you can open an issue in the [issue tracker](https://github.com/MarkelZ/pygame-render/issues).

# Why does my texture look blurry when I upscale it?

When upscaling, if you want the texture to look pixelated instead of blurry, you need to import `NEAREST`

```py
from pygame_render import NEAREST
```

and set the filter of your texture to `NEAREST`

```py
texture.filter = (NEAREST, NEAREST)
```

This also works with the texture of a layer:

```py
layer.texture.filter = (NEAREST, NEAREST)
```

# Why does my texture look pixelated when I scale it?

If you don't want the texture to look pixelated, you need to import `LINEAR`

```py
from pygame_render import LINEAR
```

and set the filter of your texture to `LINEAR`

```py
texture.filter = (LINEAR, LINEAR)
```

This also works with the texture of a layer:

```py
layer.texture.filter = (LINEAR, LINEAR)
```

# How can I access the OpenGL objects of the engine?

Take a look at [Accessing OpenGL Objects](https://github.com/MarkelZ/pygame-render/wiki/Feature-Walkthrough#accessing-opengl-objects).