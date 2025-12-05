###  Cooperative Thermal Alert Network - IoT Group Assignment Report


1. Introduction:


The main aim of the present project is to conceive and program an energy saving cooperative wireless sensor network with the ability not only to detect temperature variations, but also to send them out to sensor nodes connected to ESP32 sensors. Each sensor unit will have a temperature sensor (DHT11) to detect the temperature and a RGB LED that gives a visual signal of temperature abnormality- red indicator in high temperature and blue indicator in low temperature. The network nodes operate in unity with one another as they transmit data between each other to provide that any anomaly occurring is transmitted to the other nodes immediately. In the system, a gateway device is also included, and it combines the information of the nodes and directs it to a central server via the MQTT protocol. This is to make sure the system can supply real time monitoring and notifications in the form of a web based dashboard that allows the remote supervision and control.

Communication between the sensor nodes is done through ESP-NOW which is a low-power and short-range wireless communication protocol which enables the sensor nodes to directly communicate with one another without central Wi-Fi network. The result of this is a high-power saving, which is very instrumental in the systems that use a battery. The gateway as a bridge receives the information of the nodes and sends it to a cloud server or a local server to generate further information. The system contains MQTT; a light messaging protocol that ensures efficient and reliable data transmission. The project shows how an IoT-based thermal alert system can be used in numerous real-life scenarios, such as smart homes to handle energy, industrial control to ensure safety and environmental control in isolated locations. This system can be used in many situations where constant attention to the state of the temperature changes is required due to its flexibility and efficiency.

2.0 System Requirements:

The system must have at least three sensor nodes of ESP32 and one node as a gateway. The sensor nodes shall have a sensor of temperature and humidity (dht11) and an RGB LED to indicate the status. The gateway device will be instrumental in the process of forwarding the data obtained on the sensor nodes to a dashboard with the function of monitoring and visualization. Such an arrangement would allow a smooth flow of data and give real-time information about the condition of the environment, being monitored by the sensors.


2.1 Hardware Design

The system has several entities and these are ESP32 sensor nodes and a gateway unit. The node will have a DHT11 temperature and humidity sensor and an RGB LED to warn the user about the temperature (e.g., red high, blue low). They are connected to a power source through a USB with demonstration purposes and communicate on ESP-NOW to perform peer-to-peer communication between peers. One more ESP32 that has access to the Internet is the gateway device. It gathers information on the sensor nodes and sends it to an MQTT broker to process it. The data is also forwarded by the gateway to a web dashboard to monitor and visualize them. The nodes form a mesh network whereby each node exchanges information with its neighbours to circulate alerts. The monitor data point utilizes a remote server or cloud.


2.2 Software Design

The node-to-node communication is maintained with ESP-NOW that enables spreading temperature alerts across the local area where the nodes can communicate among each other. Upon receiving the data by the gateway, it is directed to a server or to a cloud system via MQTT to communicate remotely. The web dashboard shows real-time temperature indicators and notifications, is provided with the overview of the node performance and network infrastructure, and lets the user adjust temperature controls and communication preferences. With respect to the coordination of alert, in its designation, when a node senses unusual temperature it sends out a local alert by changing the colour of the RGB LED and then sends out the alert to its peers. This network transmits these alerts so that the changes in temperature are as well known by many.


2.3 Gateway Code: 
 
This device serves as the hub of the network receiving temperature values and warnings of various ESP32 sensor nodes and transmitting them to a central and cloud server via MQTT. MQTT protocol is critical in guaranteeing live, thin, communication between the server and the gateway enabling the monitoring of the temperature conditions and alarm conditions starting remotely via a web-based dashboard. This is to make sure that user can view and analyze sensor node data in real time.

It has to coordinate the communication of all nodes of the network by the gateway. It gathers information through the sensor nodes with the help of ESP-NOW protocol that provides the communication between the devices on low power and short distances. The energy use of the system is optimized through the application of effective communication mechanisms and also lowering on the unnecessary transmissions. The gate way also makes sure that the data is relayed immediately and this assists in ensuring that the network is responsive. The system is built in such a way that the gateway and nodes are energy efficient and the network can stay operational and responsive to detect changes in temperature in any environment, be it a smart house or an industrial facility by applying optimizations of duty cycling, message encoding etc.


<img width="465" height="924" alt="Screenshot (22)" src="https://github.com/user-attachments/assets/7dfe49c4-56f8-4fe5-b6dd-6b2e3093f4e4" />



