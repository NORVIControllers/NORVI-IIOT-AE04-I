# NORVI IIOT-AE04-I – Hardware Test Example

## Overview

This example demonstrates how to run a full hardware test on the NORVI IIOT-AE04-I controller.

The purpose of this example is to show how to:

- Initialize the OLED display and the two ADS1115 analog-to-digital converters
- Read the DS3231 RTC and print the date and time
- Mount the microSD card and print the card type and size
- Read the status of the 6 digital inputs
- Read the front-panel buttons
- Read the 4–20 mA analog inputs as raw ADC values
- Switch the 2 transistor outputs ON and OFF alternately
- Send test data over RS-485

This example can be used as a starting point for developers building applications with NORVI controllers.

## Product Used

Product: NORVI IIOT-AE04-I (ESP32-WROOM-32, microSD, DS3231 RTC, 6 digital inputs, 6 × 4–20 mA analog inputs, 2 transistor outputs, RS-485, OLED display)
Platform: Arduino IDE / PlatformIO (ESP32)

[https://norvi.io](https://norvi.io)

## Purpose of This Example

The example demonstrates how to:

- Initialize the SSD1306 OLED display over I2C (address 0x3C, SDA = GPIO 16, SCL = GPIO 17)
- Initialize the two ADS1115 ADCs (I2C addresses 0x48 and 0x49) and read the analog inputs
- Read the DS3231 RTC (I2C address 0x68) and print the date and time
- Mount the microSD card (SPI, CS = GPIO 5) and print the card type and size
- Read the 6 digital inputs (GPIO HIGH = input OFF, GPIO LOW = input ON)
- Read the front-panel button analog value on GPIO 32
- Drive the 2 transistor outputs (OUTPUT 1 = GPIO 26, OUTPUT 2 = GPIO 27)
- Transmit text over RS-485 (RX = GPIO 13, TX = GPIO 2, flow control = GPIO 4)

Naming used in the sketch and on the Serial Monitor:

- INPUT 1 to INPUT 6 are the six digital inputs (GPIO 39, 34, 35, 21, 22, 15), printed as six digits on one line
- OUTPUT 1 and OUTPUT 2 are Transistor Output 0.0 (T0.0) and Transistor Output 0.1 (T0.1) in the datasheet
- The six analog inputs A0 to A5 appear on the Serial Monitor in this order: AIN1, AIN2, AIN3, AIN4 (first block), then AIN4, AIN5 (second block).
- In the second block (ADC at 0x49), the first two readings (AIN4 and AIN5) are Analog Input 4 and Analog Input 5 (A4 and A5); the last two readings (AIN6 and AIN7) are channels 2 and 3 of that ADC, which are not   analog inputs in the datasheet

The program runs the following once at start-up, in this order:

- RS-485 UART (9600 baud) and flow control pin
- OLED display
- ADS1115 analog converters (0x48 and 0x49)
- RTC (5 readings, one per second)
- microSD card

The program then continuously:

- Prints the state of INPUT 1 to INPUT 6 (0 or 1) on one line
- Prints the front-panel button analog value
- Prints the raw ADC readings of the two ADS1115 converters
- Switches OUTPUT 1 ON and OUTPUT 2 OFF for 500 ms, then OUTPUT 1 OFF and OUTPUT 2 ON for 500 ms, then both outputs OFF for 500 ms
- Sends `Hello RS-485` over RS-485

All results are shown on the Serial Monitor.

Follow the steps below to run the example:

### 1. Hardware Connections

- Power the controller with 24 V DC.
- Connect the mini USB cable to your computer.
- Insert a microSD card (optional, for the SD test).
- Connect digital input signals (18–32 V DC, sink or source) to INPUT 1 to INPUT 6.
- Connect 4–20 mA signals to the 6 analog inputs.
- Connect a multimeter to the transistor outputs (positive probe on the +24 V pin, negative probe on each transistor output pin).
- For the RS-485 test, connect a USB-to-RS-485 converter to the RS-485 A and B terminals and plug it into your computer.
- Ensure signals are within the supported input range.

### 2. Configure the Program

No additional user configuration is required for this example before upload.

### 3. Upload the Program

- Open the example program in Arduino IDE / PlatformIO
- Select the board **ESP32 Dev Module** and the correct port
- Upload the program to the NORVI controller

### 4. Observe the Serial Monitor

Open the Serial Monitor at **115200 baud**.

When the program runs successfully:

- The OLED display and both ADS1115 converters initialize
- The RTC date and time are printed five times
- The SD card is mounted and its type and size are printed
- The digital input states are printed continuously
- The front-panel button value is printed continuously
- The raw analog readings are printed continuously
- The outputs switch ON and OFF alternately
- `Hello RS-485` is sent continuously over RS-485

Example Output:

```
Hello
2026/11/11 Wednesday10:15:32
2026/11/11 Wednesday10:15:33
2026/11/11 Wednesday10:15:34
2026/11/11 Wednesday10:15:35
2026/11/11 Wednesday10:15:36
Card Mount: success
Card Type: SDHC
Card Size: 7580MB
111111

Push button  0

-----------------------------------------------------------
AIN1: 0
AIN2: 0
AIN3: 0
AIN4: 0
-----------------------------------------------------------
AIN4: 0
AIN5: 0
AIN6: 0
AIN7: 0
```

(Sample values only. The six digits show INPUT 1–6: 1 = OFF, 0 = ON. The analog values are raw ADC readings. If no card is inserted, `NO SD card` is printed instead of the card details.)

### How to Validate the Example

To verify the example works correctly:

1. Confirm the OLED display turns on and neither the `SSD1306 allocation failed` nor the `Failed to initialize ADS 1 .` message appears
2. Confirm the RTC prints a valid date and time
3. Confirm the SD card mounts (`Card Mount: success`) and the card type and size are printed
4. Apply a valid signal (18–32 V DC) to each digital input one by one and observe the printed value change from 1 to 0, with the input side LED indicator glowing
5. Press each front-panel button and confirm the button value changes
6. Apply a current between 4 mA and 20 mA to each analog input and confirm the matching raw reading changes (A0 to A3 are AIN1 to AIN4 in the first block; A4 and A5 are the first two readings of the second block)
7. Observe the two outputs switching alternately, then both OFF, with the output side LED indicators following the same pattern
8. Check the transistor outputs with a multimeter in voltage mode: keep the positive probe on the +24 V pin and touch the negative probe to each transistor output pin. The multimeter shows 24 V DC whenever the transistor is ON
9. Connect a USB-to-RS-485 converter to the RS-485 A and B terminals, open its COM port in a Serial Monitor at 9600 baud and confirm `Hello RS-485` is received

### Device Preparation / Configuration

Before running the example ensure:

- The controller is powered correctly
- Required signals are connected
- Any required configuration is completed

## Required Libraries

Install the following libraries before compiling.

- SPI
- Wire
- Adafruit_GFX
- Adafruit_SSD1306
- Adafruit_ADS1X15
- Ethernet (provides `EthernetUdp.h`, which the sketch includes but does not use)
- FS
- SD
- RTClib

Installation:

1. Open Arduino IDE
2. Go to Library Manager
3. Search and install the required libraries (SPI, Wire, FS and SD are included with the ESP32 core)

## Limitations

- This example is provided for demonstration purposes
- The analog readings are raw ADC counts; the example does not convert them to mA
- The label `AIN4` is printed twice: once for A3 of the first ADC and once for A4 (channel 0) of the second ADC
- The last two readings of the second block (AIN6 and AIN7) are not analog inputs in the datasheet
- The RTC is set to the compile time if it has lost power
- If the RTC is not found, `Couldn't find RTC` is printed and the program continues
- The RTC date and time are printed without zero padding and without a space between the day name and the hour
- The OLED is initialized but no custom content is drawn in this example (only the library's default splash screen is shown)
- If the OLED or either ADS1115 is not detected, the program stops at start-up; the same message, `Failed to initialize ADS 1 .`, is printed for either ADC
- The microSD card type is read before the card is mounted, so the printed card type may show `Unknown`
- The RS-485 flow control pin stays HIGH (transmit mode), so the example only sends data and does not read received data
- The sketch includes `EthernetUdp.h`, but Ethernet is not used in this example

## Safety Notes

- Do not exceed the rated input voltage (digital inputs 32 V DC maximum, analog inputs 38 V DC maximum)
- Do not exceed the transistor output rating (100 mA, 40 V DC maximum)
- Ensure proper grounding
- Disconnect power before wiring
- Incorrect wiring may damage the controller

Date: 08/12/2026  
Verified By: Kaveesha

## Support

Documentation: [https://norvi.io/docs](https://norvi.io/docs)

User guide: https://norvi.io/docs/norvi-iiot-ae04-i-user-guide/ 

For additional support or inquiries, contact the NORVI support team ([support@norvi.io](mailto:support@norvi.io)).

Datasheet : https://norvi.io/docs/norvi-iiot-ae04-i-datasheet/ 

## License

This example is provided for development and educational purposes.
