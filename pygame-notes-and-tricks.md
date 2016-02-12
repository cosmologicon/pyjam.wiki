## pygame.image

### PNGs and color values

On some platforms (Macs in particular), PNGs use the system settings to perform color correction on loading. This is a problem if you expect a certain pixel to have a certain exact color, for instance if you draw a level editor in an image and use different colored pixels for different tiles. Use BMP for level editing instead.

## pygame.surfarray

### pixels_alpha byte ordering bug

Previous versions of pixels_alpha had a bug with respect to byte ordering (big vs little endian). Not sure if it's still an issue, but there's a fix in [greg_pw10](https://pyweek.org/e/greg_pw10/) under the filename `fixes.py`.

## pygame.mixer

### `pygame.mixer.pre_init` keyword arguments

`pygame.mixer.pre_init` documentation is wrong. It does take keyword arguments, but the last one is `buffer`, not `buffersize`:

    pygame.mixer.pre_init(frequency=22050, size=-16, channels=2, buffer=4096)

### Delayed audio

On some platforms, audio played through `pygame.mixer` is delayed. Setting the `buffer` argument to 0 fixes it. This runs the risk of poor audio buffering, but it hasn't been a problem for me.

### Loading sounds

Despite the documentation saying there are several keyword-argument variations for loading sounds, the only one that works consistently for me is to pass a filename as a positional argument:

    pygame.mixer.Sound(filename)