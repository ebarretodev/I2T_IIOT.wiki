To make easily to send data was selected a MQTT Gateway for IOTA Streams, here is the explanation code:

### Class to send data
On folder [bin.mqttconn](https://github.com/ebarretodev/I2T_IIOT/blob/add-license-1/SourceCode/RaspberryPI/bin/mqttconn.py) was create a class to easily performe connections on MQTT.

`  
import paho.mqtt.client as mqtt

class MQTT_IOTA_STREAMS():

    def __init__(self, name, IP_address, Port=1883):

        self.client = mqtt.Client(name)

        self.IP_address = IP_address

        self.Port = Port


    def PublishMessage(self, topic, payload):

        self.client.connect(self.IP_address, self.Port)

        self.client.publish(topic, payload)

        self.client.disconnect()


if __name__ == '__main__':

    ConTest = MQTT_IOTA_STREAMS('RaspberryS4B', 'localhost')

    ConTest.PublishMessage('teste', 'hello1')`


### Importing classes
On [main.py](https://github.com/ebarretodev/I2T_IIOT/blob/add-license-1/SourceCode/RaspberryPI/main.py) is possible to understand how to use class
On line 47 and 48 from code was imported the librarys MQTT_IOTA_STREAM and json to send correct format.

`from bin.mqttconn import MQTT_IOTA_STREAMS

import json`

### Formatting data to send
Yet on [main.py](https://github.com/ebarretodev/I2T_IIOT/blob/add-license-1/SourceCode/RaspberryPI/main.py), between lines 141 and 153 is the code to send data correct to Tangle:

`#EDITED TO IOTA STREAMS MQTT GATEWAY FORMAT

            self.TangleConn.PublishMessage('Machine Data', msg2)

            msg3 = {"iot2tangle":[

                        {"sensor":"OEE", "data":[{"Indicator":"{:.3f}".format(self.Robot.OEE)}]},

                        {"sensor":"Availability", "data":[{"Indicator":"{:.3f}".format(self.Robot.Availability)}]},

                        {"sensor":"Performance", "data":[{"Indicator":"{:.3f}".format(self.Robot.Performance)}]},

                        {"sensor":"Quality", "data":[{"Indicator":"{:.3f}".format(self.Robot.Quality)}]},

                        {"sensor":"ProductionNo", "data":[{"Total":"{}".format(LastData[1][1])}]},

                        {"sensor":"TimetoProduce", "data":[{"seconds":"{}".format(LastData[1][3])}]},

                        {"sensor":"Status", "data":[{"Ended?":"{}".format(LastData[1][4])}]},

                        {"sensor":"Quality", "data":[{"Good?":"{}".format(LastData[1][5])}]}],

                        "device":"MACHINE_OEE","timestamp":"{}".format(time.time())}

            self.TangleConn.PublishMessage('iot2tangle', json.dumps(msg3))`

Only this code was used to setup a connection between RPI and Tangle.

### Conclusion

Using the [I2T MQTT Gateway](https://github.com/iot2tangle/Streams-mqtt-gateway) was the easily way to connect a PLC or others equipments from Industry Floor to Cloud, on this case Tangle. 
