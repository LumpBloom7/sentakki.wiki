# Notes
## TAPs

[[images/Notes/tap.png]]

These notes will appear from the centre and move outwards. Tap them as they intersect the ring to maximize score.

Appears yellow when another note shares the same StartTime.

| Judgement | Score Value | Accuracy |
| --------- | ----------- | -------- |
| Miss      | 0           | 0%       |
| Good      | 100         | 32.78%   |
| Great     | 200         | 65.57%   |
| Perfect   | 300         | 98.36%   |
| Critical  | 305         | 100%     |

## HOLDs

[[images/Notes/hold.png]]

HOLDs are composed of two timed judgements. The tap and the release are independently judged.

HOLDs require players to hold the notes for the entire duration of the note. If the player releases it prematurely, they may "re-catch" the note without penalty if done within a short timespan, after which the judgement slowly goes down, capping at a "Good" judgement if the player does eventually re-catch the note.

| Judgement | Score Value | Accuracy |
| --------- | ----------- | -------- |
| Miss      | 0           | 0%       |
| Good      | 100         | 32.78%   |
| Great     | 200         | 65.57%   |
| Perfect   | 300         | 98.36%   |
| Critical  | 305         | 100%     |

<sub> Th

## TOUCH HOLDs

[[images/Notes/TOUCHHOLD.png]]

These notes will always appear at the center of the playfield. They do not have a strict timing window. The judgement is determined based on how long the player held it down.

| Judgement | Score Value | Accuracy |
| --------- | ----------- | -------- |
| Miss      | 0           | 0%       |
| Good      | 100         | 32.78%   |
| Great     | 200         | 65.57%   |
| Perfect   | 300         | 98.36%   |
| Critical  | 305         | 100%     |

## SLIDEs

[[images/Notes/slide.png]]

SLIDEs are composed of two separate hit objects. A TAP reskinned to use a star, and a slide body, composed of numerous chevrons.

The TAP behaves exactly like the regular counterpart, even having the ability to possess the BREAK modifier.

The SLIDE part is a hit object that varies in distance and shape. Players must roughly trace through the entire path to complete it. Another star will follow the path to indicate the duration of the slide after a short delay. A player must roughly trace through the entire body before they can finish the slide, which has a hitwindow. There is no early miss window for the slide body.  Tracing can be done as early as after the TAP note, and does not need to be in sync with the animation.

SLIDEs bodies are worth 3 times the value of a TAP, and can also have the BREAK modifier with changes it to be worth 5 times the value of a TAP.

| Judgement | Score Value | Accuracy |
| --------- | ----------- | -------- |
| Miss      | 0           | 0%       |
| Good      | 100 * 3     | 32.78%   |
| Great     | 200 * 3     | 65.57%   |
| Perfect   | 300 * 3     | 98.36%   |
| Critical  | 305 * 3     | 100%     |

Slide notes also plays a `Slide` sample when beginning the slide, and is skinnable by adding a `slide.(wav/mp3/ogg)` sound file in your skin. The sample can be toggled in the settings menu.

```none
Protip: A player can finish most of the body ahead of time, and attend to other notes before returning to finish the last bit of the slide.
```

## TOUCH

[[images/Notes/touch.png]]

These are similar to TAP notes, except they can appear anywhere on the playfield. They are pretty easy to hit, as early hits are still considered perfect.

These notes also do not block input, so they can be hit with other notes at the same time.


| Judgement | Score Value | Accuracy |
| --------- | ----------- | -------- |
| Miss      | 0           | 0%       |
| Good      | 100 * 3     | 32.78%   |
| Great     | 200 * 3     | 65.57%   |
| Perfect   | 300 * 3     | 98.36%   |
| Critical  | 305 * 3     | 100%     |


# Modifiers


## BREAK modifier

[[images/Notes/break.png]]

This modifier enhances the scoring of existing notes by multiplying their weighting by 5.

Notes with the BREAK modifier will appear OrangeRed. And takes priority over other potential colours (twin colour or original colour)

TLDR: BREAK notes are worth a lot, and that it is essential to get a perfect on these notes.

| Judgement | Score Value | Accuracy |
| --------- | ----------- | -------- |
| Miss      | 0           | 0%       |
| Good      | 100 * 5     | 32.78%   |
| Great     | 200 * 5     | 65.57%   |
| Perfect   | 300 * 5     | 98.36%   |
| Critical  | 305 * 5     | 100%     |

## BREAK modifier

[[images/Notes/ex.png]]

This modifier simplifies the judgement of a note to be "Hit or Miss". In other words, any hit within the hittable range is a Perfect, regardless of timing.

This modifier can be combined with the BREAK modifier as well.

Note: There is still a distinction between Critical and Perfect, in order to encourage that players still hit them as best as possible.

| Judgement | Score Value | Accuracy |
| --------- | ----------- | -------- |
| Miss      | 0           | 0%       |
| Perfect   | 300         | 98.36%   |
| Critical  | 305         | 100%     |

<!-- test comment -->