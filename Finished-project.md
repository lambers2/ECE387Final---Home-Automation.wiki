# Build and Wiring
Of course to finish the project, you're gonna need as many outlets as you want! So unless you only wanted one, go back and follow the instructions to make more until you are pleased with the amount you have! Once completed, I would recommend keeping the LCD display and the Temperature sensor where they are, they have the most wires and it would be a pain to move! unless that interests you. This is where I needed two small breadboards simply because I accidentally covered up the access to the ground and voltage rails on one side of mine, so I used a second small breadboard to wire up power and ground for the relays with the External power source. Wire up your relays to the Arduino if they are not yet and your set up is complete! 

## Code
To make my code, I took the bits and pieces of all the individual code segments that I mentioned before and combined them all into one! I also ended up using my computer microphone as stated earlier so you will not see another microphone in my setup or any pins for it in the code. The main change that I have in this code is the inclusion of a timer and a timer interrupt. 

    // initialize Timer1
        cli();          // disable global interrupts
        TCCR1A = 0;     // set entire TCCR1A register to 0
        TCCR1B = 0;     // same for TCCR1B
 
        // set compare match register to desired timer count:
        OCR1A = 15624;
        // turn on CTC mode:
        TCCR1B |= (1 << WGM12);
        // Set CS10 and CS12 bits for 1024 prescaler:
        TCCR1B |= (1 << CS10);
        TCCR1B |= (1 << CS12);
        // enable timer compare interrupt:
        TIMSK1 |= (1 << OCIE1A);
        // enable global interrupts:
        sei();

The code above is the initialization for the timer. It starts off by disabling any global interrupts so that way the timer can be set up properly and then sets the Timer and counter control registers all to 0 to get a fresh start. OCR1A is used as the offset amount in the output compare register. This number is chosen by scaling the clock by taking the frequency, in this Arduinos case it is 16*10^6 and the time you want, in this case every second so 1, and dividing the two. So 1/(16*10^6) and taking that result and dividing it by 1024, which we set  CS10 and CS12 to 1 since that is where the clock scaler of 1024 is at thats what we want. using this, we will get the interrupt below to go off every second.

    ISR(TIMER1_COMPA_vect){
      seconds++;
      if(seconds == 20){
        seconds = 0;
      pinValL = LOW;
      pinValS = LOW;
      pinValT = LOW;
      }
    }

This interrupt counts every second and if no input is detected for 20 seconds(used as an example case to be done quickly), it will turn all devices off and start counting again. The rest is all code that has been used before, but i'll go ahead an explain more of it. 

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

The following code is seen in the loop function in the code and is the part the stands out since it isn't common in any other code. Essentially what it does is it checks to see if there is audio being picked up and captures it and does so every 46 microseconds! These two if statements have to be included or otherwise the audio would never be processed! So in the loop function, everytime it loops through, it is checking if new audio is being picked up and if so it processes it!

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
      if (dataType == BV_STR)
        setLEDs();
        seconds = 0;
     }

So this serial event section of the code is checking if there is anything inside the serial buffer communication between the program and the Arduino. What it does from the start is that if the program picks up a sentence that matches one that has been stored in its memory and the command data type is set to a variable in our code! It then checks if this data it picked up is of the correct command type and if so it accesses the data and begins processing it in the loop method. So if the recognition engine is running and if the data checks out to be okay, it either tells the program to start or stop listening depending on the bit of the data. Finally, if the data type turns out to be a string in our case, it calls the set method to turn on the specific outlet and then resets seconds! This is to ensure that it will always wait the specified amount of time after the last input to automatically turn off all the devices.

My final project can be seen through this link [here](https://youtu.be/ZvhxFt-Uf7c), excuse the mess and the terrible sound of my voice but this goes over all the whole setup and functionality of the code and hardware.