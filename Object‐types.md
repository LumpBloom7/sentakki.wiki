# Object types

Sentakki has 5 hit object types and 2 modifiers which require the user to act in a specific way, providing a unique gameplay experience.

## Note types

All of sentakki's note types work in a different way. They reward the user depending on timing and the object type itself.

As of now, sentakki has 5 note types:

- [TAPs](#taps)
- [HOLDs](#holds)
- [TOUCH HOLDs](#touch-holds)
- [SLIDEs](#slides)
- [TOUCH](#touch)

For more information about the scoring of each objects, see [scoring](#scoring)

### TAPs

![](img\tap.png "A visual representation of a TAP.")

These notes will appear from the centre and move outwards. Tap them as they intersect the ring to get as much score and accuracy as possible.

TAPs can appear yellow when a another note has the same `StartTime`.

### HOLDs

![](img\hold.png "A visual representation of a HOLD.")

HOLDs require the user to first tap on the note, and later hold it until its tail will reach the ring. Holds are composed of two timed judgments, meaning that the tap and the release are independently judged.

If the user releases a HOLD prematurely, they may "re-catch" the note without penalty if done within a short timespan, after which the judgement slowly goes down, capping at a "Good" judgement if the player does eventually re-catch the note.

### TOUCH HOLDs

![](img\touchhold.png "A visual representation of a TOUCH HOLD.")

TOUCH HOLDs always appear at the center of the playfield, and require the user to hold them as long as possible. They do not have a strict timing window, the judgement is determined based on how long the player held it down.

### SLIDEs

![](img\slide.png "A visual representation of a SLIDE.")

SLIDEs are composed of two separate hit objects. A TAP using a star, and a slide body which composed of numerous chevrons.

The TAP behaves exactly like the regular counterpart, also having the ability to possess the BREAK and EX [modifier](#modifiers).

The SLIDE part is a hit object that varies in distance and shape. The user must roughly trace the entire path to complete it, with its speed indicating the time to complete the SLIDEs duration. Tracing can be done as early as after the TAP note, and does not need to be in sync with the animation as SLIDEs only check if the path was traced in a specific time window.

SLIDEs bodies can also contain the BREAK and EX modifiers.

### TOUCH

![](img\touch.png "A visual representation of a TOUCH note.")

These are similar to TAP notes, except they can appear anywhere inside the ring. They can't appear on the ring itself, or near the ring. 
They are pretty easy to time correctly, as they have a more lenient time window than rest of the objects.

These notes also do not block input, so they can be hit with other notes at the same time.

## Modifiers

Most of sentakki's hit objects can sometimes have modifiers, which change how they work and reward players.
As of now, there are two modifiers:

- [BREAK](#break-modifier)
- [EX](#ex-modifier)

### BREAK modifier 

![](img\break.png "A visual representation of a TAP with a BREAK modifier.")

The BREAK modifier enhances the scoring of existing notes by multiplying their weighting by 5.

Notes with the BREAK modifier will have an deep orange color, which takes priority over other potential colors notes may have.
Since notes with a BREAK modifier reward the user with a bigger amount of score, its important to be as accurate with them as possible to achieve a higher score. 

### EX modifier

![](img\ex.png "A visual representation of a TAP with a EX modifier.")

This modifier simplifies the judgement of a note to always be at least a "Perfect" judgement even if without the modifier that wouldn't be the case. 
The EX modifier can be easily be distinguished thanks to its glow-like look. 
"Critical" judgments still can be achieved when a note has a EX modifier, so the user should try to still be accurate regardless of the modifier 

This modifier can be combined with the BREAK modifier as well.

## Scoring

Every object in sentakki rewards the user different scores and accuracy depending on timing and the object itself.

For a overview of the score and accuracy all objects reward the user with, see the following table:

| Judgement | TAPs, SLIDE(TAP), TOUCH objects | HOLDs | SLIDE (body) | all BREAK notes | Accuracy |
| :-------: | :---------: | :---------: | :---------: | :---------: | :------: |
| Miss      | 0           | 0           | 0           | 0           | 0%       |
| Good      | 100         | 100 * 2     | 100 * 3     | 100 * 5     | 32.78%   |
| Great     | 200         | 200 * 2     | 200 * 3     | 200 * 5     | 65.57%   |
| Perfect   | 300         | 300 * 2     | 300 * 3     | 300 * 5     | 98.36%   |
| Critical  | 305         | 305 * 2     | 305 * 3     | 305 * 5     | 100%     |