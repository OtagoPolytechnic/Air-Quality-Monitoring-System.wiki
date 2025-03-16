Below is instructions on how to use the LilyGo TTN module example code:

# Updated!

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
