# How to help me animate moves.

## Preamble:
Pokecube has a system for adding preset move animations to each move, by default, most moves have no animation at all.  If animations are not hardcoded for moves, they can be added by the moves.json used to load in the moves themselves.  The new move animation system allows assigining multiple presets to the same move, and have them run in a specified order, for specified lengths of time.  These animations can be definined in a seperate animations.json, which can then be merged into the moves.json, and updated in game via a command.  This allows users to help with the animation process, by making this animations.json, and then sending it in for addition to the default moves.json.

## Basic Setup:
* Place animations.json ([found here](https://gist.github.com/Thutmose/c576ae63dc904d400959807b81d4bdaa)) in config/pokecube/database.
* Run Minecraft.
* Once in world, you can edit the animations in animations.json (instructions below) and then run the command: **"/pokecube reloadAnimations moves animations"** and it will reload them.
* Tell a pokemob to use the move you edited, and see if the animation is what you want.
* Repeat for as many moves as you want to animate.

## Animation Presets and Formatting.

### Basic formatting
Here is a sample animation, it is for absorb, and it makes some particles appear on the target (about 5 of them)
```JSON
    {
      "name": "chargebeam",
      "animations": [
        {
          "preset": "beam",
          "duration": "5",
          "starttick": "0"
        }
      ]
    }
```

"name" is the same name which occurs in the moves.json, it is the move name, lowercased with all special characters and spaces removed.
"animations" is a list of animations to run for this move.

The animation consists of 3 parts, a "preset", a "duration" and a "starttick".  The "duration" is how many ticks the animation will run for, and "starttick" is how many ticks after the move is used, that the animation will start running.

"preset" is what defines what the animation will actually do.  The following are valid options:

* pont - a few particles spawn around the target.
* pons - a few particles spawn around the user.
* flow - particles randomly dispersed fly towards the target
* beam - beam of particles sent towards the target.
* powder - wider spread of more particles around the target.
* throw - a large particle is thrown at the target.
* thunder - lightning effect hits the target.

These then have sub options available to change their properties.  Here is an example:
```Json
    {
      "name": "bubblebeam",
      "animations": [
        {
          "preset": "beam:pbubble:d0.5",
          "duration": "5",
          "starttick": "0"
        }
      ]
    }
```

after the initial particle type, extra options are seperated by ':' and start with a specific character based on what they are for.  The following are the standard characters used, note that not all animations will use them all:

* p - particle type, value options are any vanilla particle name, "misc", "aurora", "powder", "leaf".
* d - determines the number of particles made, functionality differs for the presets.
* w - determines the general spread or size of the particles, functionality differs for the presets.
* f - determines if the particle spread is 2d or not, currently only supported for "flow".
* r - determines direction particles go, currently not implemented.
* c - the colour of the particles, use the number corresponding to a damage value of dye for this.

### Having multiple animations for a move:

Here is an example of a move with multiple animations assigned to it:
```Json
    {
      "name": "icebeam",
      "animations": [
        {
          "preset": "beam",
          "duration": "5",
          "starttick": "0"
        },
        {
          "preset": "thunder",
          "duration": "0",
          "starttick": "5"
        }
      ]
    }
```

This results in the following:
![icebeam thunderbold](https://cdn.discordapp.com/attachments/189945022425071616/249353260622807040/multianimations.gif)

The first preset is "beam", and it is set for duration of 5, and start of 0.  This means it runs for about 0.25 seconds as a beam, the fact that no colour is assigned makes it use the colour appropriate to the type of the move (ice type in this case)

The second preset is "thunder", it is set for duration of 0 (only makes 1 thunderbolt) and start of 5.  the start of 5 makes it run right as the beam is finishing.  Note that the move effect is applied at the end of the animation, so if you make the animations too long, targets might be able to get out of the way before they are affected.

Here is an example of changing to a different particle for the beam:
```Json
    {
      "name": "icebeam",
      "animations": [
        {
          "preset": "beam:psweepAttack",
          "duration": "5",
          "starttick": "0"
        },
        {
          "preset": "thunder",
          "duration": "0",
          "starttick": "5"
        }
      ]
    }
```
It results in this:
![sweep beam](https://cdn.discordapp.com/attachments/189945022425071616/249354076008087563/multianimations.gif)