## AI
Needle Man's AI is broken down into 5 states of behavior.
### State $00: Init
This state is only active for a single frame at the very beginning of the fight and sets up some initial values for the boss. Specifically, it sets the $051F timer to 120 frames (to wait for B press) and sets up values for the needle throw that comes afterward, then immediately moves onto state $01.

### State $01: Wait for B press
This state is active during the beginning of the fight, while he is standing and waiting. He will advance onto state $02 if one of the two following conditions occur (whichever occurs first):
* Player presses B on the controller
* 120 frames pass of not pressing B

This state is never returned to again after the initial time.

### State $02: Jumping & throwing needles


### State $03: Jump toward player (or pause)
### State $04: Headbutt

## Animation Sequences
_These are Needle Man's animation sequence ID's, as would be seen in sprite table $05C0:_  
* $26: intro sequence, while he falls down from sky
* $28: throwing a needle
* $29: jumping up, about to needle throw
* $2A: headbutt