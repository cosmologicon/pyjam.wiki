# pygame notes and tricks

Notes about when the pygame API doesn't work quite how I expect it, or there are cross-platform compatibility issues.

## pygame.Rect

Non-integer rects are not supported, although they don't crash as of pygame 2.0. It seems like the behavior differs between pygame 1.9 and 2.0. Check all uses of `pygame.Rect` to make sure you're only using integers.

## pygame.Surface

### convert

Always call `convert` or `convert_alpha` on a Surface after creating it.

### centering a blit

Simplest way to blit an image `img` to a surface `surf` so that it's centered at a point `(px, py)`:

    surf.blit(img, img.get_rect(center = (px, py)))

## pygame.image

### PNGs and color values

On some platforms (Macs in particular), PNGs use the system settings to perform color correction on loading. This is a problem if you expect a certain pixel to have a certain exact color, for instance if you draw a level editor in an image and use different colored pixels for different tiles. Use BMP for level editing instead.

## pygame.surfarray

### Alpha channel for `pygame.surfarray`

Make sure that any Surfaces you pass to `pygame.surfarray` methods have an alpha channel. It tends to fail on Mac if the alpha channel is not present:

    >>> import pygame
    >>> screeen = pygame.display.set_mode((100, 100))
    >>> pygame.surfarray.pixels3d(screen.convert())
      ...
    ValueError: unsupport colormasks for 3D reference array

Changing from `screen.convert` to `screen.convert_alpha` fixes the issue in this case.

### pixels_alpha byte ordering bug

Previous versions of pixels_alpha had a bug with respect to byte ordering (big vs little endian). Not sure if it's still an issue, but there's a fix in [greg_pw10](https://pyweek.org/e/greg_pw10/) under the filename `fixes.py`.

### type conversion

Latest versions of numpy don't allow you to implicitly assign to int arrays with float values, so this will fail:

    pygame.surfarray.pixels_alpha(surf)[:,:] *= 0.5

Instead you have to do it like this:

    arr = pygame.surfarray.pixels_alpha(surf)
    arr[:,:] = (arr[:,:] * 0.5).astype(arr.dtype)
    del arr

## pygame.mixer

### `pygame.mixer.pre_init` keyword arguments

`pygame.mixer.pre_init` documentation is wrong. It does take keyword arguments, but the last one is `buffer`, not `buffersize`:

    pygame.mixer.pre_init(frequency=22050, size=-16, channels=2, buffer=4096)

### `pygame.mixer.music.play` keyword arguments

Keyword arguments were not accepted before version 1.9.2:

    >>> pygame.version.ver
    '1.9.1release'
    >>> pygame.mixer.music.play(loops=-1)
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    TypeError: play() takes no keyword arguments

Say `pygame.mixer.music.play(-1)` instead.

### Delayed audio

On some platforms, audio played through `pygame.mixer` is delayed. The `buffer` argument defaults to 4096 samples. Setting it to a small number of samples (like 1) fixes it. This supposedly runs the risk of poor audio buffering, but it hasn't been a problem for me. Don't set it to 0, since that seems to give you the same behavior as the default.

### Loading sounds

Despite the documentation saying there are several keyword-argument variations for loading sounds, the only one that works consistently for me is to pass a filename as a positional argument:

    pygame.mixer.Sound(filename)

If you want to use the `buffer` type for procedural sounds, use `pygame.sndarray` instead:

    # Sine wave (assuming 16-bit stereo setup)
    samples = [32768 + 32000 * math.sin(0.1 * j) for j in range(5000)]
    sound = pygame.sndarray.make_sound(numpy.int16(numpy.array(zip(samples, samples))))

### Waiting for sound completion

There's no way to test whether a given sound is still playing from the `Sound` object itself. Either use the clock and calculate based on the length of the sample, or pay attention to which channel it gets played on:

    channel = sound.play()
    while channel.get_busy():
        pass
    # sound is done playing

## pygame.font

### Use os.path.join for specifying font names

Usually front slashes work on Windows, but I had trouble with front slashes being used in a call to `pygame.font.Font`. Changing to `os.path.join` fixed it.

By the way, here's a command in case somebody uses double backslashes (`\\`) for directory separators:

    find . -name "*.py*" | xargs sed "s|\\\\\\\\|/|g" --in-place

## Packaging

### py2exe for Windows packaging

This is what I've used to package pygame games. It's a huge pain, and I can't get it to work anymore. If I can find my notes I'll put them here.

### Other things I haven't tried

* https://github.com/bendmorris/static-python
* [Docker](https://www.fullstackpython.com/docker.html)
