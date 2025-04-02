# Table of Contents
* [Naming Conventions](#naming-conventions)
* [Updated LilyGo Instructions](#connect-lilyGo-to-theThingsNetwork)
  * [Prerequisites](#prerequisites)
  * [Step 1](#step-1-:-ide-setup)
  * [Step 2](#step-2:-ttn-device-setup)
  * [Step 3](#step-3:-code)

* [Deprecated Work](#deprecated)

# Naming Co2 sensors in The Things Network
When naming Co2 sensors keep the names consistent between the webapp (devices api) and The Things Network

If there is a change to the webpage make sure you update The Things Network to reflect those chages

### Naming Conventions
1. Click on the end device you want to change
2. Click on settings
3. Edit the end device name

![](https://github.com/user-attachments/assets/aa1ba0b2-ec8b-4852-81ff-d2a50937610b)

4. Click Save changes button


# Connect LilyGo to TheThingsNetwork

The instructions below are steps on how to set up a LilyGo module and connecting it to TTN.

## Prerequisites

You need to sign in to TTN using the IOT account.

If not already outlined in documentation, find the CS, DIO/IRQ (interrupt pin), RST, and a to be used as additional interrupt OR a GPIO pin. 

Google your board model + "pin out" to ensure you've got the right ones.

## Instructions

### Step 1: IDE Setup
In ArduinoIDE, you must install RadioLib, MHZ19 (all caps), and esp32 libraries.

Then, Open File -> Preferences, then click the icon next to the "Additional Boards Manager URLs" section and paste the following: 

```https://espressif.github.io/arduino-esp32/package_esp32_index.json```

<div align="center">
<img src="https://github.com/user-attachments/assets/1a4baff0-88b4-42dc-aa5c-4465f3f73dc6" />

<img src="https://github.com/user-attachments/assets/d2f2cc42-d5c3-4816-bf24-4d6654b978e1" width="500"/>
</div>

Click Tools -> Board Revision -> Select your board model

> For the V1.6.1 model:
![image](https://github.com/user-attachments/assets/e4e7e1e5-8b16-4823-a26b-ac2db777f638)

### Step 2: TTN Device Setup

If you haven't already register your Lora module on The Things Network on your own account using this tutorial starting at "[Onboarding to The Things Stack](https://www.thethingsindustries.com/docs/hardware/devices/models/lilygo-lora32/)" Note: We are using Frequency plan ```Australia 915-928 MHz, FSB 2 (used by TTN)``` and ```Regional Parameter revision B```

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
