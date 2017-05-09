There was a good amount of materials used but not all is necessary and can be done at what you think is best but these materials were what I thought would be the best approach to it. 

# Hardware:

* Arduino UNO:
Any Arduino will do really, just make sure it has the correct specifications that you want. This will cost about $25.
![Arduino Uno Board](http://static.arduino.org/media/k2/galleries/90/A000066-Arduino-Uno-TH-1front.jpg)

* Small bread board x2 or one large one: 
Any breadboard will do really, just make sure it can fit all the stuff you want! You can get these cheap, maybe $1 or $2 a piece.
![](https://images-na.ssl-images-amazon.com/images/I/81slsbY3SUL._SL1500_.jpg)

* 3 outlets:
You can use any outlets you'd like, I chose this style simply because two was unnecessary and these were cheap. These only cost about $3 per outlet
![Single wall outlet](http://www.homedepot.com/catalog/productImages/1000/d8/d8b7327f-e50f-4269-ab37-2107e1506068_1000.jpg)

* 3 outlet covers and boxes:
These are not necessary but are for safety and keep the looks clean. Each set is cheap, only about $1.50 per set.
![OutletBox](https://mobileimages.lowes.com/product/converted/034481/034481100003.jpg)
![Outlet cover](https://cdn1.bigcommerce.com/server3900/wlejmk/products/298/images/505/1-outlet-cover-round-receptacle-plate-sprl__84589.1348000595.310.310.jpg?c=2)

* 4 power strips:
I used these to power the outlets, each has a long cord that can be used with the 3 necessary wires(ground, neutral and hot) to power the outlets after cutting them. I used a fourth one to power all three while only taking up on wall outlet.
These ended up costing about $4 a piece.
![Power strips](http://www.homedepot.com/catalog/productImages/1000/93/93df1de6-d0de-4599-ad1f-29fe73e7976b_1000.jpg)

* DHT 11 Temperature Sensor:
This temperature is the low end of the scale for one, but it works. I got it in a kit but it only cost a few dollars to buy separately if you want it. 
![DHT11 Temperature Sensor](https://arduino-info.wikispaces.com/file/view/Temperature-Humidity-DHT11.jpg/545455696/Temperature-Humidity-DHT11.jpg)

* LCD display:
I use the LCD display to show the temperature reading from the DHT11. With the voice recognition program I am using, I cannot access the serial monitor and needed an alternate way to display it. I got the one I use from a friend but they cost around $5.
![LCD Display](https://cdn.instructables.com/FNO/8MMV/IJBU0FS4/FNO8MMVIJBU0FS4.MEDIUM.jpg)

* Relays:
These are used to receive the signal from the Arduino to turn the outlet on and off. They are cheap, costing about $3 a piece.
![Relays](http://i.ebayimg.com/00/s/NTAwWDUwMA==/z/ZS0AAOSwr81UNgc9/$_3.JPG?set_id=2)


* 9v Battery pack:
This was quite annoying, but it used to power the relays in each outlet. The Arduino Uno doesn't supply enough current for all three of the relays through the on board 5V supply so this is used separately from the Arduino. ![9V battery Pack](http://thumbs3.ebaystatic.com/d/l225/m/m5FCgoeqYiuTHKor_O0jm7g.jpg)

* Miscellaneous wires:
Whatever wires you got, use them! you're gonna need a good amount.

* whatever devices you want to plug into:
Use whatever devices you want, double check your wiring to make sure you don't destroy anything! I used my TV, lamp, and soundbar.

## Software USED:

* Arduino IDE:
The standard environment for programming the Arduino boards. It has some handy libraries already installed and others can be found online. 
![Arduino Logo](http://www.logotypes101.com/logos/601/DBD3B21549095583D5046194C664A8DB/arduino.png)


* BitSophia's BitVoicer:
This is the voice recognition program, it is extremely nice and easy to use and understand. It also works quite well and for a cheap price. When going to their website, they have two options. I only used BitVoicer, not bitVoicer Server since it was cheaper BUT if you want multiple modules connected wirelessy, get bitVoicer server, that allows the commands to be sent through multiple devices. 
![bitSophia logo](http://www.bitsophia.com/Images/BitSophiaLogo.png)