# Mechanical build

To start we must first build the physical robotic arm. This arm is a simple prototype that we will use to test and learn various electrical and software principles. 
There are many designs of DIY robotic arms the one in this example is a classic 3D printed arm that is powered by cheap servos. Some robotic arms are made of cardboard
or metal but to find the right balance between strength and accessibility this design uses PLA (a kind of plastic used by 3D Printers). Creating this robot will require the use 
of a 3D printer but you use one at a local library or makerspace. First I have listed all of the items required to make this build possible.



(to see more logistics on how to acquire or use a 3D printer look below)

# BOM 

(BOM stands for Bill of Materials, this is the list of what is reqired for the physical build)
Go to the links provided otherwise search these up


* **Frame:** 3D-Printed PLA Arm Parts
* **Servos:** 3x MG996R Servos (Base, Shoulder, Elbow) + 1x SG90 Micro Servo (Claw)                                            Link: https://a.co/d/05R0A7mD
* **Hardware:** Assorted Servo Horns & M4 Mounting Screws                                                                      (these should come with your servos when purchased offline)
* **Microcontroller:** Arduino Uno (with USB cable)                                                                            (Any arduino UNO or Offbrand Ardunio UNO should be fine)
* **Power:** External 5V–6V Power Supply (to power the servos safely)                                                          Link: https://a.co/d/0gpU9f1T   (needs barral plug with "DC terminal connector"
* **Wiring:** Breadboard & Jumper Wires                                                                                         Link for jumper wires: https://a.co/d/0bJK1rqP
* **Vision:** Standard USB Webcam





## 3D Printing the Arm

Download the ready-to-print STL files from the "stl-file" folder in this repository. (STL files are just the blueprints that a 3D printer uses to print an object) Designing a custom robotic arm from scratch requires advanced CAD tolerances, so providing pre-made parts lets you jump straight into electronics and coding. I hope to upload a tutorial on how to learn CAD and design your own customized arm soon. 

If you do not have a 3D printer, check your school engineering lab, local library, or a nearby makerspace. If those are not great options you can order a 3D print through the mail with websites like: https://printathing.com/ I have used there service before and found it to be very helpful. 

* **Material:** PLA
* **Infill:** 20% (use 30%–40% for the base and main shoulder link so they do not flex)
* **Supports:** Enable supports for overhangs on the claw and servo brackets

  ## 3D Printing Basics

3D printing builds solid plastic objects from a digital 3D model by melting a thin strand of plastic filament (like PLA) and laying it down one flat layer at a time from the bottom up.

Before printing your parts, you will load the STL files into a **slicer** program (like Cura or PrusaSlicer) and set two key options:

* **Infill:** The internal lattice structure printed inside a solid part. `0%` infill is completely hollow, while `100%` is solid plastic. Using **20% infill** keeps parts lightweight and fast to print, while **30%–40% infill** on the base and shoulder arm adds extra stiffness so they do not bend under the weight of the motors.
* **Supports:** Temporary, break-away plastic pillars generated underneath overhanging parts. Because a 3D printer cannot print plastic into empty mid-air, supports hold up horizontal bridges and servo brackets during the print and snap off easily with pliers afterward.

If you choose to go with Print a Thing or another website service just follow the instructions on the website all you need is your stl files

If you are using a Makerspace or Library 3D Printer follow the instructions:

You will rarely plug your own laptop directly into a public 3D printer. Most makerspaces have a dedicated computer next to the printers, or they use SD cards and USB drives to transfer files.

1. **Bring Your Files:** Save the `.stl` files onto a USB flash drive (or access them from Google Drive/GitHub on their shop computer).
2. **Slice on Their Computer:** Open the slicer software on the makerspace computer—it is already pre-configured with the exact settings for their printers. Import your `.stl`, set **PLA**, **20%–30% infill**, and **Supports**, then click **Slice**.
3. **Transfer to the Printer:** Export the `.gcode` file onto the printer's SD card or USB stick (or click **Send to Printer** if they use Wi-Fi).
4. **Start & Watch Layer 1:** Ask staff to confirm the bed is ready, select your file on the printer screen, and press **Print**. Watch for 2 minutes to make sure the first layer sticks cleanly to the bed.
