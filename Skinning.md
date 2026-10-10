> [!WARNING]
Sentakki skinning is currently **under heavy development**. Not everything is currently skinnable.

> [!NOTE]
> - {/n} refers to animations. If you do not intend to animate, you can safely ignore this. 
> - {@2x} refers to the HD version of the note. Please read the [osu! wiki](https://osu.ppy.sh/wiki/en/Skinning/FAQ#hd-images) for more information

> [!IMPORTANT]
> - All notes (besides the TouchHold) **require to be transparent** in order to function properly. You can use [PineTools](https://pinetools.com/change-image-saturation) to change the saturation of your notes (drag the saturation slider all the way down to `-100`)

## Ring
 - For a 600x600 ring, notes will intersect the ring at a radius of 293
 - Located at `sentakki/playfield-ring{/n}`

## Judgements
 - Critical: `sentakki/judgements/Critical{/n}{@2x}`
 - Perfect: `sentakki/judgements/Perfect{/n}{@2x}`
 - Great: `sentakki/judgements/Great{/n}{@2x}`
 - Good: `sentakki/judgements/Good{/n}{@2x}`
 - Miss: `sentakki/judgements/Miss{/n}{@2x}`

Additionally, sentakki features skinnable early and late indicators:
 - Early: `sentakki/judgements/early{/n}{@2x}`
 - Late: `sentakki/judgements/late{/n}{@2x}`

## Laned notes

### Tap
 - Base
   - The mandatory base layer to the object.
   - Will be coloured based on the standard colouring rules of hitobjects.
   - Blendmode: Multiply
   - Located at `sentakki/tap/base`

 - Glow
   - Will be coloured black if the hitobject is not EX, and inherits the note colour if it is EX.
   - This component is 1.5x the size of the base layer, and is placed under the base layer
   - Blendmode: Mixture
   - Located at `sentakki/tap/glow`

 - Overlay
   - An additional decoration layer that isn't affected by note colours
   - This component is exactly the same size as the base, and is applied on top of it
   - Blendmode: Normal
   - Located at `sentakki/tap/overlay`

### Hold
> [!WARNING]
Hold skinning is not currently merged. [#910](https://github.com/LumpBloom7/sentakki/pull/910)

 - Body

   - Used to fill in the middle part of the hold note, when extended or non-zero duration.
   - The width is identical to a tap note, being 75 units.
   - The height doesn't matter, what is in the texture will stretch to fill the entire height.

 - Head / Tail

   - Used to construct the head and tail of the hold.
   - It is always visible.
   - The texture follows the same metric as a tap note, and is centered where the dot usually appears.
   - Half of the texture overlaps the middle part, and can be used to include details at the end beyond the direct head/tail area, such as the hold dot.

Just like the tap, the hold supports the glow and overlay layers.

### Slide star
WIP

## Sensor notes

### Touch
WIP

### Touchhold
WIP

## Hitsounds
 - [Slide](https://github.com/LumpBloom7/sentakki/wiki/Hit-Objects#slides): `slide.wav`
 - [Break](https://github.com/LumpBloom7/sentakki/wiki/Hit-Objects#break-modifier): `spinnerbonus.wav`