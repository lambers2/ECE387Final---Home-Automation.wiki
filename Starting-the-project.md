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



