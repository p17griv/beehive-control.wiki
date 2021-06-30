#### Instructions for running the demo (Linux):
1. **Setup "Beehive Control Arduino Kit":** In "[arduino](https://github.com/p17griv/beehive-control/tree/main/arduino)" directory there is a ".brd" file containing the circuit, so as to be imported to Tinkercad. There are also two ".ino" files containg the code of "SINK" node and beehive nodes. You can also add more beehive nodes, change the frequency "SINK" node requests data from the beehives, change the Kit's identification code ("kitId"), etc.
2. **Collect data from serial monitor:** 
   - Add "[Gext-tinkercad](https://github.com/riggas-ionio/smart-iot/tree/master/Gext-tinkercad)" extension at your browser. 
   - Start the simulation at Tinkercad and select the extension. 
   - Add the value of frequency at which data will be collected from the serial monitor and the post URL of the "gateway" server, in order to send the data through POST requests.
3. **Setup the "gateway" server:** The "gateway" server is a flask web server which recieves POST requests, parses the data (to get the "kidId"), and sends (publishes) data to a topic (named as the "kitId") on an [Eclipse Mosquitto MQTT Message Broker](https://mosquitto.org/).
   - Install Python3 on your server.
   - Run: `pip install -r requirements.txt` to install all the necessary packages.
   - Start the flask server with `python3 main.py`.
4. **Install Mosquitto MQTT Broker:**
   - Run:

      `sudo apt install mosquitto mosquitto-clients`
          
      `sudo service mosquitto start`
   - Configure Websockets on your Mosquitto Broker (port 9001), so as the Web App to be able to retrive data through JavaScript ([Guide](http://www.steves-internet-guide.com/mqtt-websockets/)).
5. **Setup Web App:** Install an Apache HTTP Sever in order to host the Web Application and a MySQL server.
   - Add "[beehive-control-web](https://github.com/p17griv/beehive-control/tree/main/beehive-control-web)" directory to "htdocs" or "www" directory.
   - Execute "[database-setup.sql](https://github.com/p17griv/beehive-control/blob/main/database-setup.sql)" file so as to setup application's database.
   - Change the MQTT Broker's address in "home.php" file.
6. **_Optional:_** Install the Android application on your Android mobile device using the [APK](https://github.com/p17griv/beehive-control/blob/main/BeehiveControl.apk) provided.

![Beehive Control - Data Flow](https://github.com/p17griv/beehive-control/blob/main/imgs/data-flow.png)