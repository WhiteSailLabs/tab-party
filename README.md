# Tab Party · Free 16:9 webcam frame for OBS Studio

A transparent lime frame with a retro title bar **above** your camera picture. All 640 × 360 pixels stay visible.

**[Download the free ZIP](https://github.com/WhiteSailLabs/tab-party/releases/latest/download/Tab-Party-Free.zip)** · [Free Patreon mirror](https://www.patreon.com/WhiteSailLabs/posts/free-16-9-webcam-178519507)

![Preview of the free lime frame with a sample camera feed](Free-Preview.jpg)

## Set up in OBS Studio

1. Extract the ZIP. Add `16x9-Lime.png` as an Image source above your webcam.
2. For each source, open **Edit → Transform → Edit Transform** and set positional alignment to **Top Left**.
3. Try these settings on a 1920 × 1080 canvas.

| Source | X | Y | Width | Height |
| --- | ---: | ---: | ---: | ---: |
| Frame | 40 | 40 | 684 | 458 |
| 16:9 camera | 56 | 108 | 640 | 360 |

To keep a camera you already placed, subtract **16** from its X position and **68** from its Y position to find the frame’s top left at the original size. Group the two sources before moving or scaling them. If the camera uses a different aspect ratio, crop or letterbox it first.

## License and testing

The [single-creator license](LICENSE.txt) covers your own channels, including monetized and sponsored streams. Please link here when sharing. Redistribution of the files is prohibited.

WhiteSailLabs used AI-assisted code to draw the vector artwork and check the transparent opening pixel by pixel. Live use in OBS has not been tested. This is an independent project.

## Need a different shape?

[See the full Tab Party kit on Patreon](https://www.patreon.com/WhiteSailLabs/posts/tab-party-retro-178519302) · $9 once on the web. Includes 16:9, square and 4:3 frames in three colors, two layouts, three animated scenes with matching stills, and eight channel panels.
