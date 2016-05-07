# 1. Components Needed 
* Infrared Remote Controller & Receiver

![](http://ecx.images-amazon.com/images/I/610wM88V3YL._SL1497_.jpg)
This is a very rough but handy Infrared development kit. Theoretically kit test distance 5-8 meters. Receiver uses HX1838, working with power indicator, can receive any remote 38K frequency encoded data.

* Photo-resistor

![](https://2.bp.blogspot.com/-4whA47tl2T0/Vs1Hh4eZ0II/AAAAAAAAM6k/YdXh_BiY5bQ/s320/photoresistor.jpg)

The type I use is GM5539. In my circuit building, I will connect this photo-resistor with a 10k Ohm resistor as the following picture, in which R1 is the 10k Ohm resistor and R2 is the photo-resistor. By the equation below, we can tell that when the photo-resistor is exposed to light, its resistance decreases and the voltage reading will be higher. When light is blocked, the resistance of the photo-resistor increases and so the voltage reading will be lower. I will apply this voltage reading on photo-resistor to be the parameter of my **anti-theft function code**.

![](http://web.mit.edu/rec/www/workshop/voltage-divider.gif)

* Buzzer

![](http://shallowsky.com/arduino/class/buzzer.jpg)

Once the alarm is raised, the buzzer will sound as well as an LED will blink. 

*Arduino Uno R3

![](http://www.zagrosrobotics.com/images/ArduinoUnoR3.jpg)

All the staff will be built on Arduino Uno R3 board and operated by using Arduino code.

## 2. Price List(in dollars) and Purchase Links
1. IR-remote kit: 7.99 
[IR-remote kit](http://www.amazon.com/Arrela%C2%AE-Infrared-Controller-Hx1838-Receiver/dp/B00KKROUSG/ref=sr_1_2?ie=UTF8&qid=1461887109&sr=8-2&keywords=infrared+remote+kit+arduino)
2. Photo-resistor: 6.99
[Photo-resistor](http://www.amazon.com/SUNKEE-Sensitive-Resistor-Photoresistor-Optoresistor/dp/B00AQVYWA2/ref=sr_1_1?ie=UTF8&qid=1461885660&sr=8-1&keywords=photoresistor)
3. Arduino Uno R3: 16.75
4. Sunfounder Project Super Starter Kit(including buzzer, LED, breadboard, 10k Ohm & 220 Ohm resistors and wires): 35.99
[Starter Kit](http://www.amazon.com/Sunfounder-Project-Starter-Arduino-Mega2560/dp/B00D9M4BQU?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00)