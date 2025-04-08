# Table of Contents
* [Connecting LilyGo to TheThingsNetwork](#connect-lilyGo-to-theThingsNetwork)
  * [Prerequisites](#prerequisites)
  * [Step 1: IDE Setup](#step-1-ide-setup)
  * [Step 2: TTN Setup](#step-2-ttn-device-setup)
  * [Step 3: Code](#step-3-code)
* [:construction: CO2 Software Instructions (to be added)](#-co2-software-instructions-to-be-added)
* [:construction: Adding Device to the App (to be added)](#adding-device-to-the-app-to-be-added)
* [Troubleshooting](#troubleshooting)
* [Deprecated Work](#deprecated)


1. Click on the end device you want to change
2. Click on settings
3. Edit the end device name
4. Click Save changes button


# Connect LilyGo to TheThingsNetwork

The instructions below are steps on how to set up a LilyGo module and connecting it to TTN.

## Prerequisites

**Components:**
- T3 V2_1.6.1 LilyGo board
- USB micro B cable (old android charger)
- PC with ArduinoIDE installed

You will need your own TheThingsNetwork (TTN) account for development and testing purposes. These instructions will assume you're using your own account. 

Ensure you're using the board specified in the components list. If you're using a different model, you will need to find the CS, DIO/IRQ (interrupt pin), RST, and a to be used as additional interrupt OR a GPIO pin. Google your board model + "pin out" to ensure you've got the right ones.

## Instructions

### Step 1: IDE Setup

In the ArduinoIDE, click the **second icon in the left-hand menu** (Boards Manager) or select **Tools -> Board: -> Boards Manager…**, then search **esp32** in the search field, select the latest releases and click install.

![image](https://github.com/user-attachments/assets/a5dac74a-46bf-4fcb-8bae-97d6fe66ac76)
<hr/>

Then, Open **File -> Preferences**, then click the icon next to the **"Additional Boards Manager URLs"** section and paste the following: 

`https://espressif.github.io/arduino-esp32/package_esp32_index.json`

<div align="center">
<img src="https://github.com/user-attachments/assets/1a4baff0-88b4-42dc-aa5c-4465f3f73dc6" />

<img src="https://github.com/user-attachments/assets/d2f2cc42-d5c3-4816-bf24-4d6654b978e1" width="500"/>
</div>

<hr/>

Click **Tools -> Board Revision -> Select your board model**

> For the V1.6.1 model:

![image](https://github.com/user-attachments/assets/e4e7e1e5-8b16-4823-a26b-ac2db777f638)

<hr/>

Connect the board to your computer with a micro USB cable.

Click the **Select Board drop down** (or go to the tools menu) and select the right COM port and board

### Step 2: TTN Device Setup

Ensure you're logged in to _your personal TTN account_.

First, make 
If you haven't already registered your Lora module on The Things Network on your own account using this tutorial starting at "[Onboarding to The Things Stack](https://www.thethingsindustries.com/docs/hardware/devices/models/lilygo-lora32/)" Note: We are using Frequency plan ```Australia 915-928 MHz, FSB 2 (used by TTN)``` and ```Regional Parameter revision B```

On your TTN cloud console head to Payload formatters, Use custom Javascript formatter
Copy and paste this in:

```C++
function decodeUplink(input) {
    var value1 = input.bytes[0];
    var value2 = (input.bytes[1] << 8) | input.bytes[2];
    return {
        data: {
            value1: value1,
            value2: value2
        }
    };
}
```


![payloadTTN](https://github.com/user-attachments/assets/ae6c9883-6274-440d-9b90-2635876638dd)
![image](https://github.com/user-attachments/assets/5d0e133a-e930-4555-b563-e4a947ef0244)

Don't forget to press "Save"!!

### Step 3: Code

Now you need to get the code!

Create a new sketch. Then navigate [here](https://github.com/OtagoPolytechnic/third-year-studio-2024-fresh-air/blob/liz-lilygo-work/hardware/Connect_TTN_OTAA/Connect_TTN_OTAA.ino) and copy the code into your sketch.

Save your sketch (name it something descriptive that you'll remember!) and create a new file in the sketch folder called `config.h`.

Open that file in your Arduino IDE (make sure your .ino file is also open) and navigate [here](https://github.com/OtagoPolytechnic/third-year-studio-2024-fresh-air/blob/liz-lilygo-work/hardware/Connect_TTN_OTAA/config.h), and copy the code into your config file.

Edit the TTN keys (Lines 15-25). To get your keys, go into your new device's TTN page -> Device Overview tab, and scroll to the "Activation Information". Copy your JoinEUI and DevEUI as is into the corresponding variable. For DevEUI, keep the `0x` in front of the value.

For AppKey and NwkKey, click the eye icon, then the </> icon, and then copy and paste into corresponding variable.

Then, update the line near the top where the radio variable is declared and input your board's CS, IRQ/DIO, RST, and GPIO pins in that order:
```
# Example for T3 V2.1.6.1 model
SX1276 radio = new Module(18, 26, 23, 33);
```

### Upload the code

Upload code to your module. Then, open your Serial Monitor and navigate to the Live Data tab in TTN. You should see it fail to join at first and succeed on the next try.

<hr/>

# 🚧 CO2 Software Instructions (to be added)

<hr/>

# 🚧 Adding Device to the App (to be added)

# Deprecated

Below is instructions on how to use the LilyGo TTN module example code:

If you haven't already register your Lora module on The Things Network on your own account using this tutorial starting at "[Onboarding to The Things Stack](https://www.thethingsindustries.com/docs/hardware/devices/models/lilygo-lora32/)" Note: We are using Frequency plan ``Australia 915-928 MHz, FSB 2 (used by TTN)`` and ``Regional Parameter revision A``

### Step 1:
Clone repo and select branch lilygo-test-code, open the folder LilyGo-persistence.

### Step 2:
There should be 2 files: LilyGo-persistence.ino and config.h. Ensure you open the LilyGo-persistence.ino file in the same folder as config.h

### Step 3:
Once opened in the Arduino IDE there will be 2 tabs, ``LilyGo-persistence.ino`` and ``config.h``. In the config.h tab is where you add your device TTN credentials:
![image](https://github.com/user-attachments/assets/fb11d238-676d-4577-b4ca-4bd5145ab776)

### Step 4:
Upload the code to your LilyGo module.
On your TTN cloud console head to Payload formatters, Use custom Javascript formatter
Copy and paste this in:
``
function decodeUplink(input) {
    var value1 = input.bytes[0];
    var value2 = (input.bytes[1] << 8) | input.bytes[2];
    return {
        data: {
            value1: value1,
            value2: value2
        }
    };
}
``
![payloadTTN](https://github.com/user-attachments/assets/ae6c9883-6274-440d-9b90-2635876638dd)
![image](https://github.com/user-attachments/assets/5d0e133a-e930-4555-b563-e4a947ef0244)

# Step 5:
Head to ``Live Data`` in you TTN console and you should see your LoRa module connecting and sending 2 random numbers per uplink.

# Troubleshooting
* ``DevNonce is too small``
  * If you get this issue head to your end device settings:
![settingsTTN](https://github.com/user-attachments/assets/bfaae824-6b49-4f4c-97bb-66eec2c00571)
Then head to Join Settings, click expand and then tick the setting ``Resets join nonces``:
![joinNonce](https://github.com/user-attachments/assets/da2e9725-b617-4b6f-afb3-a220b6d3a4a3)
Hit save settings down the bottom and see if your device connects.
If your device connects you can then uncheck that setting and all should work from there.



# Old (Evedence)

### Step 1:
Select branch lilygo-test-code, find the folder LilyGo example code.

### Step 2:
There should be 2 folders within the LilyGo example code folder. Open the libraries folder and in your Arduino IDE install the 3 libraries (RadioLib, U8g2, XPowersLIB)

### Step 3: 
If you haven't already register your Lora module on The Things Network on your own account using this tutorial starting at "[Onboarding to The Things Stack](https://www.thethingsindustries.com/docs/hardware/devices/models/lilygo-lora32/)" Note: We are using Frequency plan Australia 915-928 MHz, FSB 2 (used by TTN).

Open the RadioLib_OTAA_923 folder and then the RadioLib_OTAA_923.ino file.

### Step 4:
With in code enter your unique TTN credentials to here: 
![image](https://github.com/user-attachments/assets/f7b763db-e49e-4a1f-ae4b-cea5abed8237)
I have added some comments trying my best to understand and explain certain steps. This is all you should need to change so upload the code to your LilyGo LoRa32 board.

Note: As there is large config files compiling takes quite awhile. 
Note: This example code is not the best so your device will take time before it connects to the TTN network. If you are within coverage let it fail to connect for 10 or so minuets before giving up.
