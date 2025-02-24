Welcome to the biancoSfera wiki!

### Table of Contents
- [01_HW](#01_HW)  
   - [M0+ eval board](#m0-eval-board-see-sam-d21-m0-board-data-sheet)  
   - [STM32 Nucleo eval board](#stm32-nucleo-eval-board-see-nucleo-144-board-data-sheet)
   - [Orient LCD Display](#orient-lcd-display)
- [02_SW](#02_SW)
   - [BSTP (biancoSfera TP)](#bstp-biancosfera-tp)



# 01_HW
This chapter describes the HW setup(s) for the biancoSfera project.

## M0+ eval board (see [SAM D21 M0+ Board Data Sheet](https://github.com/biancoSolutions/biancoSfera/blob/main/01_HW/001_datasheets/SAM_D21_DA1_Family_DataSheet_DS40001882F.pdf))
The following pinouts are currently configured for the M0+ evaluation board, within the biancoSfera project:
* **SPI MOSI:** PB22
* **SPI CLOCK**: PB23
* **SPI CS**: PB17
* **SPI MISO**: PB16
* **LCD RS**: PB10 

## STM32 Nucleo eval board (see [Nucleo 144 Board Data Sheet](https://github.com/biancoSolutions/biancoSfera/blob/main/01_HW/001_datasheets/um2861-stm32u5-nucleo144-board-mb1549-stmicroelectronics.pdf))
_Working STM32 commit: c1931cc_

The following pinouts are currently configured for the STM32 evaluation board, within the biancoSfera project:
* connected via Micro USB - not USB C
* **SPI MOSI**: PA07
* **SPI CLOCK**: PA05
* **SPI CS**: PF12
* **SPI MISO**: PA06
* **LCD RS**: PD15

## Orient LCD Display
The LCD has the following pinout (as described in [LCD Display Data Sheet](https://github.com/biancoSolutions/biancoSfera/blob/main/01_HW/001_datasheets/AMC2004AR-B-B6WTDW-SPI-specsheet.pdf))
* **pin n°1**: LED+ (Power Supply +) 4.2 V
* **pin n°2**: LED- (Power Supply -)  0 V
* **pin n°3**: GND (for STM32 → CN8 GND)
* **pin n°4**: Supply Voltage Logic (5.0 V) (for STM32 → CN8 5V)
* **pin n°5**: SPI Clock
* **pin n°6**: SPI MISO
* **pin n°7**: Operating Voltage LCD (V0) value -> 0.5 V (w/ STM32 CN8 GND)
* **pin n°8**: SPI CS (active low)
* **pin n°9**: Register Select (RS)
* **pin n°10**: n.c.

## RF69H (see [RF69H Datasheet](https://github.com/biancoSolutions/biancoSfera/blob/main/01_HW/001_datasheets/RFM69H-V1.3.pdf))

### Problems

* The Pitch of the RF69H is too small for simple Jumper Cables



# 02_SW
This chapter defines some SW elements of the biancoSfera projects.

## BSTP (biancoSfera TP)
<img src="https://github.com/biancoSolutions/biancoSferaDocs/blob/main/01_Documentation/BSTP_Single_Frame.png" width="500" />
<img src="https://github.com/biancoSolutions/biancoSferaDocs/blob/main/01_Documentation/BSTP_First_Frame.png" width="500" />
<img src="https://github.com/biancoSolutions/biancoSferaDocs/blob/main/01_Documentation/BSTP_Consecutive_Frame.png" width="500" />
<img src="https://github.com/biancoSolutions/biancoSferaDocs/blob/main/01_Documentation/BSTP_Flow_Control_Frame.png" width="500" />

## RFM69 Sample Library (CPP)
[LowPowerLab RFM69](https://github.com/LowPowerLab/RFM69/tree/205ec516ea8613a6fa0f6332d9b5155f89b9dee6)

## RFM69 Sample Library (C)
[LowPowerLab RFM69 Port](https://github.com/cristi85/RFM69)

## RFM69 Kernel Module (Pi / BBB)
[RFM69 Kernel Module](https://github.com/gkaindl/rfm12b-linux)