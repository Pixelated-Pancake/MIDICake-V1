![Banner](Pictures/BannerV2.png)

# MIDICake V1 
A MIDI Keyboard made using [Fabricate's](https://fabricate.hackclub.com/docs/guides-midi-keypad) MIDI Keyboard guide. Also my first ever hardware project!!

<br>

[![View PCB on KiCanvas](Pictures/PCBBadge.svg)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FPixelated-Pancake%2FMIDICake-V1%2Fblob%2Fmain%2FPCB%2520and%2520Schematic%2FPancakeSoundboard.kicad_pro)

<br>

## I. Basic Information

- This is a [MIDI Keyboard](https://en.wikipedia.org/wiki/MIDI_keyboard) that I'm planning to use as a soundboard for random audio clips that I have laying around
- It was a super fun experience!! Check out the [Journal.md](JOURNAL.md) file I wrote for this!! It's not SUUUPER detailed but I like it. I fear I am becoming a documentation nerd (which may be a good or bad thing-)
- This MIDI Keyboard (Which I'm going to refer to as "The MIDICake" from now on) has a rotary encoder knob, 3 mechanical switches, and 6 capacitive touch pads which can be programmed to do literally anything-
- Here's some cool pics of the render! <br><br>
<img src="Pictures/BlenderAngled.png" alt="PCB" width="40%"> <img src="Pictures/BlenderTop.png" alt="PCB" width="40%">

<br>

## II. Tech Stack

- I used like the most common tools for this:
    - KiCad 10.0 for the [PCB](Pictures/PCB2.png) and [Schematic](Pictures/Schematic.png)
    - Blender 5.2 for the [renders](Pictures/BlenderAngled.png)
    - Canva for stuff like the [banner](Pictures/BannerV2.png)
    - (Prospective) QMK Firmware which is gonna be pushed through the (currently empty) [main.py](Firmware/main.py) file
- Overall a pretty basic tech stack but it gets the job done.

<br>

## III. Fabrication 
- Relatively easy ngl. Head over to the [BOM PDF](Miscellaneous/BOM.pdf) and check out the parts there
- Find the gerber files [here](Production_Files_and_Custom_Footprints/production/GerberFiles.Zip) OR find it at Production_Files_and_Custom_Footprints --> production --> GerberFiles.Zip
- Order the PCB from your manufacturer of choice, set the PCB color to black, and select an ENIG finish if you have the budget. Normal finishes are fine but ENIG finishes prevent the copper capacitive touch switches from getting oxidised, as well as giving them a beautiful gold color
- Note: The prices shown in the BOM are NOT for ENIG finishes. They are for HASL Lead free finishes.
- The PCB's that arrive when you order them should look like this (Left: Top View, Right: Bottom View)<br><br>
<img src="Pictures/TopRenderRAW.png" alt="PCB" width="40%"> <img src="Pictures/BottomRenderRAW.png" alt="PCB" width="40%">

- Then go ahead and order the components from wherever youd like, and solder them on :D

<br>

## IV. Problems, processes, and postulations
- Yes I made sure everything started with p-
- Anyways. Problems. Not a lot thankfully, I just faced issues with the rendering, as the plugin I was using (pcb2blender) for getting the PCB and components onto Blender was faulty. However, that was easily overcome with a plugin that allowed Blender to accept .step files as imports
- Getting to learn KiCad and designing my first PCB was super fun actually. Honestly loved it and I might make a V2 thats self sufficient - i.e: it has a battery and a speaker
- That's pretty much it. I spent a *lot* of time on this - Since its my first time I didnt really know how any of this worked.
- Hopefully future hardware projects wont take soooo long lol

<br>

## V. AI Disclosure
- I didnt use any AI for the designing part. I used it for stuff like figuring out how to render properly, use markdown links on this readme / the journal, and for sanity checks for the schematic and PCB.

<br>


## VI. BOM

| Serial Number | Component | Price |
| :---: | :---: | :---: |
| 01 | Low Profile Switches | $2.70 | 
| 02 | EC11 Rotary Encoder | $1.00 |
| 03 | XIAO ESP32 - S3 | $12.85 |
| 04 | PCB (JLPCB) | $5.20 |
| 05 | Delivery (Total) | $4.50 |

| Total Cost | $26.20 |
| :---: | :---: |

<br>

## VII. Misc Notes
- About the CAD models for the keycaps, I can't seem to find reliable dimensions for the keycaps or the EC11 Rotary Encoder (The one on my BOM is a slightly different version than the CAD models on my PCB)
- Firmware is also something I need to do once I recieve all the parts to build this project.