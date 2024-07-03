# Bitmaps and Screens
## Creating Off-Screen Bitmaps
:grey_question: I want to create off-screen bitmaps and render cels into them using [DrawCels()](DrawCels). I want bitmaps ranging in size from a few pixels to about 200 x 100 pixels.

:grey_exclamation: Use [CreateBitMap()](CreateBitMap) and specify the TagArg elements that deal with bitmap height and width.

***

## Using Multiple Screens
:grey_question: I am trying to create a screen with four bitmaps using [CreateScreenGroup()](CreateScreenGroup). I set the `CSG_TAG_BITMAPCOUNT` to 4 but I always get an error on the [CreateScreenGroup()](CreateScreenGroup) call.

:grey_exclamation: You probably want multiple screens. A screen is a logical unit that fills the display. A screen is either active or not, and you can only display one screen on the TV at a time.

A bitmap is a block of VRAM that is part of a screen. A screen can have multiple bitmaps, but usually has just one 320-x-240 bitmap. Each bitmap can have its own width and height. You don't need to specify width (it defaults to the width of the display, 320), but if you ask for a screen with more than one bitmap, you must specify the height of each one. It does not just default to `DisplayHeight`/`NumBitmaps`.

When you use a `CSG_TAG_BITMAPCOUNT` for anything other than 1, you must also supply a `CSG_TAG_BITMAPHEIGHT_ARRAY` value, which is a pointer to an array of int32 numbers, each one the height of one of the bitmaps.

When you use double buffering, you have two screens of one bitmap each. It sounds as if that's basically what you're doing, so set `CSG_TAG_SCREENCOUNT` to 4 to get four buffers.

***

## Bitmap Item Value
:grey_question: How can I get the value of a bitmap item?

:grey_exclamation: To get the value of a bitmap item, use:
```c
screen = (Screen*)LookupItem(ScreenItem);
BitmapItem = screen->scr_TempBitmap->bm.n_Item;
```
Note that ScreenItem is returned by [CreateScreenGroup()](CreateScreenGroup).

***

## Color Cycling
:grey_question: Can I use color cycling in 256-color, 8-bit mode on an entire background image of 320-x-240 pixels? I need to cycle at 60 Hz for my special effects to work best. I also don't want to draw the background over and over.

:grey_exclamation: It has never been possible to do color cycling in 8-bit, 256-colors with our hardware the way other systems do it. It is possible to achieve color cycling effects with [SubmitVDL()](SubmitVDL) and [DisplayScreen()](DisplayScreen) calls. However, the 3DO hardware color tables are unusual: there are three separate color tables (CLUTs), one for each gun, not just one color table, as you find when working with computer displays.

It is possible to achieve effects similar to other systems palette effects by rerendering graphics on the screen and modifying the PLUTs (pixel lookup tables) associated with them.

As long as the cel is no bigger than 320 x 240, is drawn at 1:1, and is opaque-no translucency and no holes-redrawing the background works well. It will draw fast: 60Hz or better.

***

# Cels
## Cel Rendering Speed
:grey_question: What affects cel rendering speed?

:grey_exclamation: Several factors influence rendering speed:
* If the image is scaled 1:1 and not rotated, rendering time should be a function of the size of the image source data and on the amount of screen area the image covers.
* If the image is scaled down, rendering time can speed up a little, but not significantly.
* If the image is scaled up, rendering slows down.
* If the image is rotated, rendering slows down.
* If only one of the two corner engines is enabled, rendering slows down.
* If the image uses frame buffer data in its pixel processing calculations, rendering time almost doubles.
* If areas of the image extend over the edges of the screen, the cel engine still processes those areas, but does not take the same amount of time processing them as it would rendering them to the screen.

Almost all of these factors relate directly to bus bandwidth. How much data is traveling across the bus (at 50 MB/s) is by far the most critical factor affecting cel rendering speed.

A new feature called super clipping helps speed things up when portions of a cel extend beyond the boundaries of the screen.

:grey_question: I am drawing a cel in a variety of shapes and sizes. Are there any guidelines to determine the optimum size (number of pixels) for the original image?

:grey_exclamation: Here are two hints for drawing cels quickly:
* Packed cels with transparency render faster than unpacked cels.
* Small cels render faster than big ones, even when scaled.

