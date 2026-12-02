# Original bugs the Xbox hid

Some bugs are in the game's own code, not in the port. On the Xbox they never showed, because the console happened to hold harmless values in memory where the code read something it never set. The recomp runs the same code on a PC, Mac or Steam Deck, where those leftover values differ, so the bug suddenly shows.

This port matches what the original hardware shows. When a bug like this turns up, I fix it in the port (on by default) so the game looks as it did on the Xbox, and keep a switch to run the original code. Each entry below says what you'd see, why, and how to turn the fix off.

## Stage 2-2 floater: cyan body with a black blotch

**What you'd see.** In round 2, stage 2, the floating enemy (and the spiker it turns into) came out a washed, bright cyan instead of a deep blue. Seen from the side, its green band got a lime patch, which made the texture's dark blocks stand out as a black blotch on its underside. On a real Xbox the body is blue and the band is dark all over.

![The floater four ways: xemu and this port without the fix show a washed cyan body; Xbox One hardware and this port with the fix show a blue body with a dark green band](images/floater-4way.png)

*From left: xemu, this port without the fix, Xbox One hardware, this port with the fix. xemu has the same leftover highlight as the unfixed port, so it is no reference here; the hardware is.*

The two hardware references, full frame (the floater is circled):

| Original Xbox | Xbox One (backward compatibility) |
|---|---|
| ![BLiNX round 2-2 on an original Xbox: the floater is blue on top with a dark green band](images/floater-original-xbox.jpg) | ![BLiNX round 2-2 on Xbox One backward compatibility: the floater is blue with a dark green band](images/floater-xbox-one-bc.jpg) |

*Both are frames from gameplay videos. The original Xbox capture is softer from the video capture and re-encoding, but the colours match: a blue body and a dark green band, with no cyan or lime.*

Frames courtesy of:
- Original Xbox: [ZetaKong](https://www.youtube.com/@RetronyashJr), [Blinx 1 The Time Sweeper, Xbox OG gameplay on real hardware](https://www.youtube.com/watch?v=bUOGLisRt7E)
- Xbox One: [★WishingTikal★](https://www.youtube.com/@WishingTikal), [Blinx: The Time Sweeper full game 100% longplay](https://www.youtube.com/watch?v=OFr7LuRuVZU)

Thanks to both for recording the game on real consoles.

### What happened

Every model in the game is built once, when the game loads, by one function that turns the model's data into the vertices the GPU draws. Each vertex carries two colours:

- the **diffuse** colour, the surface's own colour, which the texture is multiplied by;
- the **specular** colour, a highlight that the GPU **adds** on top of the textured pixel.

The function keeps both colours in two local variables on its stack, and fills them from commands in the model's data. Most models have a command that sets the specular colour. The floater doesn't, but its polygons still ask the GPU to add a specular colour. So the function copies its specular variable into every vertex, and that variable was never set: it holds whatever an earlier function left at that spot on the stack.

On the Xbox, that leftover happens to be zero or close to it: a black highlight, which adds nothing. Nobody could see the bug, so it shipped.

The recomp runs the same code, but the stack around it is laid out differently, so a different leftover lands in that spot. In my runs it was `0x003AE660`, a memory address from another function, not a colour at all.

### The calculation

A colour word is `0xAARRGGBB`: alpha, red, green, blue, one byte each, 0 to 255. Read as a colour, the leftover address is:

| | Alpha | Red | Green | Blue |
|---|---|---|---|---|
| `0x003AE660` | `00` = 0 | `3A` = 58 | `E6` = 230 | `60` = 96 |

That's a bright green: (58, 230, 96). The GPU adds it to every pixel of the body, channel by channel, and caps each channel at 255. Take a pixel of the body as the Xbox draws it, a deep teal-blue, from the screenshots above:

| | Red | Green | Blue |
|---|---|---|---|
| body pixel, fix on (as on the Xbox) | 0 | 118 | 143 |
| + leftover "highlight" | + 58 | + 230 | + 96 |
| = sum | 58 | 348 | 239 |
| capped at 255 | **58** | **255** | **239** |

(58, 255, 239) is the washed cyan you'd see. The same spot measured in the broken render is (52, 249, 211), within the blur of the screenshot. Green saturates first, so every shade of blue on the body flattens into the same bright cyan. On the band, the green texture climbs to lime, and only the darkest texels stay dark: that's the black blotch.

The leftover isn't even stable. The game rebuilds its models a few times (at boot, after the intro, when a stage starts), and the word in that spot changes between passes. When a stage starts from the menu, it's `0x003AE660`. The attract demo rebuilds once more and ends up with `0x00000002`, which as a colour is (0, 0, 2), almost black. That's why the floater looked right in the attract demo and wrong in play.

### The fix

Before the model builder runs, the port sets the specular variable to zero: (0, 0, 0), a highlight that adds nothing, which is what the Xbox showed. Models that set their own specular colour overwrite it as before, so they're unchanged.

It's the **Model colour fix** mod on the Mods page of the F10 menu, on by default. Switching it off runs the original code from the next stage load. `RECOMP_FIX_MODEL_VERTEX_COLORS=0` (in `config/launch.env`) also turns it off.

### Other models

I checked every world, the bosses, the last boss and the attract demo. Only this one model picks up the leftover: the floater and the spiker it turns into. Eighteen other models also skip the specular command, but every one of their polygons carries a flag that makes the builder write a zero highlight instead of the variable, so the leftover never reaches them.

*Status: fixed after the 2026.12.1 release; ships in the next one.*
