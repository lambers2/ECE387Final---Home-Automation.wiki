# Voice Recognition
The very first thing that I attempted to use. The program is laid out in a very neat and organized manner. Once the program is opened up, you'll get a blank gray screen. Go to the toolbar at the top and and hover over file and choose new to open the main GUI display for it. From here, you'll get options to start and stop recognition, create new sentences, add an activation word along with seeing the activity and communication monitor. Note the communication monitor and serial monitor are two entirely different things. If you create a sentence, you'll notice it show up in the bottom part of the window and have a command option, these commands can change between a string, char, byte and integer. Use any you want, the library thats included has options to access all of them.   

![BitVoicer Image](https://cdn.instructables.com/FC0/LT55/HZ88NEY6/FC0LT55HZ88NEY6.LARGE.jpg)

The next step is to set up communication between the program and your Arduino and this is done through the preferences. This will be located in the file drop down menu, just hover over it and click on preferences. The following window should show up.
![Preferences](https://cdn.instructables.com/FEZ/V7CR/HZ88NMU8/FEZV7CRHZ88NMU8.LARGE.jpg)

You'll notice a lot of different options to choose from. From here,you can change start up options and choose what language you want to use. You can also change the recognition settings. Changing these settings will change how easily sentences are detected and the volume that you can speak at for detection. I made all of these relatively low since the microphone I was using with the Arduino and my computer microphone are not exactly great. 

Also included with the program is a help manual that tells everything about the program, how to work it and how to use the commands in the library for an Arduino board. In here are examples on how to blink an LED through the computer microphone and a microphone through the Arduino. I used these to first test the program and just slightly modified them to work with multiple LEDs. I tested both the Arduino microphone setup and computer setup and the recogition was much better through my computer, but the KY-15 sound module I was using for the arduino set up isn't that great, another microphone breakout could work better if you have it, i'd recommend trying both and that also gives you experience wiring and programming both setups. If you do decide to use the Arduino microphone set up, remember to connect AREF to 3.3v! If not this could damage your Arduino, do not skip over this step!!! The code below is the code used for testing it.

    //Imports the BitVoicer library to the sketch 
    #include <BitVoicer11.h> 

    //Instantiates the BitVoicerSerial class 
    BitVoicerSerial bvSerial = BitVoicerSerial(); 
    //Stores the data type retrieved by getData() 
    byte dataType = 0; 
    //Stores the state of pin 4 
    byte pinVal = 0; 
    //Stores true if the Audio Streaming Calibration tool 
    //is running 
    boolean sampleTest = false; 

    void setup() 
    { 
      //Sets the analog reference to external (AREF pin) 
      //WARNING!!! If anything is conected to the AREF pin, 
      //this function MUST be called first. Otherwise, it will 
      //damage the board. 
      bvSerial.setAnalogReference(BV_EXTERNAL); 
      //Sets up the microcontroller to perform faster analog reads 
      //on the specified pin 
      bvSerial.setAudioInput(0); 
      //Starts serial communication at 115200 bps 
      Serial.begin(115200); 
      //Sets digital pin 4 as OUTPUT 
      pinMode(3, OUTPUT); 
      //Turns off pin 4 
      digitalWrite(3, pinVal); 
    } 

    void loop() 
    { 
      //Captures audio and sends it to BitVoicer if the Audio 
      //Streaming Calibration Tool is running 
      if (sampleTest == true) 
      { 
        //The value passed to the function is the time 
        //(in microseconds) that the function has to wait before 
        //performing the reading. It is used to achieve about 
        //8000 readings per second. 
        bvSerial.processAudio(46); 
      } 

      //Captures audio and sends it to BitVoicer if the Speech 
      //Recognition Engine is running 
      if (bvSerial.engineRunning) 
      { 
        //The value passed to the function is the time 
        //(in microseconds) that the function has to wait before 
        //performing the reading. It is used to achieve about 
        //8000 readings per second. 
        bvSerial.processAudio(46); 
      } 

      //Updates the pin 4 state on every loop 
      digitalWrite(3, pinVal); 
    } 

    //This function runs every time serial data is available 
    //in the serial buffer after a loop 
    void serialEvent() 
    { 
      //Reads the serial buffer and stores the received data type 
      dataType = bvSerial.getData(); 

      //Changes the value of sampleTest if the received data was 
      //the start/stop sampling command 
      if (dataType == BV_COMMAND) 
        sampleTest = bvSerial.cmdData; 

      //Signals BitVoicer's Speech Recognition Engine to start 
      //listening to audio streams after the engineRunning status 
      //was received 
      if (dataType == BV_STATUS && bvSerial.engineRunning == true) 
        bvSerial.startStopListening(); 

      //Checks if the data type is the same as the one in the 
      //Voice Schema 
      if (dataType == BV_BYTE) 
      { 
        //Checks the value stored in byteData by getData() and 
        //changes the pin value 
        if (bvSerial.byteData == 0) {
          pinVal = LOW; 
        }  else {
          pinVal = HIGH; 
        }
      } 
    } 


## Outlet setup

The outlet setup is a little annoying but it is not hard to do. First you should take one of the power strips you have and cut the cord on it. I'd recommend cutting it as close to the outlets as possible to maximize cord length but cut to whatever length fits your needs. Once it's cut, the outlet portion of it becomes useless so unless you want to try using it later, you can throw it away. After you get the wire cut off, you should strip off about 4 or 5 inches of insulation off of it, DO NOT CUT THE WIRES ON THE INSIDE!!! It'll just be more annoying to get more of those wires out to use. Once the insulation is cut, you'll notice three wires, one green, one black and one white and they are ground,hot and neutral respectively.
![](http://www.circuitbasics.com/wp-content/uploads/2015/10/Build-an-Arduino-Controlled-Power-Outlet-2-1024x768.jpg)
 Yes it is important which is which since thats how you wire it up to the relay and outlet! Once the insulation is stripped, cut  off a piece of the hot wire, this will be used in the relay. Strip off a little of the insulation on the black wire you just cut and the remaining wires left on the power wire. Wire this through your outlet box now! Once we attach the relay, it cannot fit through there, so make sure it's in the box how you want it to be.
![](http://www.circuitbasics.com/wp-content/uploads/2015/10/Build-an-Arduino-Controlled-Power-Outlet-6-1024x796.jpg)
 Using the piece you cut off, attach it to the NO terminal on the relay. Then connect the hot wire thats left attached to the power cord to the NC port on the relay. For the arduino part, connect Vcc to 5v or the 9v source you're using, ground to a common ground with the arduino, and the signal pin to one of the digital signal pins on the arduino!
![](http://www.circuitbasics.com/wp-content/uploads/2015/10/Build-an-Arduino-Controlled-Power-Outlet-8-1024x768.jpg)
 After this, you should wire up the outlet. If you're using a single outlet like I did, the side with one screw will be where the hot wire that you attached to the NO terminal. 
![](http://www.circuitbasics.com/wp-content/uploads/2015/10/Build-an-Arduino-Controlled-Power-Outlet-11-1024x768.jpg)
The other wires will be easy to tell which screws they go to, the green grounding wire will go to the green screw and the white neutral wire will go to the remaining one. Make sure these connections are good and won't come loose!!! it'll be a pain to get them out and fix them once the outlet is screwed into the box and outlet cover is on top of it. 
![](http://www.circuitbasics.com/wp-content/uploads/2015/10/Build-an-Arduino-Controlled-Power-Outlet-17-1024x768.jpg)
This is also what you'll do next, attach the outlet to the outlet box and then screw on the outlet cover. You now have an Arduino controlled outlet! 

The code for controlling the outlet is essentially the exact same as turning an LED on! Just choose which pin you hook the outlet up to on the Arduino and when it gets the right command, write that pin high! it's that simple!

### Temperature sensor and LCD display.
Wiring up the Temperature sensor is quite easy since there are only three pins on it! Vcc will go to 5V from the arduino, ground to ground and DATA to one of the Arduino Digital pins! For coding, I downloaded the library from [here] (http://playground.arduino.cc/Main/DHT11Lib) and this library has all the functions need to get temperature in Fahrenheit, Celsius, kelvin and if wanted the humidity and dew points! It takes slow readings and measurements though so give it time if it is a little slow. 

The LCD display is a little more complicated to wire up. You'll need a 10K potentiometer and a 220 ohm resistor to get it working also. You'll end up using 6 digital pins along with having three ground connections. It should be as shown below.
![](https://www.arduino.cc/en/uploads/Tutorial/LCD_Base_bb_Fritz.png)
The pot is used for changing the brightness of the screen so get that to a point it can be read easily. 
The button is very simple to wire up. It takes a ground and 5V connection and the 5V connection goes through a resistor to limit how much current it is getting. A digital pin should be connected to the ground side of the button to ensure that when it is pushed and the circuit is completed it sends the signal that it is HIGH, wiring to the opposite will give opposite results, turning it off whenever the button is pushed. The code for combining the LCD, DHT11 and button is shown below.

    #include <LiquidCrystal.h>
    #include <Adafruit_Sensor.h>
    #include <DHT.h>
    #include <DHT_U.h>

    int dht11pin = 7;
    #define DHTTYPE DHT11   // DHT 11
    DHT dht(dht11pin,DHTTYPE);

    #define DHT11_PIN 7

    // initialize the library with the numbers of the interface pins
    LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

    void setup() {
      // set up the LCD's number of columns and rows:
      lcd.begin(16, 2);
      // Print a message to the LCD.
      //lcd.print("hello, world!");
      dht.begin();
    }

    void loop() {
      lcd.display();
      lcd.setCursor(0,0); 
      lcd.print("        ");
      lcd.print("        ");
      lcd.setCursor(0,1);
      int  val = digitalRead(butPin);
      if(val == LOW){
       int chk = dht.read(DHT11_PIN);
      lcd.setCursor(0,0); 
      lcd.print("Temp: ");
      int temp = dht.readTemperature();
      temp = dht.convertCtoF(temp);
      lcd.print(temp);
      lcd.print((char)223);
      lcd.print("F");
      lcd.setCursor(0,1);
      }
    }

You should now have all the individual parts working together!