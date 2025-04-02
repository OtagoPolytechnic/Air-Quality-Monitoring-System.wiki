Here we list the technologies used and justify why we chose to use them.

# LoRa Board
Our project uses LoRaWAN technology to communicate with TheThingsNetwork and our API service. To do this, a device that has LoRa capabilities is needed to send and receive data for LoRa-based communication.

The previous CO2 team used a LoRa Radio Node TB:IOTMCU which is a more compact, single-purpose board designed for LoRaWAN. However, at the end of their term, they concluded that using a TTGO LoRa32 board would be better for the project as it is a more feature-rich, versatile board with an ESP32, OLED display, WiFi capabilities, and is easy for debugging and data visualization.

We've been using the LilyGo TTGO LoRa32 T3 V2_1.6.1 923mHz model (TTGO161 for short) as these were the models provided for us based on the research done by the previous team. We've found that these TTGO boards have a lot of online resources and support available, making it easier for us to work with.

However, the TTGO161 model is quite expensive and not commonly used compared to other TTGO boards. With this in mind, we researched models that were cheaper, just as effective, well documented, compatible with other technologies used, and easy to plug-n-play when substituting the TTGO161. We decided on the TTGO T-Display as it meets that criteria and is commonly used/available in many open-source software.

We'd like to use the TTGO T-Display, but may have to revert back to using the TB:IOTMCU Radio Nodes as they're even cheaper, despite the limited functionality.

# CO2 Sensor
