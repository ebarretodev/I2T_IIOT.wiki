Let's start the entire configuration of this project.
***
### 1st - Install softwares:
* Factory IO Software ([download here](https://factoryio.com/))
* MX OPC Server Software ([download here](https://drive.google.com/file/d/1L89hkdxP30DeIMuyPXApawWJDB_cDXv4/view))
* GX Works3 ([download here](https://drive.google.com/file/d/1Ch5GCeDdleWU5QKHAnaSFYiNVVAXa22H/view))
* GT Designer3 ([download here](https://drive.google.com/file/d/1BDXwlxjkihhd_O7N39gQQbnHDnQgTsnj/view))
***
### 2nd - Copy this project:
From Github Repository copy to your computer the entire folder _SourceCode_ ([link](https://github.com/ebarretodev/I2T_IIOT/tree/add-license-1/SourceCode))
***
### 3rd - Configure MX OPC previous:
Open the **MX OPC Server Configuration Tool** after installing and go to menu _File>Open_ and select the file on folder **SourceCode/MX OPX Config File/MXConfigurator.mdb** to load the application. Verify if the application is on **RUN MODE**.
***
### 4th - Simulating Industry Floor on PC
1. Before openning the **Factory IO Software**, copy the file on folder **SourceCode/Factory_IO_Scenes/I2T Hackathon v3.factoryio** to folder on PC **C:\Users\ebarreto\Documents\Factory IO\My Scenes**.
2. Then open the software **Factory IO** and go to _Open>My Scenes>I2T Hackathon v3_.
3. Click on **Run button**.
***
### 5th - Writing PLC and HIM:
Open **software GX Works3**, load the application from file **SourceCode/PLC_Ladder_Logic/LadderLogic.gx3** and write to PLC **FX5** 

If is your first time follow this steps:
1. Open the project on menu _Project>Open_
2. Set the connection with PLC on menu _Online>Current Connection Destination..._ 
3. Write the project on menu _Online>Write to PLC..._
4. Click on button **Parameter+Program** and then button **Execute**
***
### 6th - Writing PLC and HIM:
Open **software GT Designer3**, load the application from file **SourceCode/HIM Sample _ not required/Simple Time Quality Variable.GTX** and write to HIM **GT25**
If is your first time follow this steps:
1. Open the project on menu _Project>Open_
2. Set the connection with PLC on menu _Online>Current Connection Destination..._ 
3. Write the project on menu _Online>Write to PLC..._
4. Click on button **Parameter+Program** and then button **Execute**
***
***
### 7th - Setup of RPI(Part 1 - Streams MQTT Gateway):
First of all we need to setup the Streams MQTT Gateway. For that has a link for usefull setup that is possible to follow ([tutorial here](https://github.com/iot2tangle/Streams-mqtt-gateway)).
A resume to check:
1. Setup RPI with commands on terminal:

`sudo apt install build-essential`

`sudo apt install pkg-config`

`sudo apt install libssl-dev`

`sudo apt install cmake`

`sudo apt update`

2. Configure a MQTT Broker, on terminal use the following commands: 

`sudo apt install mosquitto`

#If you don't want to set authentication for users run:

`mosquitto`

3. Download the Repository:

`git clone https://github.com/iot2tangle/streams-mqtt-gateway.git`

#Configure the streams-gateway as yours needs, check the [link](https://github.com/iot2tangle/Streams-mqtt-gateway) for how to do it:

`nano config.json`

For this project was setup the **config.json**:

`{`

    `"whitelisted_device_ids": [`

        `"MACHINE_OEE",`

        `"DEVICE_ID_2"`

    `],`

    `"username": "",`

    `"password": "",`

    `"broker_ip": "localhost",`

    `"broker_port": 1883,`

    `"topic": "iot2tangle",`

    `"node": "https://nodes.iota.cafe:443",`

    `"mwm": 14,`

    `"local_pow": false`

`}`


4. Run the Gateway:

`cargo run --release`

5. Copy the channel:
After runnig the last command on terminal it will outputted something like this:

`Starting....`

`Channel root: "47d504e1a825e142dd899dda81ff787c7cfad3b83977feec3545eaef4315c8a50000000000000000:fd93e57d937910f429cdd211" `

Copy this _**Channel root**_ and insert on site [https://explorer.iot2tangle.io/](https://explorer.iot2tangle.io/) to check the data was sended to Tangle.
***
### 8th - Setup of RPI(Part 2 - Terminal Application):
Copy the entire folder **SourceCode/RaspberryPI/** to your **/home/pi** directory on RPI and run from terminal the following commands:

`cd /home/pi/RaspberryPI/`

`python3 main.py`
***
### 9th - Enjoy!! 
### The End :)

