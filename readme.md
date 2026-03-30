\# IoT Multi-Sensor Monitoring System



\## 📌 Description

This project simulates an IoT system with multiple sensors and visualizes data using Grafana.



Sensors used:

\- Temperature sensor (20–35 °C)

\- Humidity sensor (40–80 %)

\- Light sensor (100–1000 lux)



\---



\## System Architecture



Sensor Node → Edge Device → MQTT Broker → Grafana



\---



\## 📡 MQTT Topics



\- savonia/iot/temperature

\- savonia/iot/humidity

\- savonia/iot/light



Each sensor publishes data to its own topic.



\---



\##  Dashboard Description



The dashboard contains 4 panels:



1\. Temperature Graph  

&#x20;  - Displays temperature over time



2\. Humidity Gauge  

&#x20;  - Shows current humidity level



3\. Light Gauge  

&#x20;  - Shows light intensity (lux)



4\. Status Panel  

&#x20;  - Displays system condition (OK / Warning)





\## How to Run



\### Laptop 1 (Sensor + Grafana)

```bash

python socket\_sensor.py

python edge\_device.py

Why do we separate each sensor into a different MQTT topic?



Each sensor is published to a separate MQTT topic because:



It allows independent data processing

Subscribers can choose only relevant data

Improves scalability when adding new sensors

Makes system modular and easier to debug



For example:



A dashboard may only subscribe to temperature

Another system may only use humidity data



This design follows the publish-subscribe principle of MQTT.

