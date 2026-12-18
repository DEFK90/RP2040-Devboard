## Setting Up Power & USB-C/ 40min

started laying out the schematic for my RP2040 devboard in ki cad today!!! Got the main microcontroller placed and wired up the 3V3 and 1V1 power rails. To keep the power clean, I put together two rows of 0.1uF and 1uF decoupling capacitors
<img width="698" height="432" alt="image" src="https://github.com/user-attachments/assets/695602ef-e1f5-4408-a16e-d073247f8fa5" />

## Finishished the Schematic!! yay / 1h 45m

finally got the entire schematic heres everything I added:
 an MCP1700 3.3V ldo with two 10uF bulk caps,
 27Ω resistors on the USB data lines,
 the 12MHz crystal with 33pF load caps and a 1K damping resistor, he W25Q16 flash chip, Broke out all the GPIOs, power, and SWD pins
 <img width="900" height="580" alt="image" src="https://github.com/user-attachments/assets/f3e212a9-38e0-4e87-81e8-03dc1088e510" />
the schematic picture is above 



## FOOTPRINTS donee / 30m

<img width="631" height="567" alt="image" src="https://github.com/user-attachments/assets/ea9f5534-a151-4337-9b6f-d902c15f7c82" />
<img width="606" height="99" alt="image" src="https://github.com/user-attachments/assets/06a30832-130a-4962-808c-5fee41451f12" />


## Updated the PCB

<img width="767" height="547" alt="image" src="https://github.com/user-attachments/assets/42f4a91d-b7c8-41c5-88c8-
c8302c6086d4" />

## Positioning

positioned the parts with the J2 on the left, J3 on the right with the U1 (rp2040) in the middle
<img width="317" height="445" alt="image" src="https://github.com/user-attachments/assets/4f2fec96-1038-48cb-8db6-55f830610c89" />






