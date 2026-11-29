# Electronics

      Ok, so if our goal is to take our physical robot and control it with code, to do that we need electrical componants.
      Fortunately the electronics are somewhat simple because there are only two main parts:
      
  the **wiring** and the **microcontroller**. 

# Wiring the Servos

^ see glossary below if you don't understand any terms

There are 3 wires that you need to connect to the servo you need to wire to Power (5v) GND and Signal the color coding is below
<p align="center">
<img width="260" height="450" alt="image" src="https://github.com/user-attachments/assets/19acf8fd-9dbb-4f3c-9a00-3bd7b641e224" /> 
<img width="550" height="450" alt="image" src="https://github.com/user-attachments/assets/5827e6f8-5bb0-472c-b245-a29ba11e7775" />
<p>

The photo above shows the correct wiring done for the servos there are a few important things to notice first the servos power and ground are connected to a "5 volt power adapter" 
this piece is connected to a wire which draws AC power from the wall and outputs 5 volts and 5 amps of DC power that is required to power your servo. Your servos need ample power otherwise 
they do not work or get damaged. Another key detail is the external power GND is connected to the Arduino GND and this is known as "Common Ground"  

**It is important not to connect the power and ground directly into the arduino because this can damage your arduino which cannot provide that much power**


How we accomplish this with multiple Servos is through a breadboard:

<p align="center">
<img width="284" height="500" alt="Breadboard-component-area-v2-284x500" src="https://github.com/user-attachments/assets/2aaac9e3-f773-424c-91fc-8b76c2789c03" />
<p>

each horizontal row in green is electrically connected but the two vertical rows on each side are connected. What I mean is the right hand side of the board the vertical strip touching the red line is all connected 
If you plug in a power supply to anywhere in that vertical strip that entire strip is now powered. Just plug in your red wire on the servo into that same strip. 


# Microcrontroler 
I have been mentioning an "Arduino" which is the blue rectangle in the picture above. When I say Arduino I am referring to an Arduino UNO which is a very common and beginner freindly type of microcontroller.
A microcontroller is a A tiny, self-contained computer on a single chip built to run one specific job inside an everyday device. These devices store and run programs and control hardware through there pins known as 
GPIO Pin they can be programmed to act as inputs (reading signals from sensors or buttons) or outputs (sending low-power electrical signals to control components like LEDs, relays, or motors)

There is a ton of information explaining Arduinos in depth and you can compile your own scrips in the Arduino IDE coding in C++ and sending that code to the Arduino. 
This video is how I learned Arduino and was the first video I watched when getting into electronics Link: https://www.youtube.com/watch?v=tiGw9PQbvrg 


**Glossary**
  
    Voltage 
    the push that makes electricity move, like how hard a AA battery pumps energy into a flashlight to make it light up.

    Amps 
    the amount of electricity being used, which is why a heavy appliance like a kitchen microwave gulps down way more energy than a tiny holiday string light.

    Direct current (DC) is a steady flow of energy that travels in one single path, which is the way power moves from a phone battery directly into the screen to keep it running.
    Alternating current (AC)  is energy that constantly changes direction, which is how power travels from a wall outlet to run a living room television.

    
    
