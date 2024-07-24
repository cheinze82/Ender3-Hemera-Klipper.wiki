Welcome to the Ender3-Hemera-Klipper wiki!

This is the documentation for my modifications that I made to a Creality Ender 3. I bought the printer in June 2019. I believe it is the very first series of Ender 3. It came with an 8bit mainboard without silent stepper drivers.
![Ender3](https://github.com/user-attachments/assets/1a37168d-8da0-47d6-a1fd-e14899d920f2)

The first upgrade besides printed mods was a mainboard with silent steppers. For this, I learned how to write my own firmware configuration and how to flash it to the board.

The next major update was an E3D Hemera back when it was quite new and difficult to order in Germany.

![Hemera](https://github.com/user-attachments/assets/0e75943b-a566-4d4c-91b3-77cf1c57a810)

I took a long time to finally mount it to my printer, and have tried many different self-printed part cooling solutions so far. Currently I am using [a dual 5015 fan duct](https://www.thingiverse.com/thing:5155921/files), which might cause problems with underextrusion when running both fans at 100%.

![FanDuct](https://github.com/user-attachments/assets/a6d50770-9c01-4111-8ad1-61b9777a8774)



The Hemera is mounted on a metal adapter [like this one](https://amzn.eu/d/0c6fGXkJ).

![MetalMount](https://github.com/user-attachments/assets/7c09204a-e242-4c92-9359-c323e4beb528)

Over the last months I upgraded the printer to work with Klipper. This had to be done, since the mainboard I was running up to that point had developed a fault in the extruder stepper driver. Maybe I set a current that was too high for the mainboard to handle?

The UI side of Klipper is running on a [Bananapi M2 Zero](https://wiki.banana-pi.org/Banana_Pi_BPI-M2_ZERO).
![bananapi](https://github.com/user-attachments/assets/a8a479a7-1de0-4671-8895-5778d7ac1c78)

The hardware is being controlled by a [BIGTREETECH SKR Pico V1.0](https://bttwiki.com/SKR%20Pico.html)
![BTTSKRPico](https://github.com/user-attachments/assets/65da51a1-1c77-485c-9353-3ac69ac9e6ae)

I chose this combination because I was inspired by the [The 100](https://github.com/MSzturc/the100) printer Build, which is run by the same setup, and which I might also build at some point.
![](https://raw.githubusercontent.com/MSzturc/the100/main/Build_Photos/Top%20Banner%20Claim%20v2.png)

