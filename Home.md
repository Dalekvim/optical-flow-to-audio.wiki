# Welcome to the Optical Flow to Audio wiki!
The aim of this project is to produce software that can extract information from video, using techniques from computer vision, and convert that into sound. The motivation behind this is to allow the blind to see with their ears.

## Speed
Most of the existing sound technologies are extremely slow. Laughably slow — like one frame = second of audio, slow. This is something that I believe needs to change.

## Extracting Information
What information about their surroundings is most important to a blind person?

They should be given some information about distances to objects. And linking into that, they should also be able to hear movement in their surroundings, by which I mean any change in the image not caused by their motion.

But we also need to consider what is not important. It is not possible to convert all the information in an image into sound and still have sound natural and easy to understand.

I believe that the colour/intensity information in the video should not be directly conveyed through audio. This restriction differs from any existing seeing-with-sound technologies, including [vOICe vision technology](https://www.seeingwithsound.com/).