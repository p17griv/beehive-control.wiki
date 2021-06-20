## Architecture

- **Beehives:** Each beehive has an "Arduino UNO R3" board connected with a "DHT11" sensor (temperature & humidity) and with a 20kg load cell (weight) through an "HX711" amplifier. On top of the load cells there must be a surface, on top of which beehive's frames will be placed. Also, all beehives have an "ESP8266" WiFi module in order to send their data to "SINK" arduino.

- **Gateway:** "SINK" node is also an "Arduino UNO R3" board, placed somewhere in the center of the beehives, that requests and recieves beehives' sensor data through its "ESP8266" WiFi module (works as a gateway). It also has a "SIM900 GPRS/GSM" module so as to send all the collected data to the gateway server.

- **Power:** "SINK" node and all the beehives have solar panels and a solar energy managment module in order to be energy autonomous.

- **Data:** "SINK" node periodically asks beehives to send their data. Beehives send the measurements of their sensors ("tem","hum","weight") as well as their id ("id"). "SINK" node then collects all data, adds Kit's identification code ("kitId") and sends them to the gateway server.

<img src="https://github.com/p17griv/beehive-control/blob/main/imgs/architecture.png" alt="Beehive Control - Architecture" width="700"/>
