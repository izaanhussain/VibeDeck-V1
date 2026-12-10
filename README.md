# VibeDeck-V1
A custom 3×3 macropad built from scratch with a XIAO RP2040, custom PCB, and 3D-printed case & contains 9 switch keys, a rotary encoder, and an OLED screen. I made this for hackclub embassy

<img width="977" height="743" alt="WhatsApp Image 2026-11-08 at 1 47 49 PM" src="https://github.com/user-attachments/assets/d52fdcd4-e877-464e-91b4-8aa1071fd62a" />


## Features

* 9 programmable keys
* EC11 rotary encoder with push button
* 0.91" OLED display
* Custom PCB designed in KiCad
* 3D-printed two-piece case
* QMK firmware
* DSA keycaps
 

# PCB 
The PCB is made in Kicad

<img width="502" height="572" alt="image" src="https://github.com/user-attachments/assets/2a657c04-04e2-4fdb-8c49-ad0e6df2ebd8" />


<img width="601" height="630" alt="image" src="https://github.com/user-attachments/assets/c419e799-c0d8-4dbe-9e9b-6ec000e8f632" />


# Schematic

<img width="845" height="591" alt="image" src="https://github.com/user-attachments/assets/5cb51dbd-4600-4ca7-bab1-a474490a98a0" />

# Case
i used the case from https://github.com/Laval32/Custom-Macropad
<img width="977" height="743" alt="WhatsApp Image 2026-11-08 at 1 47 49 PM" src="https://github.com/user-attachments/assets/71077600-af35-4e7f-afd6-d5293a5dc749" />


## BOM

| Quantity | Part                               |
| -------- | ---------------------------------- |
| 1        | XIAO RP2040                        |
| 9        | 1N4148 Diodes                      |
| 9        | Cherry MX Switches                 |
| 1        | EC11E Rotary Encoder (with switch) |
| 1        | 0.91" OLED Display                 |
| 9        | DSA Keycaps                        |
| 4        | M3×16mm Screws                     |
| 4        | M3×5mm×4mm Heatset Inserts         |
| 1        | 3D-Printed Case (Top + Bottom)     |

## Firmware
VibeDeck uses KMK firmware with CircuitPython, located in the Firmware directory
## credits
i made everything as u can check in the lapse except i tried to make the case which i couldnt so i used the case and firmware written by https://github.com/Laval32/Custom-Macropad
I do not claim any credit for his works the CAD case credits:- https://github.com/Laval32/
This project was made and shipped to #embasyy hackclub YSWS
