## AI
Needle Man's AI is broken down into 5 states of behavior. His current state is stored in memory address $031F.
### State $00: Init
This state is only active for a single frame at the very beginning of the fight and sets up some initial values for the boss. Specifically, it sets the $051F timer to 120 frames (to wait for B press) and sets up values for the needle throw that comes afterward, then immediately moves onto state $01.

### State $01: Wait for B press
This state is active during the beginning of the fight, while he is standing and waiting. He will advance onto state $02 if one of the two following conditions occur (whichever occurs first):
* Player presses B on the controller
* 120 frames pass of not pressing B

This state is never returned to again after the initial time.

### State $02: Jumping & throwing needles
First part of this state is the jump up. The game randomly chooses with a 50/50 chance between $0688 (the low jump) and $093C (the high jump). The tables are located at:

```
needle_man_throw_vel_y_sub:
  db $88, $3C                               ; $06A19E |

needle_man_throw_vel_y:
  db $06, $09                               ; $06A1A0 |
```

On the journey down, he will throw 2 needles at the player. Memory address $051F is used in this state as a flag that means "the first needle has been thrown already", and $053F indicates that the second needle has been thrown. These flags are checked for which behavior to perform, and get flagged as soon as the needles are thrown.

As soon as he fully reaches the ground, he will go onto state $03 but set it up in such a way that makes it only an 8-frame pause, rather than the jump toward player.

### State $03: Jump toward player (or pause)
This state CAN be just a pause state that does nothing but wait for a timer. This is dictated by which animation frame he enters the state with. If memory address $05BF is $02, he will just pause for this state. Otherwise, he'll jump toward player. The pause is only used after state $02, needle throwing.

The game randomly chooses with equal chance between 8 possible options that affect both the distance of the jump as well as which state to move onto AFTER the jump. This table describes all 8:

| X speed value       | State to go to after jump  |
| ------------------- | -------------------------- |
| $0000 (straight up) | $04 (headbutt)             |
| $0180 (short hop)   | $02 (needle throw)         |
| $0280 (medium hop)  | $04 (headbutt)             |
| $0000 (straight up) | $04 (headbutt)             |
| $0000 (straight up) | $02 (needle throw)         |
| $0180 (short hop)   | $04 (headbutt)             |
| $0380 (far hop)     | $02 (needle throw)         |
| $0280 (medium hop)  | $04 (headbutt)             |

_NOTE: Even if this is just a pause state these values are all still rolled the exact same way, it's just that the jump X value won't be used. But the next state still is!_

So there's a 5/8 chance of headbutt after jump/pause, and 3/8 chance for needle throw. Also interesting to note that because of how this is set up, it's _guaranteed_ that after a medium hop he will headbutt next, and after a far hop he will needle throw next. Jumping straight up has a 2/3 chance to headbutt after, and short hop is 50/50 between the two.

### State $04: Headbutt
After headbutting, he always goes back to state $03 and sets it up to jump, not pause.

## Animation Sequences
_These are Needle Man's animation sequence ID's, as would be seen in sprite table $05C0:_  
* $26: intro sequence, while he falls down from sky
* $28: throwing a needle
* $29: jumping up, about to needle throw
* $2A: headbutt