See also: [Huge Cels Draw Slowly](#Huge-Cels-Draw-Slowly).

***

## CPU and DMA
:grey_question: The 3DO system uses the DMA when displaying cels. Can the CPU do other work during that time?

:grey_exclamation: When the cel engine is running, the CPU can't operate. When the cel engine finishes, the CPU can operate again.

Remember, however, that the cel engine renders graphics much faster than the CPU.

The cel engine pauses for CPU interrupts so that time critical events to maintain the system still function.

***

## When Cel-Display Calls Return
:grey_question: I need to determine when a display process starts and be notified when it's finished.

:grey_exclamation: A [DisplayScreen()](DisplayScreen) call returns immediately. The specified screen is displayed after the next vertical blank.

A [DrawCels()](DrawCels) call does not return until the cels have been rendered.

***

## Displaying Text as a Cel
:grey_question: How do I render text into a cel so that I can take advantage of the cel engine's features. None of the text calls takes or returns a CCB.

:grey_exclamation: Currently text routines can only render into a bitmap, so you need to have the cel engine extract the text from an off-screen bitmap.

Make sure the CCB for the extracting cel correctly represents the data in the off-screen bitmap. Pay special attention to the CCB preamble words.

***

## Using Relative Addressing with Cels
Below is a code snippet. The trick is to use the call MakeCCBRelative.
```c
CCB *testCelP;
CCB *nextCelP;
// assign the relative offset to the next cel
testCelP->ccb_NextPtr = (CCB*)MakeCCBRelative(&testCelP->ccb_NextPtr, nextCelP);
// be sure to clear this bit!
ClearFlag(testCelP->ccb_Flags, CCB_NPABS);
```
The macros MakeCCBRelative and ClearFlag are defined in graphics.h.

***

# Images
## Partial Images
:grey_question: How can I save partial images? For example, I want to use SPORT to put a horizontal band of art on the screen that doesn't necessarily start at the top.

:grey_exclamation: Use [GetPixelAddress()](GetPixelAddress) to get the address of bitmap data in any position on the screen. Vertically adjacent pairs of lines on the screen are shared in the same memory locations. [GetPixelAddress()](GetPixelAddress) returns a non-word-aligned value for pixels on odd-numbered lines in a bitmap. Bitmap memory is directly accessible to the application program. Once you have the addresses for sections of the screen, you can use any ordinary mechanism (such as [memcpy()](memcpy) or [CopyVRAMPages()](CopyVRAMPages)) to save and restore the memory.

***

## Image Compression Format
:grey_question: I'm working on an application that uses many still pictures. Will 3DO offer any still picture compression subroutine?

:grey_exclamation: The 3DO image tools support the compression that is implicit in any use of 3DO cel imagery. In addition, 3DO has licensed the Cinepak (TM) compression technology. Cinepak is a lossy compression that is typically used for moving images. It can also be used on static images, but requires compressing more than one image at a time.

***

# Troubleshooting
## Problem with Gaps Between Cels
:grey_question: When I display two cels at a slant (two corners join at one point), there are some gaps between the cels through which the background is visible.

:grey_exclamation: When rendering two adjacent cels that theoretically share a common border, developers have noticed "stitching" effects-gaps and overlaps between the cels. The way that cel images are mapped to display memory causes this problem.

The region fill algorithm that maps single pixels from cel source imagery to regions of pixels in the display buffer never leaves uncovered pixels between adjacent regions. The problem between adjacent cels only arises when at least one of the following is true:
* The common border between the cels is covered by a different number of regions from the two cels; or
* The shared corner points of regions that are supposed to be adjacent do not have identical positions-which is really what is implied by cels having a different number of pixels on their shared border

To guarantee that the edges between two cels close, make sure that both cels have the same number of pixels along their common border, and that the common corners have identical positions-a 1/65536-pixel difference in the fractional part of the position of a corner that is supposed to be common can cause undesired gaps or overlaps.

Because of the way fractional values accumulate during the rendering process, not all combinations of corner positions and cel widths and heights are possible. If a cel has width w, height h, and origin (o_x, o_y), then its corners (counting clockwise around the source) must be constrained in the following way:
* The differences between the x and y positions of the first destination corner and the origin point must be equal to 0 mod w (in units of 1/65536 pixel position).
* The differences between the x and y positions of the second destination corner and the origin point must be equal to 0 mod (w*h) (in units of 1/65536-pixel position).
* The differences between the x and y positions of the second destination corner and the origin point must be equal to 0 mod h (in units of 1/65536-pixel position).

If the width and height of a cel are both a power of 2 and their product does not exceed 65536, then any arrangement of the four corners where the fractional portions of the x positions and the fractional portions of the y positions are all equal is achievable. This is probably the easiest rule to follow, because it's easy to divide by powers of 2 when creating the deltas for the cel control blocks.

The numbers don't necessarily have to be a power of 2, and the cels can have different heights and widths as long as cels are arranged so that common borders share the same number of pixels. For example, if all the cels a program uses are 37 x 53, any arrangement of the four corners where the positions are equal to each other mod 1961 (in units of 1/65536 pixel) is achievable.

Unfortunately, the current [MapCel()](MapCel) function takes a structure as input that describes the destination corners in units of whole pixels. [MapCel()](MapCel) also performs explicit divisions in its calculations and does not take advantage of the performance improvements afforded by cel dimensions that are powers of 2. You can use the [MapP2Cel()](MapP2Cel) function in Lib3DO to quickly render cels whose width and height are integral powers of 2, or write your own function.

***

## Huge Cels Draw Slowly
:grey_question: I have a 16-bit, 320-x-440 cel. I'd like to spin it, zoom it, and scroll it over the screen, but when I use [DrawCel()](DrawCel) to display it, the screen update rate seems to be only 5 to 10 frames per second. If a cel is less than one third the size of the screen, updates seem to occur at 30 frames a second. Do you think I'm doing something wrong?

:grey_exclamation: Nothing's really wrong; you're just trying to render a boatload of data. 320 * 400 * 16 bits/pixel == 256000 bytes that the cel engine must crunch through.

You're writing to the whole screen (153 KB) and reading the whole cel (~256 KB). This takes many bus cycles.

Here are some tips for improving rendering speed:
* Always save your cels as packed. In some cases, this results in larger cels-make sure it doesn't. Cels with long horizontal runs of identical pixels pack well. You get the added benefit of declared transparency.
* Consider a lower bit depth for cels. 16-bit uncoded cels are very wasteful and should only be used when all other options are unacceptable. 8-bit coded cels and 6-bit coded cels can yield striking results with a little care.
* Use both corner engines. To enable the second corner engine, turn on the `CCB_ACE` bit in the `FLAGS` field.

The idea is to reduce the number of memory fetches the system must do to render the cel. The fewer fetches, the more bus cycles saved for write cycles. The cel engine is pretty clever about using as many cycles as it can.

See also: [Cel Rendering Speed](#Cel-Rendering-Speed).