<img width="541" height="888" alt="Screenshot (23)" src="https://github.com/user-attachments/assets/e451c188-eb2f-4a30-a817-8709494a3004" />




<img width="552" height="916" alt="Screenshot (24)" src="https://github.com/user-attachments/assets/b8bd06e5-492e-4537-8a72-3470c677721e" />


2.4 Slave Code:

This code is of an ESP32-based sensor node which measures temperature and humidity sensors with the help of a DHT11 sensor and transmits the information to a gateway in ESP-NOW. It also comes with an RGB NeoPixel LED, which serves as a visual alert depending on the readings of the temperature.

The installation process starts with the DHT sensor, neo pixel led and esp novel communication being set up. It puts ESP32 into the station mode (WIFI_STA) and connects with a particular $MAC address of a gateway. The sensor measures temperature and humidity values and based on the conditions, an alert is activated (e.g., high temperature alert, low temperature alert and sensor error alert) 3. When the temperature falls within the normal temperature, the LED displays green, but when it falls below the normal temperature, it displays red to signal of an alarm. The sensor information packet consisting of temperature, humidity, and alert status is then transferred to the gateway with the esp now send function. Also, when the alarming global exit warning is received through the gateway, the code will cause a flashing red LED sequence as a visual notification of the warning.





3. Energy Savings and Maximization.

To achieve the highest level of energy efficiency, the system is to include the duty cycling measures that will make the consumption power minimal. Such measures as period-based and event-based wake-ups are provided, enabling the sensor nodes to spend most of the time in low-power sleep mode. The nodes just come to life after a fixed time or when some event (a temperature outage) causes a response. This will make the nodes active only when required either to take temperature measurements or send alerts thus saving energy. The wake-up times will be dynamically set to achieve the required balance between the frequent checks on one hand and the aim at low power consumption on the other to make sure that the system is responsive and energy efficient over a long period of operation.

Further, the system has a very efficient message encoding scheme to further use less energy in transmitting data. Methods like binary encoding and delta updates are employed so that the size of the messages to be sent can be reduced. The system can send across the network only the most paramount data, that is, data like registering any variation in temperature not necessarily transmitting an entire reading. The effect of this optimization is reduced message sizes, which directly converts to reduced energy usage in the course of communication. The existing draw of nodes and battery life of the nodes under the various energy saving strategies were conducted in a detailed comparison to determine the overall energy efficiency. The findings demonstrated the high advantage of duty cycling to the battery life and nodes applying such strategies can greatly increase their operating time. It presented battery life estimates, including a variety of appendage in the wake-up time, and communication schemes, showing how the varying the duty cycle can be used to optimize the system to increase its longevity to enable it to be deployed over the long-term as a battery-powered device in the field.


<img width="739" height="526" alt="Screenshot (21)" src="https://github.com/user-attachments/assets/75d5d143-a743-4470-bf8c-b5f2bea717ae" />


4. Duty Cycle Calculation:

System is defined as the fraction of time the node is busy working, e.g. checking the temperature or raising an alarm and the rest of the time it is awake but not busy, as with the sleep. The formula to determine the duty cycle is as follows:

The Duty Cycle is calculated using the formula: Duty Cycle = (T_active / T_cycle) × 100

This implies that the node is only active within 0.5% of the total amount of time and the remainder of the time is spent in low-power sleep mode. Depending on the wake-up interval the duty cycle can be set. To give an example, when the node takes 5 minutes (300 seconds) to wake up then the duty cycle might go to 1% as the node will have less time to sleep. On the other hand, the wake-up time must be raised to 15 minutes (900 seconds), after which the duty cycle decreases to 0.33%.

In order to achieve the maximum efficiency of energy consumption, a reduced duty cycle is better. This may be done through having more time to sleep between the waking intervals and not spending long time in the active mode. Thus, the wak-up frequency and the period of active operations e.g. the check of temperatures and the transmission of alerts can be adjusted to save battery power which will make the system more economical in terms of energy using in the long usage.


5. Testing and Results

The system was tested and it showed that there was effective propagation of alerts through the network. In cases where a node notices an unusual temperature, it emits an alarm immediately and sends it to the immediate neighboring nodes. This process will make the notification of abnormal temperature conditions propagate over the network spread in a smooth and efficient way; hence all the affected areas are immediately notified. Latency was the measure taken to evaluate the responsiveness of the system, and it was accomplished by counting the time taken by the alerts to be directed to another node. These findings suggested that the system worked well and there were fewer delays in the distribution of alerts thus alerting of temperature irregularity in a timely manner. This flexibility is essential in applications of real-time monitoring where it is mandatory to take immediate action in order to ensure the problematic temperature is within limits.

