# Welcome to the Wiki page of the project! 

## Introduction to the project

This project was realised within an assignment at the Slovek University of Technology at Bratislava. This is an Arduino based project and its main aim was to create a working circuit using an MQ2 gas sensor. This sensor is suitable to sense the amount of several harmful gases in the air, and this feature makes it suitable for this application.

### Working principle

The project was realised using an **Arduino Uno** but literally it can work with any type of Arduino board. The heart of the circuit is an *MQ2 Gas Sensor* which measures the amount of harmful gases in the air. The amount of gas is provided in analog values and also in percents too. These values are visualised on an LCD display too. The display makes the whole circuit more user friendly.

 The circuit has three pre set thresholds: 
* at 20% a green LED switches on 
   * its purpose is to warn the user that some harmful gases are present 
* at 30% a yellow LED switches on 
   * its purpose is to warn the user thet the amount of harmful gases in the air is increasing
* at 40% a red LED and a buzzer switches on 
   * this visual and sound signal warns the user that the amount of harmful gases in the air is dangerous 

## The MQ2 Gas Sensor

[[/fig/mq2.jpg| Isometric photograph of the MQ2 Gas Sensor.]]
[[/fig/Moto1.jpg| The Motoshield.]]

The sensor can be used as a gas leakage detector. Its fast response time and its quality to sense numerous types of gases makes it suitable for this application.
It is able to sense:
1. LPG
2. Butane
3. Propane
4. Methane
5. Alcohol
6. Hydrogen
7. Smoke 