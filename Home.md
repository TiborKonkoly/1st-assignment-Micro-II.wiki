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

# The MQ2 Gas Sensor

[[/fig/mq2.jpg| Isometric photograph of the MQ2 Gas Sensor.]]

> The Grove - Gas Sensor(MQ2) module is useful for gas leakage detection (home and industry). 
> Due to its high sensitivity and fast response time, measurement can be taken as soon as possible. 
> The sensitivity of the sensor can be adjusted by potentiometer.

It is suitable to sense:
1. LPG
2. Butane
3. Propane
4. Methane
5. Alcohol
6. Hydrogen
7. Smoke 

Reference and further information about the sensor:  
      
[Order the sensor here](http://wiki.seeedstudio.com/Grove-Gas_Sensor-MQ2/).       
[Download the MQ2 Datasheet here](https://github.com/TiborKonkoly/1st-assignment-Micro-II/wiki/file/MQ2.pdf).      

~~Be aware - Before using the sensor for precision measurements you should calibrate it!~~

# Schematic diagram

Here is the wiring diagram of the project, which was created in a freeware programme called [Fritzing](http://fritzing.org/home/)

[[/fig/schema.png| Schematic diagram of the project.]]

# Source code

In this section some parts of the source code will be described.  

  
Initializing the LCD display:   
```
#include <LiquidCrystal.h>             // zadefinovanie kniznice pre lcd display
LiquidCrystal lcd(2, 3, 11, 10, 9, 8); // inicializacia pinov pre lcd display
```



The void setup(){} part of the code:        
```
void setup() {
  lcd.begin(16, 2);                   // nastavim si lcd display- 16 stlpcov a 2 riadky
  Serial.begin(9600);                 // nastavenie rychlosti seriovej komunikacie
  pinMode(digital, INPUT);           // zadefinovanie pinov ako vstup
  pinMode(analog, INPUT);
  pinMode(5,OUTPUT);
  pinMode(6,OUTPUT);
  pinMode(7,OUTPUT);
  pinMode(12,OUTPUT);
}
```
Converting analog values into percents:    
```
percenta=map(hodnota_plynu_analog, 0, 1023, 0, 100);  // prepocet z analog na %
```

Defining thresholds:  
```
if(hodnota_plynu_analog >= 205){     // pri koncentraci 20% a viac sa zapne zelena dida
    digitalWrite(5,HIGH);}
   else{digitalWrite (5,LOW);}
```
You can find the whole code [here](https://github.com/TiborKonkoly/1st-assignment-Micro-II/blob/master/MQ2_gas_sensor.ino)

# Table of required components

|Part              | Name             | Value | PCS  | Note                       |
|------------------|------------------|-------|------|----------------------------|
| Arduino UNO Rev3 |                  |       | 1    |  Or any other Arduino board  |
| R1               | Resistor         | 220 Ohm  | 1    |                         |
| R2               | Resistor         | 220 Ohm  | 1    |                         |
| R3               | Resistor         | 220 Ohm  | 1    |                         |
| POT              | Potentiometer    | 10 k  | 1    |                              |
|  D1                | LED           |     | 1    | 5mm, red color            |
|  D2                | LED           |     | 1    | 5mm, yellow color            |
|  D3                | LED           |     | 1    | 5mm, green color            |
|  MQ2 gas sensor                |            |     | 1    |      [example](https://techfun.sk/produkt/senzory-plynov-mq-x/)       |
|   Buzzer           |               |      | 1    | active buzzer [example](https://techfun.sk/produkt/aktivny-buzzer/) |
| LCD display    |                  |       | 1    | 16pins  and 2 rows, [example](https://techfun.sk/produkt/display-lcd-16x2-tmavomodre-podsvietenie/) | 