## What remains the same?

* The core mechanics remain faithful or indistinguishable
* Hit windows are identical.
* Multitouch input mimics maimai touchscreen input, allowing spins and multilane hits using touchscreen like the original
* Buttons can be mapped to lane input as usual


## What is different?

* Critical Perfects are *always* worth more than regular Perfects, even without BREAK
  * A regular perfect is worth 98.3% acc
  * This is similar to DX scoring, where the criticals are considered separate from perfects
  * BREAK still gives a 5x weighting to judgements, and provide no added bonus acc
* Critical Perfects contribute to 1 million score / 100% acc
  * All perfects but no crits is approximately 98.3% acc
  * 100% in sentakki can be mapped to "Max DX Score"
  * 95% (S rank) in sentakki roughly maps to 97% S rank on maimaiDX
* EX BREAKs will give a minimum judgement of Perfect, rather than Critical Perfect
  * This is supposed to incentivise more skillful play, even on EX notes
* A sensor region can handle multiple touch points, so previous inputs will not block the next finger
  * Common problem this solves : When using touchscreen original hardware, jacks require the player to completely lift the first hand, before the second hand can be considered.

* Hold notes give 2 *separate* judgements, one for the head, one for the tail
  * In maimai, it would give a single judgement worth 2x the amount, averaged from the head and tail
* Hold notes are a hybrid between Finale and DX
  * Players must release the hold note on time to ensure critical perfect
  * Unlike Finale, overholding doesn't result in a Good, but will be capped to a non-critical Perfect
  * Unlike Finale, releasing the hold doesn't instantly miss the tail, the player can "re-catch" the hold note without penalty.
    * Every 200ms that passes without holding will drop the judgement by 1, capped at a minimum of GOOD.
* Slide notes segments will only consider input made *after* it is enabled
  * This is to make slides more accommodating for mobile devices.
  * E.g., Keeping your hand at the final segment, then sliding normally. Your existing hand shouldn't cause the last segment to disappear, because that input was not directed at it.
* Touch note cheesing has been toned down
  * Hitting half of all touch notes does not automatically hit the other half.
  * Just git gud bruv
> Note: Further details on Hit Objects can be found [[Here|Hit Objects]]