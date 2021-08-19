# Get a video playing
This is a relatively simple procedure, all you will need is a video file (monochrome is better as it doesn't lose a lot of fidelity) of an appropriate size. While you can technically make video files of up to 1024x512 in size, ComputerCraft is not capable of reproducing such files without multiple monitors and it would be very slow to both encode and decode.

## Preparing the video
Resize the video to a resolution that will fit a screen on ComputerCraft, the easiest way to calculate the exact number to go for is to execute `term.getSize()` to find out the character size of the terminal, monitors have a similar method with the same name. Multiply the width (first number) by 2 and the height by 3. If one or both of those numbers is odd, add one, most video file formats hate odd sizes.

As an example, if I used the `lua` command and executed `term.getSize()` it would give me two numbers: 51 and 19 (depends a lot though). I multiply the 51 by 2 to get 102 and the 19 by 3 to get 57, since 57 is odd I use 58 instead. So I need to resize it to 102x58 to fill this screen completely.

## Encoding
To encode a video, go in the encode folder, with the encoder file, and execute `encoder.py -c quadtree -i <your video file> -o <name of the converted file>`. Right now the decoder assumes the file is named with the extension .qtv, so please use that until I implement having audio in the same file. The video will show a few stats, including an estimate of when it'll finish and how hard it's being compressed.

## Playing the video
Find a way to get the file on your computer, make sure it's not being changed in the process since any small mistakes will be very noticeable, removing a single bit would make the entire video completely unrecognizable.

After that, you can run `videoplayer <video file>`. Right now you must not specify the .qtv extension when playing videos, this is a temporary solution for audio and will be replaced by a real solution later.

There's no API to decode the video right now, so decoding the video from Lua is not possible yet unless you're willing to open the code yourself and copy the relevant parts. This will also be replaced by an actual solution later.

Also, it's worth mentioning that you can change the color palette of any monitor to change the two colors of the video.