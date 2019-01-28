# Smart Object Computer
Computers are embedded into everyday objects, so that they are not obviously recognizable as computers. They enhance the functionality of the object without needing direct operation. This addresses the IoT design principles Embedding and Invisibility. 
When the object is connected to IT systems, new IoT services can evolve. 

# IoT Architecture
Internet of Things (IoT) consists of networks of sensors, actuators, and smart objects, categories like:
* Internet-connected wearables
* Low power embedded systems
* RFID enabled tracking
* Use of mobile phones to interact with the real world (e.g. sensing)
* Devices that connect via Bluetooth-enabled mobile phones to the Internet

![](https://user-images.githubusercontent.com/43636799/51439013-a5a11880-1cb4-11e9-85d6-85f43d81f0e3.JPG)
Fremantle (2015). A Reference Architecture for the Internet of Things. [Source](https://www.researchgate.net/publication/308647314_A_Reference_Architecture_for_the_Internet_of_Things)

Our prototype application runs on a Raspberry Pi that will communicate both locally, from the NFC reader and to the LED nametags via USB, and via internet/intranet with the company contacts database and email server. 

# IoT Communication
Common communication standards include:
![](https://user-images.githubusercontent.com/43636799/51627066-502d6b80-1f41-11e9-9a7e-b6fae7528b9f.png)
[Source](https://www.researchgate.net/figure/Use-of-various-protocols-in-IoT-communication-layers_fig5_315456657)

![](https://user-images.githubusercontent.com/43637271/51801749-152d7f80-2242-11e9-9aa6-4e4cb04bfe83.png)
According to Fleisch's architecture model, the **physical thing** is the table, the **sensors and actuators** are our NFC readers, name tags and seating plan, the **connectivity** is the NFC, USB and ethernet link between the devices. **Analytics** is not yet covered by our prototype other then the simple processing of the NFC reader information and distributing that information to the seating plan, name tags and triggering the email summary which represent our **digital services**. 

When looking at the physical layers of communication between the individual components of 9to5connect,
the choice for the method of the table reading information from the badge was between WIFI, Bluetooth and NFC. 
For our use case we only need those two components to communicate within a few centimeters and the badges only work as passive communicators, therefore we selected Near Field Communication for our prototype. 
The NFC reader of the table, and the LED nametags are both communicating with the Raspberry Pi via USB.

The application will then use IP and TCP for the communication with the company contacts database and email server which is then accessible for the users via HTTPS. 

# Prototype walkthrough
The badge containing an NFC tag is read by the NFC reader in the smart table. The information is then processed by the 9to5connect application in the computing unit of the table, in the prototype version this is a Raspberry Pi, and the result is displayed on top of the table and in the seating plan and, after the meeting, sent via email to the meeting participants using the tables ethernet connection. 
![](https://user-images.githubusercontent.com/43636799/51532988-e8dcc200-1e41-11e9-9c22-ab84d79ba2b5.jpg)