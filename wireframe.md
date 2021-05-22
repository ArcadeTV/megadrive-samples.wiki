![wireframe](https://github.com/ArcadeTV/megadrive-samples/blob/master/wireframe/IMAGES/screenshot.png?raw=true)

Simple wireframe background animation.

---

In this example I'll showcase the creation of a symmetric background that animates by changing the tilemap of plane B on vblank. To save memory only one quarter of the gfx are used as tiles in vram and then arranged and flipped in the tilemap:

![sourceGFX](https://github.com/ArcadeTV/megadrive-samples/blob/master/wireframe/IMAGES/tilemap.png?raw=true)

_To save even more space I could have devided the gfx into rectangles and diagonals and use either of them in plane A or B, but I wanted plane A to be free for other stuff, so the reslting tiledata has 785 tiles._

To create tiledata and a consistant palette across all 16 images I stitched them into one single source image before using ImaGenesis4000 to create optimized tiledata, a tilemap and a palette. See the source image [here](https://github.com/ArcadeTV/megadrive-samples/blob/master/wireframe/IMAGES/wireframe.png?raw=true). 

Since the source gfx are 20 tiles wide and 14 tiles high (half of a 320x244 px screen) I used a HexEditor (HxD) to save 16 chucks of 280 words (16 frames in the animation, 20x14 tiles equal 280) and added the remaining flipped entries by setting the corresponding bits in the values:

* horz.Flip: MapEntry OR 0x800
* vert.Flip: MapEntry OR 0x1000
* horz+vert.Flip: MapEntry OR 0x1800

The order of the remaining entries has to be reversed accordingly for symmetry.