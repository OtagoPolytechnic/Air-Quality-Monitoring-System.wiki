Below is instructions on how to use the LilyGo TTN example code:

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