The system was strictly tested in the energy-saving aspect by a quantitative analysis, which drew a comparison among the strategies of energy saving. The analysis has identified that power consumption reduction through the use of duty cycling is very important. The system saved a lot of energy and ensured good reliability through optimal waking up and sleep periods of the nodes. Also message encoding optimization was done, to reduce the size of the data sent across the network; this saved more energy. Such optimizations served to decrease the data transmitted when sending an alert, which is the overall effectiveness of the system. Duty cycling and message encoding did not only keep the system energy efficient, but also strengthened its reliability, allowing it to be deployed long term, using battery power.

![WhatsApp Image 2025-12-05 at 16 47 32_3df6f27c](https://github.com/user-attachments/assets/0967acc8-472f-429e-8805-0952dfd6debd)

6. Instruction: Deployment and Usage.

The hardware configuration required would be to connect the ESP32 sensor nodes to USB power to demonstrate and make sure that the gateway has mains power and network connectivity. In the case of software configuration, download the code of the GitHub repository, flash the ESP32 nodes and gateway with the relevant files of their corresponding firmware (node.ino by the nodes, and gateway.ino by the gateway), and configure an MQTT broker where the earned nodes can communicate with the server. Once this is done, the web based dashboard can be opened to keep track of the real-time status of the system. The configuration is given to tweak temperature limits applied to every node, communication time intervals, and to adjust the node duty cycle in the interest of energy efficiency. One can also access and manage the settings of the system through the dashboard.

7. Reflecting and Critical Analysis.

The communication protocol was selected to ESWN, MQTT due to the ability of ESP-NOW to provide direct communication between the nodes with low power consumption, and MQTT providing reliable messaging routing and cloud integration ability with cloud systems. When designing the system, the trade-offs associated with energy were taken into account as the duty cycling can be used to decrease the number of energy used but can lead to delays when responding to a check. The responsiveness of the system was maximized to strike a balance between prompt propagation of alerts and saving energy. Regarding performance, the system showed steady alert propagation and effective power consumption, and the estimates of battery life indicate that the system can run throughout a long term depending on the energy-saving requirements.

8. Future Improvements

In the future, more complicated duty cycling schemes may be adopted, like those based on interrupt-driven wake-up, but with the nodes being allowed to sleep longer, and only be woken up when a threshold temperature is met. This would also minimize energy consumption. It was also possible to scale the system to add more nodes and the addition of new nodes was automatically configured to reduce the number of nodes that had to be manually configured. More types of sensors may also be added including humidity sensors or motion sensors to add more functionality to the system.

9. Conclusion

he Cooperative Thermal Alert Network offers an ecosystem network to track temperature conditions in a system of IoT devices in a cost-effective and dependable manner. Through the use of ESP-NOW in local communication, data can be directly and directly exchanged between nodes using low power without the addition of a central Wi-Fi network. This standard of communication offers reduced use of energy and at the same time propagates data at high rates and efficiency. Conversely, the MQTT protocol allows the seamless integration of clouds so that the system can relay data to a centralized dashboard to monitor it real time. This is integration that augments the capacity of the system to monitor the temperature performance, status alerts and the general health of the node whilst generating a balance between responsiveness, reliability and energy consumption. The low-power duty cycles of the nodes that help in keeping it inactive whenever it is not required only maximize battery life and also make the system quite suitable in long term deployment.

Although the system is efficient at the moment, there are high possibilities of improvement and development. Scalability is one of the areas that can be improved. The communication and energy management strategies will need to be optimized to avoid overloading of the system as the network expands with more sensor nodes in this case. Future developments might involve the application of adaptive duty cycling, whereby the frequency of waking up of various nodes becomes adjusted according to the environmental conditions, which will result in additional energy saving. Also, the inclusion of high-tech sensors (like humidity, gas and motion sensors) would expand the use of the system and provide more opportunities in terms of applications. Additional features to improve the usability of the system in the future should include other features such as automatic node discovery and the network to self-heal during a failure. With these enhancements done, the Cooperative Thermal Alert Network still stands to become an increasingly scalable, energy conscious and versatile solution to real-world applications, including smart buildings applications to industrial monitoring applications.