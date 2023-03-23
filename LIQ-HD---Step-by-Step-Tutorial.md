Welcome to the LIQ_HD wiki!

[![LIQ HD - Step-by-Step Tutorial](https://user-images.githubusercontent.com/86747820/210391484-22d733a5-80a2-4b0b-b1af-e0bcd1191616.png)](https://www.youtube.com/watch?v=GOmjNMFOfgc "LIQ HD - Step-by-Step Tutorial - Click to Watch!")


# LIQ HD: Step-by-Step Tutorial


## Materials
Item | Manufacturer (Product #) | Distributor (Product #) | Qty. | Price/Unit ($USD) | Total ($USD)
-- | -- | -- | -- | -- | --
*Arduino Mega 2560 Rev3 | Arduino (A000067) | Digi-Key (1050-1018-ND) | 1 | 48.40 | 48.40
**2.8” Capacitive Touch Shield | Adafruit (1947) | Digi-Key (1528-1050-ND) | 1 | 44.95 | 44.95
Adafruit Data Logging Shield | Adafruit (1141) | Digi-Key (1528-1044-ND) | 1 | 13.95 | 13.95
Shield Stacking Headers for Arduino | Adafruit (85) | Digi-Key (1528-1074-ND) | 1 | 1.95 | 1.95
12.5mm 3V CR1220 Lithium Battery | Jauch Quartz (CR 1220 JAUCH SB) | Digi-Key (1908-CR1220JAUCHSB-ND) | 1 | 1.09 | 1.09
8GB microSD Card with Adapter | Adafruit (1294) | Adafruit (1294) | 1 | 9.95 | 9.95
MPR121 12-Key Capacitive Touch Sensor Breakout | Adafruit (1982) | Digi-Key (1528-1038-ND) | 3 | 7.95 | 23.85
12V 5A Switching Power Supply | Adafruit (352) | Digi-Key (1528-1664-ND) | 1 | 24.95 | 24.95
Qwiic Multiport Connector | SparkFun (BOB-18012) | Digi-Key (1568-BOB-18012-ND) | 1 | 2.10 | 2.10
Qwiic Cable Breadboard Jumper | SparkFun (PRT-14425) | Digi-Key (1568-1709-ND) | 1 | 1.50 | 1.50
Flexible Qwiic Cable – 500mm | SparkFun (PRT-17257) | Digi-Key (1568-PRT-17257-ND) | 2 | 2.38 | 4.76
Flexible Qwiic Cable – 50mm | SparkFun (PRT-17260) | Digi-Key (1568-PRT-17260-ND) | 1 | 1.06 | 1.06
2.5mm Pitch 2-pin Cable Matching Pair | Adafruit (4872) | Digi-Key (1528-4872-ND) | 18 | 0.95 | 17.10
Hook-up Wire Spool Set - 22AWG Stranded-Core - 10x25ft | Adafruit (3175) | Digi-Key (1528-1746-ND) | 1 | 29.95 | 29.95
Solid-Core Wire Spool - 25ft - 22AWG - Red | Adafruit (288) | Digi-Key (1528-1750-ND) | 1 | 2.95 | 2.95
Kable Kontrol™ Heat Shrink Tubing - 2:1 Polyolefin – 3/16” - 10’ Various Colors | Cables Ties And More (HS357-S10) | Cables Ties And More (HS357-S10) | 6 | 5.97 | 35.82
Kable Kontrol™ Heat Shrink Tubing - 2:1 Polyolefin – 1/8” - 10’ Black | Cables Ties And More (HS355-S10-BLACK) | Cables Ties And More (HS355-S10-BLACK) | 1 | 5.50 | 5.50
Translucent Clear PRO Series PETG Filament - 2.85mm (1kg) (or equivalent) | MatterHackers (M-A9A-GJF6) | MatterHackers (M-A9A-GJF6) | 1 | 55.00 | 55.00
Black PRO Series PETG Filament - 2.85mm (1kg) (or equivalent) | MatterHackers (M-M82-QGPE) | MatterHackers (M-M82-QGPE) | 2 | 55.00 | 110
Purple MH Build Series PLA Filament - 2.85mm (1kg) (or equivalent) | MatterHackers(M-ZR7-0EQU) | MatterHackers(M-ZR7-0EQU) | 1 | 20.87 | 20.87
Food Safe Clear Epoxy Resin 1 Gallon | ZDSpoxy (B07VZBC6CZ) or ***ArtResin (AR1GAL) | Amazon (727040490164) or ***ArtResin (AR1GAL) | 1 | 89.98 or 129.00 | 89.98 or 129.00
One-Hole Rubber Stoppers Size 5.5 – Pack of 28 | Grainger (16ZD52) | Grainger (16ZD52) | 2 | 22.71 | 45.42
1.5” Straight Sipper Tube (custom order request) | Ancare (OT-99) | Ancare (OT-99) | 36 | 1.77 | 63.72
¼” Conductive Copper Tape | Bertech (CFT-1/4) | Digi-Key (4393-CFT-1/4-ND) | 1 | 11.84 | 11.84
  |   |   |   |   |Total | 656.66
  |   |   |   |   |Average Price per Cage | 36.48

*Alternatively, Adafruit Grand Central M4 Express featuring the SAMD51 (Adafruit 4064 - $39.95). NOT FULLY TESTED.

**Updated from original resistive touchscreen (discontinued) 

***ArtResin is USA made with its food-safe testing/certifications [readily available](https://www.artresin.com/blogs/artresin/artresin-passes-food-safety-tests)


### Tools for assembly
1. Glue gun & glue
1. Soldering gun & lead-free solder
1. Wire strippers/cutters
1. Forceps
1. Small Allen wrench or similar
1. Quad hands (optional)


## 3D Printing LIQ HD Components
All 3D printed components are made with PETG filament on an Ultimaker S5 printer. PETG has high strength, durability, chemical resistance, ease of use, and food-safe properties. 
1. For all parts, we print with a 0.4AA print core at 250ºC with the Ultimaker CURA software. 
   * On CURA, we use the “engineering - normal 0.15mm” recommended settings for everything except the bottles. 
   * For the bottles we use the “engineering - normal 0.15mm” with some modifications in the custom settings to help reduce gaps in the plastic that may leak:
     *    Layer height: 0.2mm
     *    Line Width: 0.3mm
     *    Compensate Wall Overlaps: OFF
     *    Filter Out Tiny Gaps: OFF
     *    Print Thin Walls: ON
     *    Flow: 105%
     *    Enable Print Cooling: OFF
1. Users should determine what print settings works best for their 3D printer setup prior to printing a full LIQ HD set. A full set includes:
   * 32x “Device LEG”
   * 18x “Device TOP” (with optional “Device TEXT” in a different color)
   * 32x “Device CLIP”
   * 32x “Bottle”
   * 1x “Arduino box TOP” (with optional “Arduino box TEXT” in a different color)
   * 1x “Arduino box BOTTOM”
   * 2x “Sensor case BOTTOM”
   * 2x “Sensor case TOP”
   * 32x “Card Holder”

## Build Instructions
### LIQ HD Central Hub 
1. Data Logger Shield:
   * On the backside of the Data Logger Shield, cut the connection between the CS pin solder pads. 
   * Use a short jumper wire to connect pin CS and pin 7. 
   * Solder in place. 
   * To install shield stacking headers to the data logger, first insert the headers onto the Touchscreen Shield. 
   * Stack the Data Logger Shield on the Touchscreen Shield. 
   * Secure with tape and solder each header pin. 
   * Insert the final 2x3 header onto the Arduino Mega. 
   * Detach the Data Logger from the Touchscreen and mount it onto the Arduino Mega. 
   * Solder the pins in place. 
   * Insert the coin battery into the Data Logger.
1. Touchscreen Shield
   * On the backside of the Touchscreen Shield, create a solder bridge across the backlite #5 solder pads. 
   * Mount the Touchscreen shield onto the Data Logger (which should now already be mounted to the Arduino Mega.). 
1. MPR121 Capacitive Sensor Boards
   * LIQ HD uses three 12-channel capacitive sensor boards for a total of 32 sippers (18 cages). Board #1 corresponds to cages 1-6, Board #2 corresponds to cages 7-12, Board #3 corresponds to cages 13-18.
   * Board #1 will remain unmodified. Boards #2 and #3 need to be modified to change the I2C addresses. 
   * For Board #2, solder a jumper wire from pin 3Vo to ADDR. 
   * For Board #3, solder a jumper wire from pin SDA to ADDR. 
   * Cut excess wire as needed. 
   * For each sensor board, insert color-coded 7” heat shrink tubing over 6 female 2-pin connectors (3 sets of 6).
   * Starting at pin 0, solder the wire ends to the MPR121 board. For consistency, red wires are even, and black wires are odd. 
   * Solder the remaining connector pairs to the board in color-coded order. 
   * Shrink the heat tubing with a heat gun. 
   * To prevent wires from becoming detached, apply a layer of hot glue on their solder joints. Repeat on the backside of the sensor boards. 
   * Repeat this process for each board. 
1. Final Arduino Assembly
   * Connect the Qwiic breadboard jumper cables to the Arduino. Black – GND, Red – 5V, Blue – pin 20, Yellow – pin 21. 
   * Secure with a bit of hot glue. 
   * Insert the assembled Arduino into the 3D printed housing by aligning to the plastic prongs. 
   * Connect the Qwiic jumper cable to any port on the Multiport Connector. 
   * Connect the 50mm Qwiic cable to the port on the opposing side. 
   * Connect the MPR121 Board #2 to the other end of the 50mm Qwiic cable and secure into the 3D printed housing. 
   * Connect each 500mm Qwiic cable to the remaining ports on the Multiport Connector. 
   * Connect sensor Board #1 and Board #3 to the upper and lower Qwiic cables, respectively. 
   * To make a ground wire, insert the stripped end of a solid core wire into the Arduino GND pin and secure it with hot glue. 
   * Close the 3D printed housing by aligning the upper notches of the box and carefully pushing the lower notch while closing. 
   * Insert the SD card. 
      * If you are using an Arduino Mega microcontroller, insert a standard size SD card (or microSD with adapter) into the Data Logger Shield.
      * If you are using an Adafruit Grand Central M4 Express microcontroller, insert a microSD directly into the microcontroller. 
   * Secure the sensor boards in the 3D printed boxes. 

### Arduino Software Installation
1. To upload the code, download the Arduino IDE (https://www.arduino.cc/en/software) and install the necessary libraries from the toolbar (Sketch > Include Library > Manage Libraries…).
   * Adafruit_GFX 
   * RTClib 
   * Adafruit_MPR121
   * Adafruit_ILI9341 
   * Adafruit_FT6206
   * SdFat (for Adafruit Grand Central M4 Express only)
1. Download the LIQ HD Arduino Code (https://github.com/nickpetersen93/LIQ_HD).
   * If you are using an Arduino Mega microcontroller, open “LIQ_HD_Ardunio_Mega”
   * If you are using an Adafruit Grand Central M4 Express microcontroller, open “LIQ_HD_Adafruit_Grand_Central”. NOT FULLY TESTED.
1. Move the folder to your main Arduino project director folder (usually Documents/Arduino).
1. Double click on any .ino file in the folder to open the code in the Arduino IDE. Alternatively, open directly from the Arduino IDE. 
   * Important: The folder name must match the name of the main .ino file (i.e.  “LIQ_HD_Ardunio_Mega.ino”) for the code to open properly. 
1. Plug in the Arduino using the USB-B cable. 
1. In the “Tools” menu, ensure the correct board, processor and port are selected. 
   * If you are using an Arduino Mega microcontroller, the options should be pre-installed to the Arduino IDE.
   * If you are using an Adafruit Grand Central M4 Express microcontroller, follow the instructions on the Adafruit website (https://learn.adafruit.com/adafruit-grand-central/setup) to add the board to the Boards Manager.
1. Upload the code. 
1. The LIQ HD central hub is now ready for use. 

### LIQ HD In-Cage Components
1. Attached device legs to the top with hot glue. The side with the circular notch faces forward. 
1. Extend the wires of the male 2-pin connectors by soldering 10” (~25.5cm) pieces of wire to the ends. Secure with shrink tubing. 
1. Cover with a 7” (~18cm) piece of color-coded shrink tubing. 
1. Thread the wire ends through the top of the device and out each leg. Red wires go left, black wires go right. 
1. Strip each wire end about ¼” (~1cm). 
1. For each sipper, cut a 3” x ¼” (~8cm x 1cm)piece of copper foil tape. 
1. Mark the tape ¾” (~2cm) from one end. 
1. Solder in place with the tip of the wire on the marking. 
1. To secure the copper tape to each sipper clip, carefully fold the tape in half (adhesive side out). 
1. Remove the paper backing without bending the copper tape. 
1. Carefully insert the copper tape into the sipper clip. 
1. Using a small Allen wrench (or similar), firmly press the copper foil tape against the inner walls of the clip. 
1. Use a metal sipper to ensure the copper tape is adhered to the sipper insert. 
1. Repeat for each sipper clip (32 total). 
1. Secure each sipper clip flush to the bottom (rounded side down) of each device leg with a bit of hot glue. 
1. Repeat the process for each in-cage device (18 total). 
1. Use a heat gun to shrink the color-coded tubing. Be careful not to melt the 3D printed parts. 
1. Finally, label each in-cage device. 

### Bottles
1. 3D printed bottles are coated internally with food-safe epoxy resin to prevent leaks from occurring 
([ZDSChem Epoxy FDA Food Grade Certificate 2022 from SGS (PDF)](https://github.com/nickpetersen93/LIQ_HD/files/10889273/ZDSChem.Epoxy.FDA.Food.Grade.Certificate2022.pdf)). 
1. In a well-ventilated space, carefully measure equal volumes of part A and part B. 
1. Combine 1:1 parts A and B in a disposable container. 
1. Mix until fully incorporated, about 2 minutes. Be careful not to produce bubbles. 
1. Carefully pour the resin mixture into the bottle and coat all inner surfaces. 
1. Use the remaining mixture to coat more bottles. 
1. 100mL of resin coats about 16 bottles. 
1. Allow the resin to cure for at least 24 hours. 
   * It is best to allow the bottles to cure with the flat side down. If bottles are left to cure with the opening facing down, the resin will pool at the bottle rim and make it difficult to insert the rubber stopped when cured. 
1. Wash with soap and water prior to use. 

## Using LIQ HD 
### Setup
1. Secure the LIQ HD central hub holder to the side of the ventilated rack. 
   * It is recommended to use a strong adhesive tape.
1. Firmly insert the central hub into the holder. 
1. Secure the exposed ground wire to the grounding source, such as the metal rack. 
1. Plug in the DC power supply to a nearby outlet. 
   * Capacitive sensors are susceptible to electrical noise, so it is recommended to secure the power cable away from any of the LIQ HD wires. 
1. LIQ HD devices have been optimized for use in Lab Products mouse cages and ventilated racks. 
   * First, insert each in-cage device on the front lip of the cage. 
   * Insert each bottle. Be sure to align each metal sipper fully within the sipper clips. 
   * Place the metal food rack in the cage and firmly close the lid. 
   * Secure the cage information to the front with the 3D printed cage card holder. 
   * Insert each cage into the ventilated rack. 
1. The system is designed to accommodate 18 cages in a 2x9 vertical configuration. 
1. Board #1 goes to cages 1-6, Board #2 goes to cages 7-12, and Board #3 goes to cages 13-18.
1. Use the 2-pin connectors to connect each cage to sensor boards. Pull firmly to disconnect when needed. 
1. Although not fully optimized, LIQ HD devices also fit easily into Allentown mouse cages and ventilated racks. 
   * Wire lengths may need to be adjusted. If you choose to modify the wire lengths, it is important that all wire lengths are kept consistent across devices because wire length directly affects capacitance and will change sensor sensitivity. 

### Touchscreen Interface
1. Settings
   * Tap on the cogwheel icon to change the settings. 
   * The date and time are automatically synced to your computer at the time of upload. 
      * To edit, tap on the unit to change and tap “C” to clear. 
      * Input the new value and tap “OK”. 
      * Tap save to return to the settings menu. 
   * The touchscreen backlight will automatically dim during the animal's dark cycle. 
      * For example, a reverse 12 hour/12 hour light cycle that starts at 6:00 PM would have lights on at “18” and lights off at “6”. 
   * The preloaded capacitive sensor thresholds should be confirmed by the user. 
      * Increase the touch threshold and release threshold to decrease the touch and release sensitivities. 
      * The sensors will calibrate at the start of each recording. 
   * Users may choose to have sensors auto recalibrate every 24 hours. 
      * It is best to choose a time when animals are at least active (during the light cycle). 
      * Sensors will recalibrate once only if there have been no licks within “X” amount of seconds. 
   * Users have the option to turn on and off recording parameters. 
      * Lick Number (number of licks)
      * Lick Duration (contact time in milliseconds on the sipper)
      * Bout Number (number of drinking bouts)
      * Bout Duration (length in time in milliseconds of drinking bouts)
      * Bout Lick Number (number of licks occurring only during bouts)
      * Bout Lick Duration (contact time in milliseconds on the sipper only during bouts)
   * By default, the drinking data are logged every minute and synced to the SD card every 10 minutes. 
      * Users may choose to change these intervals. 
   * Tap “Save” to return to the main menu. 
      * Tapping “Reset” will only reset the settings on that specific page to the default values.
1. Recording
   * Before starting the recording, tap the side of the experimental bottle (sucrose, ethanol, etc.) 
   * Tap “START!” to begin recording. 
   * Sensors will calibrate at the start of each recording. 
      * It vital that mice are not currently drinking and that the user steps back. 
   * The recording screen shows the cumulative link number for each cage during the recording. 
      * Tap “Refresh” to update the values. 
   * Tap “Pause” to temporarily stop the recording. 
      * While paused, users may safely remove the SD card for data transfer. 
      * Reinsert the card before tapping “Resume”. 
   * Sensors will recalibrate again upon resuming. 
      * Again, it is vital that mice are not currently drinking and that the user steps back. 
   * Tap “Save & Quit” to sync any unsaved data to the SD card and stop the recording. 
   * Tapping “Eject SD” allows the user to safely remove the SD card.
      * Reinsert the SD card and tap “Mount SD” prior to starting the next recording.
