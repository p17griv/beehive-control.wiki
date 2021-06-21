## Architecture

- **Beehives:** Each beehive has an "[Arduino UNO R3](https://store.arduino.cc/arduino-uno-rev3)" board connected with a "[DHT11](https://create.arduino.cc/projecthub/arcaegecengiz/using-dht11-b0f365)" (or "DHT22" for better accuracy) sensor (temperature & humidity) and with a [20kg load cell](https://www.amazon.com/Geekstory-Weight-Electronic-Kitchen-Weighing/dp/B079FQNJJH) (weight) through an "HX711" amplifier. On top of the load cells there must be a surface, on top of which beehive's frames will be placed. Also, all beehives have an "[ESP8266](https://www.amazon.com/DIYmall-ESP8266-ESP-01S-Serial-Transceiver/dp/B00O34AGSU/ref=sr_1_5?crid=KMW3Y62JAHYF&dchild=1&keywords=esp8266+arduino&qid=1624208101&sprefix=ESP8266+ard%2Caps%2C349&sr=8-5)" WiFi module in order to send their data to "SINK" arduino.

- **Gateway:** "SINK" node is also an "Arduino UNO R3" board, placed somewhere in the center of the beehives, that requests and recieves beehives' sensor data through its "ESP8266" WiFi module (works as a gateway). It also has a "[SIM900 GPRS/GSM](https://www.amazon.com/SIM900-Shield-Development-Quad-Band-Module/dp/B07SW7NS3V/ref=sr_1_1?dchild=1&keywords=SIM900+arduino&qid=1624208190&sr=8-1)" module so as to send all the collected data to the gateway server.

- **Power:** "SINK" node and all the beehives have solar panels and a "[Solar Power Manager](https://store.arduino.cc/solar-power)" module in order to be energy autonomous.

- **Data:** "SINK" node periodically asks beehives to send their data. Beehives send the measurements of their sensors ("tem","hum","weight") as well as their id ("id"). "SINK" node then collects all data, adds Kit's identification code ("kitId") and sends them to the gateway server.

<img src="https://github.com/p17griv/beehive-control/blob/main/imgs/architecture.png" alt="Beehive Control - Architecture" width="700"/>

## Demo

For demonstration purposes, "Beehive Control Arduino Kit" simulated using [Tinkercad](https://www.tinkercad.com/). Due to the lack of sensors and module variety, "[TMP36](https://www.amazon.com/KOOKYE-Temperature-TMP36-Precision-Raspberry/dp/B01GH32AQU/ref=sr_1_1?dchild=1&keywords=tmp36&qid=1624209032&sr=8-1)" temperature sensors were used instead of "DHT11" and "[Force Sensing Resistors - FSRs](https://www.amazon.com/SENSING-RESISTOR-CIRCLE-1oz-22LB-FLEXIBLE/dp/B00B887CLS/ref=sr_1_1?dchild=1&keywords=force+sensor+arduino&qid=1624209309&sr=8-1)" (as to get values similar to weight) instead of the "20kg load cells". As for the communication between beehives and "SINK" node, I2C protocol were used through wired connections.

Finally, "SINK" node prints the data to its serial monitor (instead sending them through GSM). In order to collect serial monitor's data and send them to the gateway server through POST requests, "[Gext-tinkercad](https://github.com/riggas-ionio/smart-iot/tree/master/Gext-tinkercad)" browser extension was used.

More details about how it works can be found at "[Installation Guide](https://github.com/p17griv/beehive-control/wiki/Installation-Guide)" wiki page.

<img src="https://github.com/p17griv/beehive-control/blob/main/imgs/arduino-circuit.png" alt="Beehive Control Arduino Kit - Tinkercad"/>