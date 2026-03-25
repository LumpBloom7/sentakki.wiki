

As of release build 2026.305.2, sentakki using some of the hitsound from the skin to assign to note type

| Note type                    | Assigned Sound | Notes |
|:------------------------------:|:----------------:|:--------------:|
| [Taps](https://github.com/LumpBloom7/sentakki/wiki/Hit-Objects#taps), [SlideStar](https://github.com/LumpBloom7/sentakki/wiki/Hit-Objects#slides), [Hold](https://github.com/LumpBloom7/sentakki/wiki/Hit-Objects#holds), [Touch](https://github.com/LumpBloom7/sentakki/wiki/Hit-Objects#touch) | soft-hitnormal |
| [EX modifier](https://github.com/LumpBloom7/sentakki/wiki/Hit-Objects#ex-modifier) | soft-hitwhistle |
| [Break modifier](https://github.com/LumpBloom7/sentakki/wiki/Hit-Objects#break-modifier) | spinnerbonus |
| [TouchHolds](https://github.com/LumpBloom7/sentakki/wiki/Hit-Objects#ex-modifier) | spinnerspin | The start and end of the touch hold still using the taps sound |

Note: If an object is modified, it will play the sound on top of each other. For example, a break tap will play both the `soft-hitnormal` and `spinnerbonus` sound at the same time

### ⚠️This hitsound system mentioned here are not locked in and prone to changes in the future. If you want to modify, please check here upon for any changes that might occur.⚠️