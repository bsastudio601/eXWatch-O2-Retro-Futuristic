![Status](https://img.shields.io/badge/status-in%20progress-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

<h1 align="center">eXWatch O2</h1>


<p align="center">
  <img src="Assets/render.png" width="600" alt="Render of the Zn1 MP3 player case">
</p>

<p align="center">
  A simple Digital Retro Futuristic wrist watch powered by <b>attiny414</b> that runs on CR2032 3V coin cell battery</p>

<p align="center">
  <a href="https://cad.onshape.com/documents/fe9e66c05a9a5240e2d807e1/w/38821b05b851ba7336941aec/e/388c70acb3fbe5effae8ff78?renderMode=0&uiState=6b2ab9371fb9522060f1f27e">View 3D Model (Onshape) .</a>
  <a href="https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2Fbsastudio601%2FeXWatch-O2-Retro-Futuristic%2Ftree%2Fmain%2FPCB%2Fexwatch_O2"> View PCB</a>
</p>

> [!CAUTION]
> **As of now The pcb is not tested physically . I still have to built and test it myself to make it polished. This message will be removed once everything is good to go**

# Note!

the repo has two version of the watch. eXWatch O2 and eXWatch O2 slim.

the default version is 16.5mm in thickness with pcb. and the slim version is 12.5 mm in thickness with pcb.

so keep this in mind while browsing the repo and deceiding which one to build!

# Contents
- [PCB Design](#pcb-design)
- [Case Design](#case-design)
- [How to build](#how-to-built)
- [Materials](#materials)
- [Future Updates](#future-updates)

# PCB Design

- use 1.5mm  pcb for stronger build

- The pcb is designed around four one digit 0.2 Inch Seven segment display. 

- attiny414 is used as the mcu paired with a 32.768kHz Crystal for time keeping in theory it should give several month of batterylife.
- I made two version one with a CR2032 BS-6 battery holder and another with CR2032 3002 battery holder. basically one normal version another slim version.

> [!NOTE]
> You will need a external programmer like **FT232RL usb programmer** any usb to ttl programmer works!


## images of pcb and schematic 

the schematic
<p align="center">
  <img src="Assets/sch.png" width="600" alt="Render of the Zn1 MP3 player case">
</p>

the normal version
<p align="center">
  <img src="Assets/pcb.png" width="600" alt="Render of the Zn1 MP3 player case">
</p>

the slim version
<p align="center">
  <img src="Assets/pcb_slim.png" width="600" alt="Render of the Zn1 MP3 player case">
</p>



# Case Design

The case is meant to be printed in **clear SLA resin** (for example from JLCPCB).

- the wall is 1.5mm thick.

- this files are designed to use heatinsert

- the screw hole are for m2 and the heatinsert is for m2 too!


> [!WARNING]
> I used the tolerence for sla resing priting from jlcpcb you might need to do some test print if you are priting on your own printer.


## images of the case

The Default is 16.5mm thick in total
<p align="center">
  <img src="Assets/case.png" width="600" alt="Render of the Zn1 MP3 player case">
</p>


The slim is 12.5mm thick in total
<p align="center">
  <img src="Assets/case_slim.png" width="600" alt="Render of the Zn1 MP3 player case">
</p>


# How to built 

## Step 1: the pcb 


- First you have to order the pcb from your choice of pcb manufaturer. you can have it ordered assembled or you can assembly on your own you in which case you might need a hot plate or hot air gun but can be done with a soldering iron too.

- [Click here to Download Gerber Files (.zip) to uploading to the pcb manufacturer](PRODUCTION) select the version you are making i.e default or slim 

- after getting thee pcb check the component values from the schematic and solder the components with heat gun, hotplate or soldering iron. whichever works best for you

- [Check here to download the schematic it has more details about other values to keep in mind too](PCB)

- With this our pcb is complete!

## Step 2: Uploading the code

- [Click here to download the code](CODE)

- to actually program follow this wiring

| FT232RL programmer | watch (attiny414) |
|-----|-----|
| TX -> 1K resistor | UPDI |
| RX | UPDI |
| VDD | 3.3V |
| GND | GND |

- after that it should apppear in arduino IDE

> [!WARNING]
> SET THE PROGRAMMERS VOLTAGE SELECT TO 3.3V. AND DO NOT PROGRAM WITH THE BATTERY INSERTED

> [!CAUTION]
> CODE IS NOT FINISHED RIGHT NOW. IT IS A PROOF OF CONEPECT TEST CODE. I CANT CODE ANY FURTHER WITHOUT TESTING WITH THE MODULES BUT EXPECT TO GET FULL RELEASE IN MID 2027.

## Step 3: Assembly

- [Print all the parts here with your decided version of slim or default](PRODUCTION)

- now we need to prepare the case and assemble everything. 

- first insert the heatinserts on the top half of the case its in the BOM section [Materials](#materials)


- now place the pcb facing down on the top half of the case,

- insert the battery

- after inserting the battery place the back part of the on top of the pcb.7

- now screw in the screws. [Materials](#materials)

## thats the basic assembly of our mp3 player!

# Materials

| Part | Qty |
|-----|-----|
| Heatinsert M2x3| 4 |
| screw M2x8| 4 |
| pcb| 1 |
| case top | 1 |
| case bottom | 1 |
| usb programmer | 1 |
| CR2032 coin cell | 1 |
| 0.2 Inch 1 digit seven segment display| 4 |
| 74CH595 shifter | 2 |
| Attiny414 | 1 |
| 32.768kHz crystal cylinder | 1 |
| tilt switch cylinder | 1 |
| 4x4x1.5 or 4x4x2 push button smd | 2 |
| 0603 resistor 10K | 3 |
| 0603 capacitor 22uF | 2 |
| CR2032 battery holder BS-6 or 3002 | 1 |


# Future Updates 

I plan to update it regularly to make tiny adjustments to the code to make the user experience flawless! but first update im gonna make in a few days is to get it make and runnning.

# Ai usage in making of this
 
 Honestly not much ai was used. Claude was used to check my wiring and the case holes for the screws on the case.

# Conclusion

I was looking at reels and posts on printerest about pcb watches so decided to make one based on attiny414 yes its not as thin as i wanted. i wanted under 10mm but it still is good. and i plan to make a bunch of this and give to my friends and my personal use. cause its a cool watch!
