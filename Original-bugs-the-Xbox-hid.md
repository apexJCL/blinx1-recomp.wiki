# Original bugs the Xbox hid

Some bugs are in the game's own code, not in the port. On the Xbox they never showed, because the console happened to hold harmless values in memory where the code read something it never set. The recomp runs the same code on a PC, Mac or Steam Deck, where those leftover values differ, so the bug suddenly shows.

This port matches what the original hardware shows. When a bug like this turns up, I fix it in the port (on by default) so the game looks as it did on the Xbox, and keep a switch to run the original code. Each entry below says what you'd see, why, and how to turn the fix off.

## Stage 2-2 floater: cyan body with a black blotch

**What you'd see.** In round 2, stage 2, the floating enemy's body came out cyan instead of blue. Seen from the side, its green band got a lime patch that made the texture's dark blocks read as a black blotch on its underside. On a real Xbox the body is blue and the band is dark all over.

![The floater in this port with the fix on (left) and on Xbox One hardware (right): blue body, dark green band](images/floater-fix-vs-hardware.png)

*Left: this port with the fix on. Right: Xbox One hardware.*

**Why.** The function that builds a model's vertices reads two colours from the model's data: a diffuse colour and a specular (highlight) colour. Some models never set a specular colour. The code still copies its local slot for it into every vertex, without ever setting that slot. On the Xbox that slot holds a value close to zero, so nothing shows. In the recomp the slot holds a leftover pointer, which as a colour is a bright green-cyan. The game's lighting then adds it to the floater's body.

**The fix.** The slot starts at zero, which is what a model that sets its specular colour to zero would give. Models that set their own specular colour are unchanged. It's the **Model colour fix** mod on the Mods page of the F10 menu, on by default; switching it off runs the original code from the next stage load. `RECOMP_FIX_MODEL_VERTEX_COLORS=0` (in `config/launch.env`) also turns it off.

**Other models.** I checked every world, the bosses, the last boss and the attract demo. Only this one model takes the leftover value: the floater and the spiker it turns into. Eighteen other models also skip the specular colour, but they mark every polygon so the colour is zero anyway. The leftover value changes each time the game rebuilds its models, not per stage, which is why the floater looks right in the attract demo by luck.

*Status: fixed after the 2026.12.1 release; ships in the next one.*
