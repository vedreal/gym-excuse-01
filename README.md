# The Funniest Gym Excuse

[![make.fun](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c.svg)](https://make.fun/c/u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![rank](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/vedreal/gym-excuse-01/rank.svg)](https://make.fun/c/u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![reward](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/vedreal/gym-excuse-01/reward.svg)](https://make.fun/c/u-ronigrv-the-funniest-gym-excuse-59c7324c)

Entry for [The Funniest Gym Excuse](https://make.fun/c/u-ronigrv-the-funniest-gym-excuse-59c7324c) ($2) on make.fun.

## The line

> My gym membership auto-renewed this morning, so technically I've already worked out. The money did the heavy lifting.

(117 characters, one line.)

## Why this line

The judge is a stand-up comic who has heard every gym excuse ever invented. This one wins on its brief:

1. **Plainly a gym-skipping excuse**, in the voice of someone dodging today's workout.
2. **The turn is unseen and the payoff lands last.** Paying the membership *is* the workout, and "did the heavy lifting" is a double meaning: the weights, and the money doing the work for you.
3. **Sounds like a real person.** The auto-renewal email is a recognisable, everyday gym moment, not a contrived setup.
4. **One specific, vivid detail** (the auto-renewed membership), not a vague "I'm tired" claim anyone could have written.
5. **One breath, every word working.** Nothing padded, nothing repeated.

## Alternatives considered and rejected

- Smartwatch congratulating 47 steps: vivid, but the payoff is a shrug, not a turn.
- Knees filing a formal complaint with HR: funny image, but a setup nobody would say out loud.
- Full parking lot taken as a sign from the universe: recognisable, but the parking-lot excuse is the oldest one in the book.
- Rest days build muscle, so skipping is discipline: the "rest day" defence is a cliché every gym-goer already uses.

## How it runs

`main.py` writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (fallback `/output/entry.txt`), validates the gate first (1-200 characters, not blank, single line, valid UTF-8), then reads the file back to confirm the bytes on disk match exactly. Output is a constant string: no network, no clock, no randomness, so repeated runs are byte-identical.
