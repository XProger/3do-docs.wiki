* [AddScreenGroup](AddScreenGroup) Adds a screen group to the display.
* [CloneVRAMPages](CloneVRAMPages) Copies one page of VRAM to other contiguous pages of VRAM.
* [CloneVRAMPagesDefer](CloneVRAMPagesDefer) Copies one page of VRAM to a contiguous range of VRAM pages asynchronously.
* [CloseGraphicsFolio](CloseGraphicsFolio) Closes the Graphics folio.
* [CopyVRAMPages](CopyVRAMPages) Copies a contiguous number of VRAM pages to a VRAM destination.
* [CopyVRAMPagesDefer](CopyVRAMPagesDefer) Copies a contiguous number of VRAM pages to a VRAM destination asynchronously.
* [CreateBitmap](CreateBitmap) Creates a bitmap.
* [CreateScreenGroup](CreateScreenGroup) Creates a screen group and all its screens, bitmaps, buffers, and VDLs.
* [CreateVBLIOReq](CreateVBLIOReq) Returns an I/O request for use with [WaitVBL()](WaitVBL) and [WaitVBLDefer()](WaitVBLDefer).
* [CreateVRAMIOReq](CreateVRAMIOReq) Returns an I/O request for use with SPORT transfer calls.
* [DeleteBitmap](DeleteBitmap) Deletes a bitmap item.
* [DeleteScreenGroup](DeleteScreenGroup) Deletes a screen group and its associated data structures.
* [DeleteVBLIOReq](DeleteVBLIOReq) Delete an I/O request created by [CreateVBLIOReq()](CreateVBLIOReq).
* [DeleteVDL](DeleteVDL) Deletes a VDL and all its associated data structures.
* [DeleteVRAMIOReq](DeleteVRAMIOReq) Delete an I/O request created by [CreateVRAMIOReq()](CreateVRAMIOReq).
* [DisableHAVG](DisableHAVG) Disables horizontal averaging.
* [DisplayOverlay](DisplayOverlay) Displays a bitmap overlaying all screens.
* [DisplayScreen](DisplayScreen) Displays the bitmap(s) of the specified screen (or screens).
* [DisableVAVG](DisableVAVG) Disables vertical averaging.
* [DrawCels](DrawCels) Draws a list of cels (one or more) to the buffer of a bitmap.
* [DrawChar](DrawChar) Draws a text character to the display window.
* [DrawScreenCels](DrawScreenCels) Draws a list of cels (one or more) to the bitmaps of a screen.
* [DrawText16](DrawText16) Draws a text character to the display window.
* [DrawText8](DrawText8) Draws a text character to the display window.
* [DrawTo](DrawTo) Draws a line from the GrafCon current position to a specified position.
* [EnableHAVG](EnableHAVG) Enables horizontal averaging.
* [EnableVAVG](EnableVAVG) Enables vertical averaging.
* [FastMapCel](FastMapCel) Maps this cel onto any four corners.
* [FastMapCelf16](FastMapCelf16) Maps this cel onto any four corners.
* [FastMapCelInit](FastMapCelInit) Initializes a CCB for FastMapCel use.
* [FillRect](FillRect) Draws a filled rectangle.
* [GetCurrentFont](GetCurrentFont) Returns the pointer to the 3DO system default font.
* [GetFirstDisplayInfo](GetFirstDisplayInfo) Retrieves information about display modes supported by the system.
* [GetPixelAddress](GetPixelAddress) Returns a pointer to the pixel at the specified coordinates.
* [GetVBLIOReq](GetVBLIOReq) Returns an I/O request for use with timer calls.
* [GetVRAMIOReq](GetVRAMIOReq) Returns an I/O request for use with SPORT transfer calls.
* [MakeCCBRelative](MakeCCBRelative) Creates a CCB relative address.
* [MakeCLUTBackgroundEntry](MakeCLUTBackgroundEntry) Constructs a color entry to set the background color of the display.
* [MakeCLUTBlueEntry](MakeCLUTBlueEntry1) Packs a color index and blue values into a single word.
* [MakeCLUTColorEntry](MakeCLUTColorEntry) Packs a color index and red, green, and blue values into a single word.
* [MakeCLUTGreenEntry](MakeCLUTGreenEntry) Packs a color index and green values into a single word.
* [MakeCLUTRedEntry](MakeCLUTRedEntry) Packs a color index and red values into a single word.
* [MakeRGB15](MakeRGB15) Creates a 3DO RGB value out of separate red, green, and blue values.
* [MakeRGB15Pair](MakeRGB15Pair) Creates a double 3DO RGB value out of separate red, green, and blue values.
* [MapCel](MapCel) Maps this cel onto any four corners.
* [ModifyVDL](ModifyVDL) Changes one or more attributes of a VDL.
* [MoveTo](MoveTo) Moves the pen position of a GrafCon to a new location.
* [OpenGraphicsFolio](OpenGraphicsFolio) Opens the Graphics folio for use by the calling task.
* [QueryGraphics](QueryGraphics) Gets graphics environment information.
* [QueryGraphicsList](QueryGraphicsList) Returns graphics environment information.
* [ReadPixel](ReadPixel) Reads a pixel from the display currently associated with a GrafCon.
* [RemoveScreenGroup](RemoveScreenGroup) Removes a screen group from the display.
* [ResetCurrentFont](ResetCurrentFont) Resets the system's default font.
* [ResetReadAddress](ResetReadAddress) Resets a bitmap's read address.
* [ResetScreenColors](ResetScreenColors) Resets the colors of a screen to a linear palette.
* [SetBGPen](SetBGPen) Sets the background pen of a GrafCon.
* [SetCEControl](SetCEControl) Sets the cel engine control word.
* [SetCEWatchDog](SetCEWatchDog) Sets the length of time in which the cel engine can do one draw.
* [SetClipHeight](SetClipHeight) Sets the clip height of a bitmap.
* [SetClipOrigin](SetClipOrigin) Sets the clip origin of a bitmap.
* [SetClipWidth](SetClipWidth) Sets the clip width of a bitmap.
* [SetCurrentFontCCB](SetCurrentFontCCB) Sets the font's CCB.
* [SetFGPen](SetFGPen) Sets the foreground pen of a GrafCon.
* [SetReadAddress](SetReadAddress) Sets a bitmap's read address.
* [SetScreenColor](SetScreenColor) Sets a color in the 3DO system's palette.
* [SetScreenColors](SetScreenColors) Sets a number of colors in the 3DO system's palette.
* [SetVDL](SetVDL) Sets a screen to display a specific VDL.
* [SetVRAMPages](SetVRAMPages) Sets contiguous pages of VRAM to a specified value.
* [SetVRAMPagesDefer](SetVRAMPagesDefer) Sets contiguous pages of VRAM to a specified value.
* [SubmitVDL](SubmitVDL) Submits a VDL for approval by the system.
* [WaitVBL](WaitVBL) Waits the specified number of VBLs.
* [WaitVBLDefer](WaitVBLDefer) Waits the specified number of VBLs.
* [WritePixel](WritePixel) Writes a pixel to a bitmap in a GrafCon's foreground color.