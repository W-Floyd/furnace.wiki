### Welcome to the furnace wiki!

Just some things I've found out from making this tool that may benefit others.

#### Colour types

Minecraft seems to have... issues. Long story short, I've found that PNG color_type 0 and 4 are buggy in Minecraft (that is, greyscale images).  
See [this page](https://www.w3.org/TR/PNG-Chunks.html) for more, but the short of it is this:

| Color Type | Allowed Bit Depths | Interpretation                                                 |
|------------|--------------------|----------------------------------------------------------------|
| 0          | 1, 2, 4, 8, 16     | Each pixel is a grayscale sample.                              |
| 2          | 8, 16              | Each pixel is an R,G,B triple.                                 |
| 3          | 1, 2, 4, 8         | Each pixel is a palette index; a PLTE chunk must appear.       |
| 4          | 8, 16              | Each pixel is a grayscale sample, followed by an alpha sample. |
| 6          | 8, 16              | Each pixel is an R,G,B triple, followed by an alpha sample.    |

As such, all images are checked for compatibility (with [these functions](https://github.com/W-Floyd/furnace/blob/e3a43b10847dd5a89777978b2fae34dbf332c9c8/furnace_image_functions.sh#L5-L36))

#### Similar Tools
Note that I only started poking around recently:  
* [Texturizer – A Minecraft Texture Pack Builder](https://github.com/ChiperSoft/minecraft-texturizer)  
* [Brp – A build system for Minecraft resource packs](https://github.com/btk5h/brp) - made me think of allowing a pack destination directory.  
* [rpBuild – Build system for Minecraft resource packs.](https://github.com/dobrakmato/rpbuild)  
* [mctat – A tool for Minecraft resource artists](https://github.com/der-scheme/mctat)  