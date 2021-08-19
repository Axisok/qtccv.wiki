THIS INFORMATION CAN AND WILL BE OUTDATED VERY QUICKLY AND AS SUCH, UPDATES CAN AND WILL BREAK COMPATIBILITY PERMANENTLY

# QuadTree Video (.qtv) file format
This file is written bit by bit, individually, reading anything on a hex editor will bring no results since everything is as small as possible.

## Video header
Before the actual video content begins, the file contains a header with three numbers:
 - Sleep tick (5 bits): The amount of ticks in between frames, framerate can be calculated by dividing 20 by this number (for example, 2 gives 10 fps).
 - Width (10 bits): The width of the video.
 - Height (9 bits): The height of the video.

I'm planning on changing the header in general to allow the program to detect different versions and stuff like that, also changing the way these numbers are stored since I believe it rubs some people the wrong way and a few extra bytes isn't really enough to make a difference.

## Frame header
Every frame has a header that describes a rectangle where the image changed from one frame to the other. As an example, if I have an 8x8 video but frame 3 only changes 2 pixels, both around the top right of the video, there's no reason to encode the whole frame. Of course in this example it would still cost less to encode the whole frame, but the bigger the file and the more concentrated the changes the better this is.

This rectangular area is described as 4 numbers:
 - x: The horizontal position of the top left corner of the rectangle.
 - y: The vertical position of the top left corner of the rectangle.
 - w: The width of the rectangle, or 0 if there's no rectangle.
 - h: The height of the rectangle, or ignored if the width is 0.

This is a bit complicated, but the amount of bits used by each of these numbers changes depending on some situations. x and y (position) are both using only enough bits to represent the full width of the video. As an example, if I have a 40x20 video, 40 (width) needs 6 bits to be written in binary, so we use that many bits for x, but 20 (height) only needs 5, so y uses that many.

w and h will use bits enough to describe not the full video size, but the video size - the position of the start of the rectangle. So if the rectangle is at x=30 and the video is 40x20, there's only 10 different sizes the rectangle can be, which means we only need 4 bits to represent it. Same goes for h.

If w is 0, h is ommited since we already know the size of the rectangle is zero (as it can be defined by w*h) and this information is redundant.

## Quadtree (image compression)
After all those headers, we finally get the raw data of a frame. They're all essentially just images, with their size and position on the frame as mentioned earlier. Those images don't fully describe the frame, though, context is required to make a frame. What this means is you can't decode a random frame in the middle without first decoding all frames that came before, since each frame is actually a mask of pixels that changed from one frame to another. For example, if the current frame is white on the right and black on the left and the next frame gives white on the bottom, on the bottom right it'll be black and on the bottom left it'll be white, without changing the top part.

With that in mind, let's see how to read the image itself:

 1. We start with the whole region described on the frame header.
 2. If the next bit is 0, all pixels on this region are the same color.
    - In this case, the next bit determines if this same color is black or white.
    - If the color is white, we take the coordinates of this region and invert the color of those pixels. Because of this a buffer for the previous frame is required.
 3. If this bit is 1 instead, we divide the region in 4 equal parts and go back to step 2 on each of those separately, going in reading order (left to right, then top to bottom).
    - If one of those 4 equal parts has 0 pixels, we ignore it since it would just say 00.

While it might sound complicated, implementation has less to do with the quadtree structure and more with the file avoiding redundancy as much as possible. A fully white image for example would simply encode to 01 (first bit means it doesn't split, second it's white) and a white top-right square in a 2x2 grid would be 100010000 (first bit means it splits, next two is the top-left, and it's black, next one is 01, so it's white, next 4 ones are the bottom and it's black).