# Table of Contents
* [Naming Conventions](#naming-conventions)
* [Updated LilyGo Instructions](#connect-lilyGo-to-theThingsNetwork)
  * [Step 1](#step-1)
  * [Step 2](#step-2)
  * [Step 3](#step-3)
  * [Step 4](#step-4)
  * [Step 5](#step-5)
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

Your board must be Lora32 T3 v1.6.1.

## IDE Setup

### Step 1  
In ArduinoIDE, you must install RadioLib, MHZ19 (all caps), and esp32 libraries.

### Step 2  
Then, Open File -> Preferences, then click the icon next to the "Additional Boards Manager URLs" section and paste the following: 

```https://espressif.github.io/arduino-esp32/package_esp32_index.json```

<div align="center">
<img src="https://github.com/user-attachments/assets/1a4baff0-88b4-42dc-aa5c-4465f3f73dc6" />

<img src="https://github.com/user-attachments/assets/d2f2cc42-d5c3-4816-bf24-4d6654b978e1" width="500"/>
</div>


### Step 3
Click Tools -> Board Revision -> Select your TTGO LoRa32 V2.1 (1.6.1)

![image](https://github.com/user-attachments/assets/e4e7e1e5-8b16-4823-a26b-ac2db777f638)

### Step 4

If you haven't already register your Lora module on The Things Network on your own account using this tutorial starting at "[Onboarding to The Things Stack](https://www.thethingsindustries.com/docs/hardware/devices/models/lilygo-lora32/)" Note: We are using Frequency plan ```Australia 915-928 MHz, FSB 2 (used by TTN)``` and ```Regional Parameter revision A```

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

### Step 5

Open Examples -> RadioLib -> LoRaWAN -> LoRaWAN_Reference, and open the config.h tab.

Edit the TTN keys and region info (Lines 24-42, subBand = 2). To get your keys, select the device -> Device Overview, and scroll to the "Activation Information". Copy your JoinEUI and DevEUI as is into the corresponding variable. For DevEUI, put ```0x``` in front of the value.

For AppKey and NwkKey, click the eye icon, then the </> icon, and then copy and paste into corresponding variable.

Then, update the line near the top declaring the radio variable with the following:
```
SX1276 radio = new Module(18, 26, 23, 33);
```


Back in the LORAWAN_Reference ino file, replace all the code with the following:

```C++
#include "config.h"

// include the library
#include <RadioLib.h>
#include <Preferences.h>
Preferences store;

void setup() {
  Serial.begin(921600);
  while (!Serial)
    ;           // Wait for serial to be initialised
  delay(5000);  // Give time to switch to the serial monitor
  Serial.println(F("\nSetup"));

  int16_t state = 0;  // return value for calls to RadioLib

  Serial.println(F("Initialise the radio"));
  state = radio.begin();
  debug(state != RADIOLIB_ERR_NONE, F("Initialise radio failed"), state, true);

  // Override the default join rate
  uint8_t joinDR = 4;

  // Setup the OTAA session information
  node.beginOTAA(joinEUI, devEUI, nwkKey, appKey);

  Serial.println(F("Join ('login') the LoRaWAN Network"));
  // ##### setup the flash storage
  store.begin("radiolib");
  // ##### if we have previously saved nonces, restore them and try to restore session as well
  if (store.isKey("nonces")) {
    uint8_t buffer[RADIOLIB_LORAWAN_NONCES_BUF_SIZE];                    // create somewhere to store nonces
    store.getBytes("nonces", buffer, RADIOLIB_LORAWAN_NONCES_BUF_SIZE);  // get them from the store
    state = node.setBufferNonces(buffer);                                // send them to LoRaWAN
    debug(state != RADIOLIB_ERR_NONE, F("Restoring nonces buffer failed"), state, false);

    // recall session from RTC deep-sleep preserved variable
    state = node.setBufferSession(LWsession);  // send them to LoRaWAN stack

    // if we have booted more than once we should have a session to restore, so report any failure
    // otherwise no point saying there's been a failure when it was bound to fail with an empty LWsession var.
    debug((state != RADIOLIB_ERR_NONE), F("Restoring session buffer failed"), state, false);

    // if Nonces and Session restored successfully, activation is just a formality
    // moreover, Nonces didn't change so no need to re-save them
    if (state == RADIOLIB_ERR_NONE) {
      Serial.println(F("Successfully restored session - now activating"));
      state = node.activateOTAA();
      debug((state != RADIOLIB_LORAWAN_SESSION_RESTORED), F("Failed to activate restored session"), state, true);

      // ##### close the store before returning
      store.end();
    }
  } else {  // store has no key "nonces"
    Serial.println(F("No Nonces saved - starting fresh."));
  }


  // if we got here, there was no session to restore, so start trying to join
  uint32_t sleepForSeconds = 10 * 1000;
  state = RADIOLIB_ERR_NETWORK_NOT_JOINED;

  while (state != RADIOLIB_LORAWAN_NEW_SESSION) {

    Serial.println(F("Join ('login') to the LoRaWAN Network"));

    state = node.activateOTAA();

    // ##### save the join counters (nonces) to permanent store
    Serial.println(F("Saving nonces to flash"));
    uint8_t buffer[RADIOLIB_LORAWAN_NONCES_BUF_SIZE];                    // create somewhere to store nonces
    uint8_t *persist = node.getBufferNonces();                           // get pointer to nonces
    memcpy(buffer, persist, RADIOLIB_LORAWAN_NONCES_BUF_SIZE);           // copy in to buffer
    store.putBytes("nonces", buffer, RADIOLIB_LORAWAN_NONCES_BUF_SIZE);  // send them to the store

    // we'll save the session after an uplink

    if (state != RADIOLIB_LORAWAN_NEW_SESSION) {
      Serial.print(F("Join failed: "));
      Serial.println(state);

      // how long to wait before join attempts. This is an interim solution pending
      // implementation of TS001 LoRaWAN Specification section #7 - this doc applies to v1.0.4 & v1.1
      // it sleeps for longer & longer durations to give time for any gateway issues to resolve
      // or whatever is interfering with the device <-> gateway airwaves.
      // uint32_t sleepForSeconds = min((bootCountSinceUnsuccessfulJoin++ + 1UL) * 60UL, 3UL * 60UL);
      Serial.print(F("Boots since unsuccessful join: "));
      // Serial.println(bootCountSinceUnsuccessfulJoin);
      Serial.print(F("Retrying join in "));
      Serial.print(sleepForSeconds);
      Serial.println(F(" seconds"));

      delay(sleepForSeconds);

      // gotoSleep(sleepForSeconds);
    }
  }

  // Print the DevAddr
  Serial.print("[LoRaWAN] DevAddr: ");
  Serial.println((unsigned long)node.getDevAddr(), HEX);

  // Enable the ADR algorithm (on by default which is preferable)
  node.setADR(true);

  // Set a datarate to start off with
  node.setDatarate(5);

  // Manages uplink intervals to the TTN Fair Use Policy
  node.setDutyCycle(true, 1250);

  // Enable the dwell time limits - 400ms is the limit for the US
  node.setDwellTime(true, 400);

  Serial.println(F("Ready!\n"));
}


void loop() {
  int16_t state = RADIOLIB_ERR_NONE;

  // set battery fill level - the LoRaWAN network server
  // may periodically request this information
  // 0 = external power source
  // 1 = lowest (empty battery)
  // 254 = highest (full battery)
  // 255 = unable to measure
  uint8_t battLevel = 146;
  node.setDeviceStatus(battLevel);

  // This is the place to gather the sensor inputs
  // Instead of reading any real sensor, we just generate some random numbers as example
  uint8_t value1 = radio.random(100);
  uint16_t value2 = radio.random(2000);

  // Build payload byte array
  uint8_t uplinkPayload[3];
  uplinkPayload[0] = value1;
  uplinkPayload[1] = highByte(value2);  // See notes for high/lowByte functions
  uplinkPayload[2] = lowByte(value2);

  uint8_t downlinkPayload[10];  // Make sure this fits your plans!
  size_t downlinkSize;          // To hold the actual payload size received

  // you can also retrieve additional information about an uplink or
  // downlink by passing a reference to LoRaWANEvent_t structure
  LoRaWANEvent_t uplinkDetails;
  LoRaWANEvent_t downlinkDetails;

  uint8_t fPort = 10;

  // Retrieve the last uplink frame counter
  uint32_t fCntUp = node.getFCntUp();

  // Send a confirmed uplink on the second uplink
  // and also request the LinkCheck and DeviceTime MAC commands
  Serial.println(F("Sending uplink"));
  if (fCntUp == 1) {
    Serial.println(F("and requesting LinkCheck and DeviceTime"));
    node.sendMacCommandReq(RADIOLIB_LORAWAN_MAC_LINK_CHECK);
    node.sendMacCommandReq(RADIOLIB_LORAWAN_MAC_DEVICE_TIME);
    state = node.sendReceive(uplinkPayload, sizeof(uplinkPayload), fPort, downlinkPayload, &downlinkSize, true, &uplinkDetails, &downlinkDetails);
  } else {
    state = node.sendReceive(uplinkPayload, sizeof(uplinkPayload), fPort, downlinkPayload, &downlinkSize, false, &uplinkDetails, &downlinkDetails);
  }
  debug(state < RADIOLIB_ERR_NONE, F("Error in sendReceive"), state, false);

  // Check if a downlink was received
  // (state 0 = no downlink, state 1/2 = downlink in window Rx1/Rx2)
  if (state > 0) {
    Serial.println(F("Received a downlink"));
    // Did we get a downlink with data for us
    if (downlinkSize > 0) {
      Serial.println(F("Downlink data: "));
      arrayDump(downlinkPayload, downlinkSize);
    } else {
      Serial.println(F("<MAC commands only>"));
    }

    // print RSSI (Received Signal Strength Indicator)
    Serial.print(F("[LoRaWAN] RSSI:\t\t"));
    Serial.print(radio.getRSSI());
    Serial.println(F(" dBm"));

    // print SNR (Signal-to-Noise Ratio)
    Serial.print(F("[LoRaWAN] SNR:\t\t"));
    Serial.print(radio.getSNR());
    Serial.println(F(" dB"));

    // print extra information about the event
    Serial.println(F("[LoRaWAN] Event information:"));
    Serial.print(F("[LoRaWAN] Confirmed:\t"));
    Serial.println(downlinkDetails.confirmed);
    Serial.print(F("[LoRaWAN] Confirming:\t"));
    Serial.println(downlinkDetails.confirming);
    Serial.print(F("[LoRaWAN] Datarate:\t"));
    Serial.println(downlinkDetails.datarate);
    Serial.print(F("[LoRaWAN] Frequency:\t"));
    Serial.print(downlinkDetails.freq, 3);
    Serial.println(F(" MHz"));
    Serial.print(F("[LoRaWAN] Frame count:\t"));
    Serial.println(downlinkDetails.fCnt);
    Serial.print(F("[LoRaWAN] Port:\t\t"));
    Serial.println(downlinkDetails.fPort);
    Serial.print(F("[LoRaWAN] Time-on-air: \t"));
    Serial.print(node.getLastToA());
    Serial.println(F(" ms"));
    Serial.print(F("[LoRaWAN] Rx window: \t"));
    Serial.println(state);

    uint8_t margin = 0;
    uint8_t gwCnt = 0;
    if (node.getMacLinkCheckAns(&margin, &gwCnt) == RADIOLIB_ERR_NONE) {
      Serial.print(F("[LoRaWAN] LinkCheck margin:\t"));
      Serial.println(margin);
      Serial.print(F("[LoRaWAN] LinkCheck count:\t"));
      Serial.println(gwCnt);
    }

    uint32_t networkTime = 0;
    uint8_t fracSecond = 0;
    if (node.getMacDeviceTimeAns(&networkTime, &fracSecond, true) == RADIOLIB_ERR_NONE) {
      Serial.print(F("[LoRaWAN] DeviceTime Unix:\t"));
      Serial.println(networkTime);
      Serial.print(F("[LoRaWAN] DeviceTime second:\t1/"));
      Serial.println(fracSecond);
    }

  } else {
    Serial.println(F("[LoRaWAN] No downlink received"));
  }

  // wait before sending another packet
  uint32_t minimumDelay = uplinkIntervalSeconds * 1000UL;
  uint32_t interval = node.timeUntilUplink();      // calculate minimum duty cycle delay (per FUP & law!)
  uint32_t delayMs = max(interval, minimumDelay);  // cannot send faster than duty cycle allows

  Serial.print(F("[LoRaWAN] Next uplink in "));
  Serial.print(delayMs / 1000);
  Serial.println(F(" seconds\n"));

  delay(delayMs);
}

```

### Step 6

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
