Welcome 
![](https://pbs.twimg.com/profile_images/999219501978681344/r3804TLb_400x400.jpg)

CHAPTER -1
ABSTRACT
Automatic floor cleaner is a system that enables cleaning of the floor by the help of highly stabilized and rapidly functionalized electronic and mechanical control system. Current project work targets to use automatic floor cleaner for large floor in house-hold purposes and office floors. Thus, the cleaner is designed in such a way that it is capable of cleaning the area reducing the human effort just by starting the cleaning unit.
The dust present on the floor is scrub by the front two brushes. This dust is collected. The floor is mopped by a wet cloth in the middle of the chasey .The remaining water on the floor is wiping by the wiper present in end of the cleaning machine.
A controller is used to govern the motion of system which takes the input from sensor circuit and feeds it back to microcontroller which gives rise to the simulation of wheel in a synchronized manner. The new automatic floor cleaner will save huge cost of labor in future. The basic advantage of this product is that it will be cost effective and no human control is needed. Once put in on mode it will clean the whole room without any omission of surface.
Does thinking about vacuuming your home cause someone to stress out? Thankfully, you don’t need to drag that heavy machine around and unwind that long hose again. Robot came a long way inside the years they’ve been out. There are now some real solutions when you find yourself searching for the best robot.
Whether you want a model geared toward dust collection or pet hair, there's a unit good for you. The best part is basically that you never need to lift a finger.
What is a Robot Cleaner?
A robotic vacuum is often a small device which utilizes sensors to navigate around a floor space, cleaning as it goes. Robotic cleaning technology has existed for over twenty years, however the gadget was just brought towards the commercial market in 2003. Since then, many well-known technology companies have released their unique models, with prices getting increasingly competitive.
How Does a Cleaning Robot Work?
Most cleaning robots on the market today run on a rechargeable battery that can 3-10 hours absolutely charge, giving approximately a couple of hours of cleaning time. They are built with self-navigation systems that assist them to travel around an area, using multiple infrared sensors to stop obstacles as well as calculate the room that needs to be vacuumed.
Why We Need the Robot Cleaner
The robotic carpet cleaner’s biggest strength is its capability to clean your floors to perfection without making use of human intervention. Unlike a normal cleaning procedure which needs you to push around a mop or cloth when cleaning, a robotic cleaning only requires one to switch it on then let it vacuum automatically. Apart from the robotics technology included in this cleaner’s design, there are navigation sensors that prevent bumping onto obstacles. With a robotic vacuum, your hassle of cleaning floors manually is really a lot reduced.



Items required
Switch Auto/ Manual 
Vacuum 
Ultrasonic 
Sensors 
IR 
Sensors 
LDR 
Sensors 
Battery 
& Power 
Regulator 
Left 
Motor 
Right 
Motor 
MOTOR: 
CHIP: 
Autonomous/Manual Robotic Vacuum Cleaner 
Micro Controller 
LCD 
Display 
Real 
Time 
Clock 
Components: 
2.1 Microcontroller: Arduino Mega 2560 
The Arduino Mega is a microcontroller board based on the ATmega1280 (datasheet). It has 54 digital input/output pins (of which 14 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button. It 9 

contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started. 
Figure 2.1: Arduino Mega Front 
2.2 Motor Driving IC L239D 
A very easy and safe is to use popular L293D chip. It is a 16- pin chip. The pin configuration of a L293D along with the behaviours of motor for different input conditions is given in fig. 4. The L293D is designed to provide bidirectional drive currents of up to 600-mA at voltages from 4.5 V to 36 V. When an enable input is high, the associated drivers are enabled. Also their outputs are active and in phase with their inputs. When the enable input is low, those drivers are disabled, and their outputs are off and in the high-impedance state. With the proper data inputs, each pair of drivers forms a full-H (or bridge) reversible drive suitable for solenoid or motor applications. 
Table 2.2: Behaviours of motor for different input conditions 
Figure 2.2.1: (A) Pin configuration of L293D 
The dc motor and L293D IC has been connected according to the fig. 9. The circuit schematic as shown has been designed using Proteus 7. 
Figure 2.2.2: Screenshot of DC motor and L293D IC interfacing circuit 10 

2.3 DC Motor 
Almost every mechanical movement that we see around us is accomplished by an electric motor. Electric machines are means of converting conventional energy. Motors take electrical energy and produce mechanical energy. Electric motor is used to power hundreds of devices we use in everyday life. An example of motor used in day to day life is automobiles, food blenders and so is vacuum cleaner. 
2.4 Bluetooth (HC - 06) 
For the communication of the robot with the cell phone or a mobile we are using the Bluetooth device. The Bluetooth device (HC-06) is attached to the robot that receives the data from the mobile and also it can transmit the data. It is used for converting serial port to Bluetooth. It has two modes: Master and Slave. Bluetooth is a wireless communication protocol running at the speed of 2.4 GHz with the architecture of client-server and which is suitable for forming personal area networks. It is designed for devices such as mobile phones (low power). Bluetooth protocol uses the MAC address of the device. Bluetooth gives the connectivity between two devices using their MAC address. 
Figure 2.4: Bluetooth Module 
2.5 IR Sensor 
The sensor consists of two eyes. One eye sends the infrared light and the other eye sees the reflection of that infrared light and measures the distance which is then sent to the Arduino through analog input to perform further operations based on the distance. There are three wires coming from the sensor .i.e. Red, Black and White or it can be Red, Brown and Yellow. Red is connected to 5V of Arduino. Black or brown to Ground of Arduino. White or yellow to analog input pin of Arduino i.e. in this case to analog pin 0. 
2.6 LDR Sensor 
The light dependant resistor is an electronic component whose resistance decreases with increasing light intensity. It is also called as “Photo Resistor” or “Photo conductor”. The light dependant resistor uses high resistance semiconductor material. When light falls on such a semiconductor the bound electrons [i.e., Valence electrons] get the light energy from the incident photos. Due to this additional energy, these electrons become free and jump in to the conduction band. The electron –hole pairs are generated. Due to these charge carriers, the conductivity of the device increases, decreasing its resistivity. 
2.7 Ultrasonic Sensor 
This sensor is a high performance ultrasonic range finder. It is compact and measures an amazingly wide range from 2cm to 4m. This ranger is a perfect for any robotic application, or any other projects requiring accurate ranging information. This sensor can be connected directly to the digital I/O lines of your microcontroller and distance can be measured in time required for travelling of sound signal using simple formula as below. Distance = (Echo pulse width high time * Sound Velocity (340M/S)/2) or Distance in cm = (Echo pulse width high time (in us)*0.017) The module works on 5VDC input and also gives an output signal directly for detection of any obstacle up to 4M.Power up the sensor by 5VDC using pins 11 

“VCC” and “GND”. First of all a 10us trigger input has to be given to the pin named “Trig” on the sensor. This starts one cycle of range conversion and sends 8 bursts of sound waves from the transmitter. As soon as the signals are transmitted the “Echo” pin goes to high level and remains in high level until the same sound waves are received by the receiver. If the received sound waves are same as what the same sensor transmitted then the Echo pin goes to low level. If no object is detected within 5M after 30ms the Echo signal will automatically go to low level. 
Figure 2.7: Ultrasonic Module 
2.8 Real Time Clock 
A real-time clock (RTC) is a computer clock (most often in the form of an integrated circuit) that keeps track of the current time. Although the term often refers to the devices in personal computers, servers and embedded systems, RTCs are present in almost any electronic device which needs to keep accurate time. 
Although keeping time can be done without an RTC, using one has benefits: 
• Low power consumption (important when running from alternate power) 
• Frees the main system for time-critical tasks 
• Sometimes more accurate than other methods 

2.9 LCD 20X4 Module 
A liquid crystal display (LCD) is a flat panel display, electronic visual display, or video display that uses the light modulating properties of liquid crystals. Liquid crystals do not emit light directly. 20x4 means that 20 characters can be displayed in each of the 4 rows of the 20x4 LCD, thus a total of 80 characters can be displayed at any instance of time. 
Figure 2.9: LCD Module 12 

Ch-3 Application Software 
The Android app is generally developed using JAVA language. The app controlling this vacuum robot can be built without having the knowledge in java language. It is called as “VBot211” developed by MIT App Inventor. Shown below is a diagram which shows the interface of the app. The app shown below has 5 buttons and all the button gives 5 different bytes in the output that is to be fed to the microcontroller to further process. For e.g. if we press Up! Button, the Bluetooth module will give 1 byte at its output. 
Figure 3.1: Application Display 
The app invented by these searches for the Bluetooth devices along with their MAC addresses. The user just needs to select a particular MAC Address. When a particular MAC is selected, the status shown on the screen is “Connected”.

Working
The automatic floor cleaner is intelligently programmed to clean a specific area through a vacuum cleaning assembly. The cleaner is cost effective, convenient, environment friendly that saves the valuable time of any person. 
The vacuum cleaner is made on a circular piece of board that has wheel beneath it and brushes attached at its side in order to collect the dirt as it passes over the surface. DC motor is used to change direction of wheels which is connected to the platform. If the enough current is produced then DC motors can be operated directly otherwise a motor driver is required so as to provide it a high current i.e. upto 0.7 to 1.2 ampere. Driver Used is named as L293D with H-Bridge Configuration. The cleaner is handy and can spin anywhere in any direction. 
Sensors are basically used to set up a communication link between the outside world and the digital device and to fulfil the purpose use two Ultrasonic Sensors (HC-SR04) are incorporated in the project. One of it is used to detect the obstacles or hurdles in front of the cleaner so it moves back and change its path or lane and the other is used to detect the height in order to prevent the cleaner from falling down
A self-build suction unit is attached to the brushless DC motor rotating at a very high speed. It suck in the dirt as soon as it is turned on. It can be detached and the dirt can be removed from it.

FUTURE SCOPE 
In today’s era, 95 percent of the cost of cleaning a floor is labor. Naturally, the high cost of this simple task has inspired alternative solutions and that is Automatic Floor Cleaner. 
From industries to homes automatic floor cleaner is used and is becoming a very important part of life as it saves time, money and reduces human efforts to a great extent. Its approximate cost is 5000 INR. It is the future of cleaning in our fast moving life. It is no surprise that they would probably be more reliable than the manual sweeping. 
CONCLUSIONS 
This research facilitates efficient floor cleaning. Since in project the floor cleaner is incorporated with different devices like DC motor(s), ultrasonic sensors etc., so it will be easy to handle it also saves time and will work automatically for cleaning purpose at homes and offices. 
With simple algorithm and program, the cleaner will be able to cover large floor areas as well as find its way into and out of small corners. As the cleaner traverses the room, the sweeper installed in it will manage to pick up a significant amount of dirt. Manual Sweeping might not be that effective as it will not be picking up everything in as it is not in sight but using the automatic floor cleaner it can be done easily.
