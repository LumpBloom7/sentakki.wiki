Sentakki has a few options to customize your experience while playing this gamemode, you may have even stumbled upon this section within the option menus

[[images/Options.png]]

This page will serve as a kind of reference to what each customization option does, and to allow you to find the perfect setup.

## Use maimai style judgement text (In-game only)

This option will replace the lazer judgement texts to something more familiar to Maimai players. The changes are shown below.

|  Lazer  | MaimaiDX |
| :-----: | :------: |
| Perfect | Critical |
|  Great  | Perfect  |
|  Good   |  Great   |
|   Meh   |   Good   |

The changes only affect the judgement text shown during gameplay, and not in score cards or leaderboards.

## Show Kiai Effects

This option allows users to disable some of the effects that appears during kiai time. This includes the visualizer which will be active throughout kiai time, and the ring beat animation which happens everytime a note is hit during kiai time.

## Play Break sample when hitting BREAKs perfectly

[BREAK notes](https://github.com/LumpBloom7/sentakki/wiki/Note-types#breaks) are slightly different in that they have a different (and stricter) judgement scheme from the typical TAP notes. They also play a special sample when hit perfectly, to kinda make it more impactful.

This setting toggles that functionality.

**Note: The break sample can also be changed to a sample of your choosing by including a `Break.***` file within your active skin.**

## Show note start indicators

This option exists for those who want to make the playfield a little bit more readable. This option toggles the appearance of note start indicators at the centre of the playfield.

[[images/NoteIndicators.png]]

The indicators are also affected by the ring color set by the user, and also slightly moves if `Show Kiai Effects` is also enabled.

## Ring color

This is the option that allows the highest degree of customization, because who doesn't like to use their favorite color wherever they can?

The colors will apply to the ring, visualizer and the note start indicators.

There are three options provided within the dropdown.

| Option                     | Description                                                                                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Default**                | The color will always be white                                                                                                                                |
| **Difficulty-based color** | The color will be chosen from a pre-determined pallete based on the difficulty rating of the selected beatmap. This is most similar to pre-DX maimai visuals. |
| **Skin**                   | The color will use the `[Colours] MenuGlow` configuration option within your active skin's `skin.ini`                                                         |

## Note entry speed

This adjusts the animation speed of [TAP notes](https://github.com/LumpBloom7/sentakki/wiki/Note-types#taps), [HOLD notes](https://github.com/LumpBloom7/sentakki/wiki/Note-types#holds) and [BREAK notes](https://github.com/LumpBloom7/sentakki/wiki/Note-types#breaks). The animation time is split between the initial fade-in/scale-in and the movement towards the ring.

The small number is meant to be a rough approximation to the speed values of maimai.

## Touch note entry speed

This adjusts the animation speed of [TOUCH notes](https://github.com/LumpBloom7/sentakki/wiki/Note-types#touch-experimental) and [TOUCH HOLD notes](https://github.com/LumpBloom7/sentakki/wiki/Note-types#touch-holds). The animation time only applies to the fade-in/scale-in of the notes, the rest of the animation is determined by other factors.

The small number is meant to be a rough approximation to the speed values of maimai.
