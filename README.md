
<!--START_SECTION:BOM-TABLE-->
| Item | Qty | Supplier | Cost/item | Total Cost | link |
| --- | --- | --- | --- | --- | --- |
| CC0805KRX7R9BB104 | 20 | LCSC | 0.0139 | 0.28 | [Link](https://www.lcsc.com/product-detail/C49678.html) |
| CL21B225KAFNNNE | 10 | LCSC | 0.0238 | 0.24 | [Link](https://www.lcsc.com/product-detail/C19110.html) |
| AC0805KKX7R5BB105 | 20 | LCSC | 0.0290 | 0.58 | [Link](https://www.lcsc.com/product-detail/C3869051.html) |
| CL21A475KAQNNNE | 20 | LCSC | 0.0223 | 0.45 | [Link](https://www.lcsc.com/product-detail/C1779.html) |
| CL21A106KAYNNNE | 20 | LCSC | 0.0309 | 0.62 | [Link](https://www.lcsc.com/product-detail/C15850.html) |
| CC0805JRNPO9BN330 | 100 | LCSC | 0.0067 | 0.67 | [Link](https://www.lcsc.com/product-detail/C107115.html) |
| TCC0805X7R103K251DT | 100 | LCSC | 0.0061 | 0.61 | [Link](https://www.lcsc.com/product-detail/C282726.html) |
| CL21B474KBFNNNE | 20 | LCSC | 0.0183 | 0.37 | [Link](https://www.lcsc.com/product-detail/C13967.html) |
| MCA08HQ0R8C251T7 | 5 | LCSC | 0.3037 | 1.52 | [Link](https://www.lcsc.com/product-detail/C42432083.html) |
| TCC0805COG101J500BT | 50 | LCSC | 0.0053 | 0.27 | [Link](https://www.lcsc.com/product-detail/C376859.html) |
| MCA08HQ0R5C251T7 | 5 | LCSC | 0.2234 | 1.12 | [Link](https://www.lcsc.com/product-detail/C42432082.html) |
| MCA08HQ1R2C251T7 | 5 | LCSC | 0.3010 | 1.51 | [Link](https://www.lcsc.com/product-detail/C42432085.html) |
| MPZ1608S601ATA00 | 10 | LCSC | 0.0127 | 0.13 | [Link](https://www.lcsc.com/product-detail/C107335.html) |
| SX1280IMLTRT | 1 | LCSC | 4.6402 | 4.64 | [Link](https://www.lcsc.com/product-detail/C125969.html) |
| TYPE-C16PIN | 10 | LCSC | 0.0596 | 0.60 | [Link](https://www.lcsc.com/product-detail/C393939.html) |
| MLZ2012M150WT000 | 10 | LCSC | 0.0745 | 0.75 | [Link](https://www.lcsc.com/product-detail/C383402.html) |
| AHW2012C-3N0JTF | 10 | LCSC | 0.0378 | 0.38 | [Link](https://www.lcsc.com/product-detail/C19633912.html) |
| 0805W8F1002T5E | 100 | LCSC | 0.0032 | 0.32 | [Link](https://www.lcsc.com/product-detail/C17414.html) |
| 0805W8F5101T5E | 100 | LCSC | 0.0027 | 0.27 | [Link](https://www.lcsc.com/product-detail/C27834.html) |
| HRC0805J000 FNTN | 100 | LCSC | 0.0016 | 0.16 | [Link](https://www.lcsc.com/product-detail/C54921246.html) |
| RC0805FR-071KL | 100 | LCSC | 0.0028 | 0.28 | [Link](https://www.lcsc.com/product-detail/C95781.html) |
| STM32F405RGT6 | 1 | LCSC | 6.6009 | 6.60 | [Link](https://www.lcsc.com/product-detail/C15742.html) |
| BMI270 | 1 | LCSC | 2.4123 | 2.41 | [Link](https://www.lcsc.com/product-detail/C2836813.html) |
| W25Q128DR-TD | 1 | LCSC | 2.5194 | 2.52 | [Link](https://www.lcsc.com/product-detail/C49211308.html) |
| AP2112K-3.3TRG1 | 5 | LCSC | 0.1121 | 0.56 | [Link](https://www.lcsc.com/product-detail/C23380830.html) |
| USBLC6-2SC6 | 5 | LCSC | 0.1536 | 0.77 | [Link](https://www.lcsc.com/product-detail/C7519.html) |
| ANT2012LL13R2400A | 1 | LCSC | 0.3587 | 0.36 | [Link](https://www.lcsc.com/product-detail/C19192917.html) |
| XC32M4-8.000-F18LJDT | 5 | LCSC | 0.1811 | 0.91 | [Link](https://www.lcsc.com/product-detail/C2905353.html) |
| CF4052M00010001 | 5 | LCSC | 0.1179 | 0.59 | [Link](https://www.lcsc.com/product-detail/C7294606.html) |
| LQP03HQ2N5B02D | 20 | LCSC | 0.0368 | 0.74 | [Link](https://www.lcsc.com/it/product-detail/C237441.html) |
| PCB | 1 | JLPCB | 2 | 2 |  |
| Estimated total shipping |  |  | 0.50 | 0.50 |  |
<!--END_SECTION:BOM-TABLE-->


# Kyuuby-Deimos
A normal quadcopter drone's flight controller. this is only the V1, but in the future i will build a better one, becaus this one doesnt have the motor input and output.
It uses an STM32F405 as MCU, wit ha 8MHz crystal as OSC. It uses a SPI3 protocol to communicate with the SX1280 ( the radio module ) and SPI1 protocol for the BMI270, the IMU (Gyroscope and Accelerometer).
Its only purpose for now is to be a test to see if my design can works, so in the firmware there won't be anything difficult.

You will find a "detailed" (hope its detailed enough) guide in /Firmware.

# Schematic: 
<img width="1478" height="839" alt="image" src="https://github.com/KYUUBYZ/Kyuuby-Deimos/blob/main/Images/Kyuuby-Deimos-Physical%20View.png" />

# PCB:
<img width="1000" height="871" alt="image" src="https://github.com/KYUUBYZ/Kyuuby-Deimos/blob/main/Images/Kyuuby-Deimos.png" />

# Physical View:
<img width="914" height="903" alt="image" src="https://github.com/KYUUBYZ/Kyuuby-Deimos/blob/main/Images/Kyuuby-Deimos-Schematic.png" />


Everything made by me and with the help of internet!
