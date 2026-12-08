# Final Project Part 2

## Peer Feedback Reflections
### Jack Welch
<img width="2283" height="2954" alt="image" src="https://github.com/user-attachments/assets/38ffafff-c96d-4e15-a03b-bbae005997b5" />

<img width="2168" height="2806" alt="image" src="https://github.com/user-attachments/assets/4c70a46b-c8c0-4489-8446-d744e9c4cae3" />

#### Complements
Jack was kind enough to give some complements. He felt that my explanation was clear and to the point. Although he wondered why I chose the ultrasonic sensor. The reason is honestly because it was the only part of the Arduino kit that I felt could get the job done. Furthermore, he complemented me for using the shelves in my garage to my advantage
#### Concern
The main concern he had about my project was any possible shrinkage of parts that might affect how it matches with other parts. Luckily I designed my project to avoid these possible issues or I was lucky to avoid them on my first try. For the only section that required me to be careful with dimensional accuracy, I ran tests to select the best fit.
#### Enhancement Recommendations
Honestly, the feedback did not provide sufficient guidance to make meaningful improvements. The first recommendation made was that I should try to consolidate the components together which would be helpful for other projects. The problem is that it goes against one of the major points of my project, where I specifically wanted to separate the servo and the sensor to be more flexible and allow people to set it up in different ways. Possibly I didn't make this clearer because the next recommendation after that kind of comes back around to what I was exactly trying to do, by implying I try to make sure the sensor will be in the best location possible for the car to be correctly sensed by ultrasonic sensor. The entire reason the sensor has its own unattached, adjustable and moveable stand was to help mitigate that issue. Other than that, there were no other recommendations for enhancements that I was given.


### Saniyah Wilson
<img width="2057" height="2662" alt="image" src="https://github.com/user-attachments/assets/6963f1ba-d57b-4cf3-8f5c-dd76f2b8ce5a" />


<img width="2087" height="2701" alt="image" src="https://github.com/user-attachments/assets/ded5e8e8-263b-49d8-82ad-1f53687da0a5" />

#### Complements
Saniyah was also nice enough to give me complements. She felt I couldn't have been clearer about my explanation of the problem. Additionally, she also felt that my tolerances looked swell. Lastly, Saniyah felt my most innovative/unique aspect of my design was that I used coding and a sensor to detect the car.

#### Concerns
The one concern she felt about my design was that since I was using FDM materials, that the electronics could possibly melt them. This is an interesting concern, but I did not notice any major heating near the printed parts after coming back to this onnce I finished running all the tests for this project. Including the final runs to test if the entire design worked.

#### Enhancment Recommendation
To start with some context, when this peer feedback presentation occurred, I was still trying to figure out whether it was my code or the power supply for the motor that kept the circuit from working properly. I was 90% certain that it was the power supply that was the culprit, but I still presented that it was possible the code wasn't working as well. Also, because I did not find a replacement power supply in time for the presentation, I was unable to test if the servo was actually working while connected to its attachment and the beam. So for the iteration focus section Saniyah recommended that I get the code working and the attachment tested. While that was understandable advice, it was not really what I needed.


However, in other sections, she really inspired me with a great way to enhance this project. Saniyah suggested that I tried replacing the flag with a light indicator and later to include an indication of a working angle. Once I sat down and really read through her paper, I realized that I could use an LED in combination with the flag to make finding the perfect spot to park much easier.


## Refinement

### New Power Supply
After finding out the original circuit and code was not working, I was confused as to how. Out of frustration, I used AI to add debug code for me that displayed what the sensor was reading. After looking at the serial monitor with the debug code, I realized that the sensor was working fine, but the servo was not following along with the readings. That's when I realized it could have been the power supply that was at fault. After the presentation for part 1 passed, I gave in and decided to use AI again to help me debug the issue. After some tests, I confirmed that it was the power supply. Afterwards, I decided to go to Micro Center to try and see if I could replace it with a new one. 
#### What I Am Looking For
##### Increased Voltage
One thing I wanted to try to look for was a power supply that could supply 6 volts instead of the 5V that the Arduino and the other power supply gave. As I learned in mechatronics, rotational speed and voltage are directly proportional to one another. To reiterate from part 1, the speed of the servo motor is arguably the most important part of this project. The distance of the car and the angle of the flag are directly connected to one another, however, there is an inherent latency caused by the way the sensor and the Arduino works. Furthermore, if the flag doesn't keep up with the code it is sent because it can't move fast enough, that further adds more latency. By increasing the voltage, it helps to decrease this latency. If there is one thing I learned from video games, even a small 10ms delay can make a massive difference when trying to control something. A car is no different, I recommend trying to drive a car in a video game with a large amount of delay.
##### Decreasing Safety Risks
Another thing I wanted was a supply that would not harm me after I modify it to fit my specific use case. Since Micro Center had a limited amount of power supplies that would work for me, and the fact that I am also on a limited budget. That forced my hand to jerry-rig one of their supplies to fit my use case. Current is the main culprit that would kill you at these low voltages, so I had to chose the supply with lowest current. Really, I would at most need only 500 mA because the motor would simply stop moving due to a stall torque at higher amps.
##### Saniyah's Recommendation
As a reminder, Saniyah recommended that I find a longer cord for my project.


#### Found A Winner
In the end, [I found this 1.3A variable power supply](https://www.microcenter.com/product/710639/CPUAC1U1300_Universal_Power_Adapter?iitt=Rf8_RMhWhyULaeighM_-xFYDOFxlOF_7&MccGuid=4DB231AC-D731-446A-8E25-7CC67683918C). There are couple great reasons why I chose it. For one, it allowed me to switch between 5V and 6V. So if it turns out the 6V kills the servo, I have a plan to fall back on with my spare servo motor. Second, it maxes out at 1.3 amps which won't kill me as long as I don't put it directly at my heart. Third, it has overload protection so incase I somehow greatly mess this up it reduces the risk of fire and components breaking. Especially great if I accidentally short circuit its wires on accident. Fourth, its wires are 5 ft long so I have a lot of wiggle room if I need to recut the wires. This also satisfied Saniyah's recommendation for a longer cord. Fifth, it has a USB port, so worst case I could just use that. Lastly, after I found it, a worker at the store told me someone used this exact power supply for their project and it worked. 
#### Setting It Up
All I had to do was snip the tip connected to the wires, carefully cut around the wires, and pull them off. Then I carefully psuhed them into the breadboard. Before actually connecting anything, I used my multimeter to figure which wire was ground. If I didn't I could completely destroy the motor. Once I found it, I used black tape to indicate what it was. 
#### Testing
Testing will be done by running the circuit shown through out part 2. Also, since I couldn't get a working power supply in time for part 1's  deadline with the presentation due to the faulty one I had originally. I went back and used it to run all the tests for the components and code I made in part 1.

### LED Enhancment
Thanks to Saniyah, I was able to come up with a way to more easily park the car in a perfect spot. My idea is that the flag will be the initial indicator to let the driver know that they are getting closer to their desired parking spot. Instead of the parking spot just being a single point in space located at the moment the flag reaches its highest point. Now, the flag at its highest point will represent the beginning of the RANGE of perfect spots to park. Once the range is reached, the LED will stay on as long as the user keeps the car within it. Now, if the user goes past the furthest (or closest to the shelves) part of the range, the LED will start to blink. Only when the user backs up into the range will it turn to a solid color.
#### Why not just used the LED alone?
Think of submarine radars in movies or metal detectors in real life. You can tell when an object gets closer as the beeping sound or the blinking on a screen accelerates its intervals. Focusing on the metal detector, it is easy to imagine overshooting the piece of metal since a constant noise or just the screen staying lit up comes out of no where once you hit the jackpot. Now think of a GPS tracker where it just constantly stays on the screen from start to finish, it is easier to now estimate exactly when to stop on a dime. The flag is the same as the later. It gives a visualization of where you exactly are constantly, and stops right at the top of our familiar clock. 

#### How will I integrate it?
My idea is to create another mount for the LED to attach to. For my setup, I can put it literally right above the highest point of the flag to make it as obvious as possible to see. I just need to modify my code a bit.

### LED Attachment
Since the servo mount worked out so well, I decided to modify it to work with the LED and its wires. Forces will essentially be nonexistent, so worrying about it being perfect is not necessary.
#### Creating the LED Slide On
##### Slimming It Down
Starting off, I created a copy of the original slide on. Then I took large chunks of out it since most of it is unnecessary without any forces being applied. 


<img width="1397" height="1223" alt="image" src="https://github.com/user-attachments/assets/4261b9d2-5b4c-422c-bbac-7ec1dca11e6e" />


<img width="1083" height="1199" alt="image" src="https://github.com/user-attachments/assets/e0c9de8d-48f1-4e73-8295-3186486931ee" />

##### Simplifying the Cylinder
Again since forces are a non issue, I decided to simplify the cylinder that juts out of the slide on. To do so, I simply created a half circle that aligned with the side of the mini wrap around. and cut out any excess material behind it


<img width="1271" height="1167" alt="image" src="https://github.com/user-attachments/assets/1d5a6e63-2e99-4c5d-91d7-38200105b04a" />
<img width="1117" height="1305" alt="image" src="https://github.com/user-attachments/assets/71d64125-c6c3-411e-ad26-065e442cdcb2" />

##### Filling in the Holes and Curved Indent
With the previous change, the curved indent is no longer necessary. Additionally, I want to create new screw holes. So I filled all of those in.


<img width="1341" height="833" alt="image" src="https://github.com/user-attachments/assets/e0d5f244-ff42-4919-b86b-083af5f1b40d" />

##### Adding New Screw Holes 
Lastly, I added the new screw holes I will use to mount it to the bar. I simply did it by aligning them with the center of the half circle.


<img width="1557" height="867" alt="image" src="https://github.com/user-attachments/assets/9ad3fcfe-1f03-42fb-835b-decd1847ed35" />

##### Final Result 
<img width="1399" height="943" alt="image" src="https://github.com/user-attachments/assets/ae77e54f-1238-45de-be78-52ac8c8e500c" />

#### Creating the LED Locking Arm
My approach is the same with the LED slide on, I will modify the original locking arm to work with the LED slide on.
##### Cutting the Cylinder
Now, I cut out the cylinder of the arm to match the new slide on. 


<img width="999" height="1143" alt="image" src="https://github.com/user-attachments/assets/a35ba7dd-dc55-4974-9c1d-82b5122f2f0f" />


<img width="917" height="1097" alt="image" src="https://github.com/user-attachments/assets/9710fe18-7cc1-40b8-a5bc-64281dd5908c" />

##### Adding the LED Slot
My solution to attach the LED to this is to push the anode and cathode of LED through two slots. To lock it in place and connect it to the circuit, I will then connect them to female wires on the other side. To create the slots, I first created a rectangle that I set to 4.5mm because the females were 2.5mm thick. This was to ensure they have enough room to connect without interference. Next, after measuring the distance between the cathode and anode of a fresh LED, I found they were about 2mm away from one another. With that in mind, I then created two 1.5mm holes, each 1.5mm from the vertical center of the rectangle and aligned horizontally at the center. 


<img width="1603" height="937" alt="image" src="https://github.com/user-attachments/assets/45d3ea6f-e450-4f6f-abc4-5aebc74eb78c" />

###### Extrusion
Then I extruded it to be aligned with the inner surface of the arm. Leaving a little space because I want the make sure that the female wires lay a little bit on the leftover edge and on the slide on surface to make it a bit more stable


<img width="1335" height="1321" alt="image" src="https://github.com/user-attachments/assets/63c20377-8dc6-4a01-a0d7-e1a2cff0bcf9" />
##### Filling in the Holes and Adding In New Ones
For the last step, I simply filled in the old leftover screw holes. Then I created the new screw holes that aligned with the ones with the LED slide on.


<img width="1595" height="837" alt="image" src="https://github.com/user-attachments/assets/62a5be2b-55e2-43b8-a7f0-426b207b059f" />


<img width="1917" height="1075" alt="image" src="https://github.com/user-attachments/assets/f514e3f4-80a8-4956-b3e2-bfbbcd9db95f" />

##### Final Result
<img width="1491" height="861" alt="image" src="https://github.com/user-attachments/assets/b0fa6584-0c57-4786-895d-6a9073182376" />

#### Setting Up the Print
##### Orentation
For this print, I decided to keep the orientation the exact same as the servo's attachment since it worked for that one. To reiterate, the flat side of the arm keeps the curves and holes clean and accurate. While laying it on the wrap around will allow the wrap around to have dimension accuracy to ensure it will fit on the bar correctly. 


<img width="1285" height="807" alt="image" src="https://github.com/user-attachments/assets/a5bec7f4-8ef2-4045-87bb-262b4d38fc68" />
##### Infill and Walls
I also kept gyroid the same. However, this time I dropped the infill percentage to 30% and the number of walls to 2. The reason is that this thing isn't going to be experiencing any forces. It is a complete waste of materials and print time to set them the same as the other components. Now, there is still the same amount of force that will be applied by the screw. However, I found a way to fix that. PrusaSlicer allows you add shapes to imported models that allow specific sections to have different settings. To make sure that the screw holes would not break, I added several cylinders at the hole with a 100% infill modifier. This can be seen below:


![Inserted Picture](gif/Addedinfill_lossless_alpha.webp)


<img width="1279" height="1191" alt="Postinfill" src="https://github.com/user-attachments/assets/7203a3a3-acae-4c63-b6c1-d4147af15a5c" />


<img width="899" height="947" alt="addedinfill" src="https://github.com/user-attachments/assets/e721bb04-4ccc-4b7f-a217-adf52afe36f4" />


<img width="1403" height="513" alt="Postinfill2" src="https://github.com/user-attachments/assets/34a274f2-6b17-4ed0-8706-8524aa2a8765" />
##### The Rest of the Settings Were Kept the Same
Everything else was kept the same. I still the screw holes that are force to be printed vertically to come out well, so I left the .15mm structural layer setting. Additionally, I kept the supports as organic. Lastly, I still kept the brim setting to make sure it would not warp.


#### Printing
<iframe width="560" height="315" src="https://www.youtube.com/embed/gs2-YzPL0cA?si=Wnd9Ym5Xt29npVyz" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

#### Partially Testing




### LED Code
Now that everything on the physical side is finally setup, I just need to add the last bit of code, well, on my end at the least. As I did in part 1, the code has sources I used at the start and almost every line explain what the code does. In summary, the sensor shoots out an audio signal from the transmitter, this signal then bounces off an object back to the receiver. These two points in time are sent to the Arduino that then calculates using the speed of sound the distance the signal went. The Arduino then equates the distance found from 13ft to 3.55ft to it respective angle from 170 degrees to 0 degrees (in the real world more like 260 degrees to 90 degrees on a unit circle). This angle is then sent to the servo for it to rotate to. However, this happens continuously, so as the car moves forward or backward the entire code will keep the servo moving along with it until the sensor cannot find the car or the car gets too close. Now in addition, as the sensor finds the car within the range of 3.55ft to 3.2ft, the LED lights up and stays on. If the user gets closer than 3.2 ft, then the LED starts to blink, letting them know they are now way to close and need to back up.


```cpp
/*
Arduino parking indicator


How I was able to get the sensor to get distances for my use case
Isaac100 HC-SR04: https://projecthub.arduino.cc/Isaac100/7cabe1ec-70a7-4bf8-a239-325b49b53cd4

Spec Sheet I used for HC-SRO4
https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf

Spec Sheet and Selling Website I used to inform how to use SG90 Servo to its extremes:
https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf
https://www.thingbits.in/products/sg90-micro-gear-servo-motor

From examples given with the Arduino IDE Program
Servo Knob: https://github.com/arduino-libraries/Servo/blob/master/examples/Knob/Knob.ino
Blink Without Delay : https://docs.arduino.cc/built-in-examples/digital/BlinkWithoutDelay/
pulseIn: https://docs.arduino.cc/language-reference/en/functions/advanced-io/pulseIn/


Further includes code that I learned from Mechatronics I, including documentation from examples the Professor gave

I did use AI to just more easily know what the readings the sensor was getting to debug
*/
#include <Servo.h>  // Includes the library for controlling the servo.

Servo myServo;  // Creates a servo object.

int trigPin = 8;   // Sensor trig pin
int echoPin = 7;   // Sensor echo pin
int servoPin = 9;   // Servo pin
int ledPin = 10;   // LED pin

// below is in feet
float safedis = 13.0;   // Max distance of sensor according to sensor spec sheet in feet
float maxdis = 3.55;  // Max safe distance to park car without garage door hitting car (shortened further for safety)
float mindis = 3.2;  // Minimum distance to park car, past this and LED blinks


bool blinking = false; // stops or allows LED from blinking
int ledState = LOW; // Variable for state of LED
unsigned long previousMillis = 0; // Time when LED changed, thanks to Mech I
unsigned long blinkInterval = 250; // Time in milliseconds between LED changes.

void setup() {  
  Serial.begin(115200);    // Starts the Serial Monitor at 115200 baud, recommended in class for more accurate readings

  pinMode(trigPin, OUTPUT);  // Allows the Arduino to trigger the sensor.
  pinMode(echoPin, INPUT);  // Allows the Arduino to read the echo.
  pinMode(ledPin, OUTPUT);  // Allows the Arduino to control the LED.
  digitalWrite(ledPin, LOW);  // Starts with the LED off.

  myServo.attach(servoPin);  // Connects the servo object to pin 9.
  myServo.write(170);  // Starts the flag at 170 degrees.
}

void loop() { 
  // Send pulse to the sensor. Massive Help from user Isaac100
  digitalWrite(trigPin, LOW);  // Makes sure the trigger starts LOW.
  delayMicroseconds(2);   // Waits 2 microseconds.
  digitalWrite(trigPin, HIGH); // Starts the trigger pulse.
  delayMicroseconds(10);    // Keeps the trigger HIGH for 10 microseconds.
  digitalWrite(trigPin, LOW);  // Ends the trigger pulse.

  
  unsigned long duration = pulseIn(echoPin, HIGH); // Measure the echo using the technique in Isaac100's HC-SR04 example.

  if (duration != 0) {  // Only runs if an echo is found
    // Distance formula take from Isaac100 example:
    float distanceCm = duration * 0.0343 / 2; // Turns echo reading into distance in centimeters
    float distance = distanceCm / 30.48; // I added this this make it easier with my measuring tools

    // Heavy influence from the arduino IDE Servo Knob example that shows the idea of scaling an input:
    float dispast = distance - maxdis;  // distance beyond the stop point
    float disrange = safedis - maxdis;  // Range of movement
    float ratio = dispast / disrange; // angle conversion ratio for servo
    float angle = ratio * 170; // Based on ratio it equates certain distances to an angle

    if (angle < 0) { // Stops the serco from trying to go past 0
      angle = 0;       
    }
    if (angle > 170) {   // Stops the serco from trying to go past 170
      angle = 170;  
    }

    myServo.write(angle); // Moves the servo to the angle

  
    if (distance < mindis) {  // When car goes past the minimum distance, makes sure LED is blinking
      if (blinking == false) {  // SKips if LED is already blinking
        blinking = true;
        ledState = HIGH; 
        digitalWrite(ledPin, ledState); // Turns the LED on
        previousMillis = millis();   // Starts the blink timer
      }
    }
    else if (distance <= maxdis) { // When the car is between the min and max distances
      blinking = false; // makes sure the LED isnt blinking
      ledState = HIGH;  // Makes sure LED is on
      digitalWrite(ledPin, ledState);// Turns the LED on
    }
    else {  // When the car is behind the max distance
      blinking = false; // makes sure the LED isnt blinking
      ledState = LOW; // Makes sure LED is off
      digitalWrite(ledPin, ledState); // Turns the LED off
    }

    // Needed help from ChatGPT in this section when I was trying to debug, I got it mostly working 
    // but this allows me to more easily tell what is happening
    Serial.print("Distance: ");    // Prints the distance label.
    Serial.print(distance, 3);     // Prints the distance to three decimal places.
    Serial.print(" ft | Echo: ");  // Prints units and the echo label.
    Serial.print(duration);        // Prints the raw echo time.
    Serial.println(" us");         // Prints microseconds and starts a new line.
  }
  else {                            // The sensor did not receive a complete echo.
    Serial.println("NO ECHO");      // Reports the missing reading.
  }
  // With no echo, keep the previous servo position and LED mode.

  // Adapted example codes with examples Professor gave in Mech I class
  unsigned long currentMillis = millis();                // Get the current time in ms.
  unsigned long timePassed = currentMillis - previousMillis; // Time since last LED change.

  if (blinking == true) { // When the car is too close, this blinks the LED
    // More help by merging professor example codes and IDE example code
    if (timePassed >= blinkInterval) { // Check if 250 ms have passed
      previousMillis = currentMillis; // To indicate when LED last changed
      if (ledState == LOW) { // If the LED is off, it turns it on
        ledState = HIGH;               
      }
      else {  // If the LED is off, it turns it on
        ledState = LOW; 
      }
      digitalWrite(ledPin, ledState); // Sets the LED to turn on and off
    }
  }

  // Spec sheet indicates to use higher than 60ms delay
  delay(65);  // Waits 65 ms before starting another measurement, debugging showed 65 was better
}
```
#### Testing the Code
The following video uses the above code I made. While its main overall goal seems to work, there are clearly some issues. 

<iframe width="560" height="315" src="https://www.youtube.com/embed/_A4nvFK2JMM?si=rb8y7x48H_tmhdom" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Issue 1
For one, the sensor only seems to briefly sense the car at about 8-10 ft away and only begins to consistently sense the car until about 6.5-6.8 ft away. However, the spec sheet for the sensor states that it should be able to reach 13ft away. So why does it only start to really work at about half its rated difference. This where the cracks start to show for the ultrasonic sensor.
###### What is wrong with the ultrasonic sensor?
The problem with the ultrasonic sensor is that it has a wide range of ways for the max distance it can measure to drop. Even just little variables like humidity and temperature can affect it. Looking at the spec sheet I linked in my code for the sensor I used, it recommends that the object being measured are at least 5.38 sq ft.... of a smooth surface. One look at most peoples cars show that that is a very rare thing to have. Code can help mitigate this a bit as will be shown, but it will not completely solve the issue. Also, keep in mind this is a very cheap and low quality version of a more professional sensor.

##### Issue 2
As seen when I parked within the range that the light is suppose to stay on, it seemed to turn off a little bit at the start and then suddenly get a little out of control. When using the serial monitor, I found that sometimes the distance being measured was rapidly changing at a range of about 3.5 inches. Looking at the specs again, it is expected for the distance measured to change randomly a bit, however, at only a small 3mm range. That is a 85mm increase. This is were the cracks for my understanding of how circuits work starts to show.
###### What is wrong with me?
The simple fact is that I am only a novice at most with circuits. I am certain that there is some sort of interference causing such a significant variation in measurements at only 3ft. However, I just do not know where to go from here to try and figure out why this is an issue. Additionally, I have absoutely no time left to even try to learn it if I even had a chance. Honestly, I am just glad it partially works at this point.

##### Issue 3
Notice that even after the car is within the consistent range, there seems to be really strange jittering as the car gets closer. While the sensor might explain some of the more extreme jolts, it may not actually be completely to blame for it. This is actually where the cracks for the SG-90 servo I used starts to show.
###### What is wrong with the servo?
One thing that I noticed is that it seemed to have far less jitters when the flag was being raised vs lowered. My gut feeling was that for the down turn, the gravity was the cause of this increase in jitter. Other than that, I simply could not figure out why. The explanation I did find took a long chatting and testing with ChatGPT. I want to repeat to make this explanation perfectly clear, this was heavily informed by the use of AI to test and figure what possible issues this the servo could be doing to exaggerate. As it turns out, other than code, there could be two hardware issues with the servo. For one, it could be the concept of gear backlash. Where the small gaps between the servos internal gears allowed for unwanted movements during small rotational adjustments. Another possibility is the fact that since the SG90 is a very cheap servo, its internal servo controller could be why some test it ran showed that it struggled with maintaining smooth movement at low rotational speeds, although it handled large, fast rotations like what was seen in the first testing video I made for the flag.

### What Can Improve the Performance?
#### Upgrading the Components
The most obvious change to make is to simply upgrade the sensor and the servo. The servo is still a great choice for this use case, but the SG90 is really cheaply made servo for fun projects and not serious projects. The sensor itself would be best to just change to a different component. One such component is one I learned in mechatronics, called the LiDAR sensor. It essentially works and acts the same as a ultrasonic sensor, except it uses light. Understanding even the basic physics of light will instantly tell you that it will have no latency and have less problems bouncing off objects then sound. Additionally, [soundwaves disperse the furter it goes on (including the way back), but light will just stay in a straight line and come right back.](https://www.sense-the-world.com/tech-hub/11479.html) 

#### Using AI to Make Better Code
Before I go further, I did end up using AI to completely revamp the following code but I will not use it for the final video. At this point, I feel as though that I needed to somehow make this code more efficient or work better, else I would just not be satisfied with the 50+ hours I have put into this. Timing is essential for this project to work correctly, so reducing any delays can be beneficial to the product, even at a fraction of a second. As I stated, I honestly have very little experience with using an Arduino so I really can't increase the efficiency further or fix some of the issues I pointed out. After spending way too long on this code and the project overall, I decided that it would be fair for me to use AI to revamp it to see how far it can be taken. I decided to use ChatGPT, and I had a long discussed about what I wanted: mainly for the code to be more efficient, to make the flag jitter less while rotating, and to try to reduce the fluctuations with the sensor's readings. In return, well, it did a lot and I can only understand some of it. The most obvious difference is that it sorted and grouped the code based on the specific function a section of the code was to be used for. Doing so with titles and custom void functions. Next, I noticed that it skipped over certain parts of my code such as converting the echo responses into units of measurements Then additionally made the entire debug section optional with a variable at the start of the code to turn it on and off. Also, it included another Arduino package (like the servo package) that seemed to add more efficient functions, variable types and maybe even more raw ways for the Arduino to run its code. For example, it seems to use uint32_t and uint8_t as variable types to make storage and usage of the code more efficient. Lastly, after a deeper discussion on fixing the jitter and fluctuations, it later added a smoothing function for the servo and little techniques to make sure certain sensor readings are valid. These are all things I never would have come up with on my own, and it completely blew my mind once it was all said and done. In my opinion think it made everything run a bit more efficient with a slight decrease in delay, but I known certainly it did succeed in helping the flag to move smoother and let the sensor record a little better.

##### Code ChatGPT Outputted
```cpp
#include <Arduino.h>  // Provides Arduino pin, timing, and serial functions.
#include <Servo.h>    // Provides servo motor control.

#define DEBUG 1       // 1 enables Serial Monitor; 0 removes debugging code.

Servo myServo;        // Creates the servo control object.

// -------------------- Pin assignments --------------------
const uint8_t trigPin  = 8;  // Sends the ultrasonic trigger pulse.
const uint8_t echoPin  = 7;  // Receives the ultrasonic echo pulse.
const uint8_t servoPin = 9;  // Sends position commands to the SG90.
const uint8_t ledPin   = 10; // Controls the stop/warning LED.

// -------------------- Timing (microseconds) --------------------
const unsigned long measurementIntervalUs = 65000UL; // 65 ms between triggers.
const unsigned long servoIntervalUs = 20000UL;        // 20 ms between servo steps.
const unsigned long echoTimeoutUs = 26000UL;          // Maximum echo wait: 26 ms.
const unsigned long blinkIntervalUs = 250000UL;        // 250 ms ON/OFF: 2 Hz.

// -------------------- Distance endpoints --------------------
// Echo times assume a speed of sound of 343 m/s.
const uint16_t minEchoUs   = 6309;  // About 3.55 ft: servo reaches 0 degrees.
const uint16_t maxEchoUs   = 23104; // About 13 ft: servo reaches 170 degrees.
const uint16_t blinkEchoUs = 5687;  // About 3.20 ft: blinking threshold.
const uint16_t echoRangeUs = maxEchoUs - minEchoUs; // Span used for interpolation.

// -------------------- Servo settings --------------------
const uint8_t maxServoAngle = 170; // Maximum nominal servo angle.
const uint8_t ledAngleLimit = 3;   // Bypass smoothing in the final 3 degrees.
const int minPulseUs = 544;        // Existing nominal 0-degree pulse width.
const int maxPulseUs = 2296;       // Existing nominal 170-degree pulse width.
const int pulseRangeUs = maxPulseUs - minPulseUs; // Servo pulse-width span.
const uint8_t smoothSteps = 3;     // Split upward movement into three commands.

// -------------------- Timing state --------------------
unsigned long lastMeasurementUs; // Time the last measurement began.
unsigned long lastServoUs;       // Time of the last smoothing step.
unsigned long triggerTimeUs;     // Time the trigger pulse ended.
unsigned long echoStartUs;       // Time the echo pin first went HIGH.
unsigned long lastBlinkUs;       // Time the LED last changed during blinking.

// -------------------- Servo state --------------------
int currentPulse = maxPulseUs; // Most recently commanded pulse, not measured position.
int targetPulse = maxPulseUs;  // Desired pulse calculated from the sensor.
uint8_t stepsRemaining = 0;    // Number of pending smoothing steps.

// -------------------- LED state --------------------
enum LedMode {                 // Defines the three possible LED modes.
  LED_OFF,                     // Farther than 3.55 ft.
  LED_SOLID,                   // Approximately 3.20 to 3.55 ft.
  LED_BLINK                    // Closer than approximately 3.20 ft.
};
LedMode ledMode = LED_OFF;     // Starts with the LED off.
bool ledState = false;        // Tracks the actual commanded LED output.

// -------------------- Sensor state --------------------
enum EchoState {               // Defines the stages of a measurement.
  IDLE,                        // Waiting to start a new measurement.
  WAITING_FOR_RISE,             // Waiting for the echo pin to go HIGH.
  WAITING_FOR_FALL              // Waiting for the echo pin to return LOW.
};
EchoState echoState = IDLE;    // Starts with no measurement in progress.

#if DEBUG                     // Include these variables only in debug mode.
unsigned long reportDuration = 0; // Stores the raw echo duration for printing.
bool reportPending = false;       // Indicates that a new report is ready.
#endif                        // End of debug-only variables.

// Explicit declaration ensures Arduino sees the custom enum type first.
void setLedMode(LedMode newMode, unsigned long now);

// -------------------- Servo output --------------------
void setServoPulse(int pulse) { // Sends a new pulse width when needed.
  if (pulse != currentPulse) {  // Avoids repeating an unchanged command.
    myServo.writeMicroseconds(pulse); // Commands a finer-resolution position.
    currentPulse = pulse;       // Remembers the most recent command.
  }
}

// -------------------- LED mode --------------------
void setLedMode(LedMode newMode, unsigned long now) {
  if (newMode == ledMode) return; // Do not reset the timer if the mode is unchanged.
  ledMode = newMode;             // Stores the newly selected mode.
  lastBlinkUs = now;             // Resets the blinking timer on a mode change.
  ledState = (ledMode != LED_OFF); // Starts solid or blinking mode with LED on.
  digitalWrite(ledPin, ledState ? HIGH : LOW); // Applies the new LED output.
}

// -------------------- Process a valid echo --------------------
void processEcho(unsigned long duration, unsigned long now) {
#if DEBUG
  reportDuration = duration; // Saves the original, unclamped measurement.
  reportPending = true;      // Schedules a serial report after the measurement.
#endif

  // Select LED mode before clamping the distance for servo control.
  if (duration < blinkEchoUs) {         // Below about 3.20 ft.
    setLedMode(LED_BLINK, now);         // Warns the driver that the car is too close.
  } else if (duration <= minEchoUs) {   // About 3.20 to 3.55 ft, inclusive.
    setLedMode(LED_SOLID, now);         // Indicates the intended stopping zone.
  } else {                             // Farther than about 3.55 ft.
    setLedMode(LED_OFF, now);           // Leaves the LED off during approach.
  }

  // Clamp only the servo calculation to its operating range.
  if (duration < minEchoUs) duration = minEchoUs; // Hold 0 degrees when closer.
  if (duration > maxEchoUs) duration = maxEchoUs; // Hold 170 degrees when farther.
  uint32_t offset = duration - minEchoUs; // Distance above minimum in echo units.

  // Convert echo time to the nearest whole nominal degree for the smoothing rule.
  uint8_t angle = (offset * maxServoAngle + echoRangeUs / 2) / echoRangeUs;
  // Convert echo time directly to pulse width, retaining finer position resolution.
  targetPulse = minPulseUs + (offset * pulseRangeUs + echoRangeUs / 2) / echoRangeUs;

  if (angle <= ledAngleLimit) { // Reaching the final 3 nominal degrees.
    stepsRemaining = 0;        // Cancels any unfinished smoothing steps.
    setServoPulse(targetPulse); // Commands the stop-area position immediately.
    return;                    // Skips ordinary movement smoothing.
  }

  if (targetPulse < currentPulse) {    // Decreasing angle raises the flag.
    stepsRemaining = smoothSteps;     // Schedules three upward position updates.
    lastServoUs = now - servoIntervalUs; // Makes the first step due immediately.
  } else {                             // Lowering the flag, or holding position.
    stepsRemaining = 0;                // Cancels pending smoothing.
    setServoPulse(targetPulse);        // Commands the new position directly.
  }
}

// -------------------- Non-blocking ultrasonic measurement --------------------
void updateSensor(unsigned long now) {
  if (echoState != IDLE && now - triggerTimeUs >= echoTimeoutUs) {
    echoState = IDLE; // Abandons an incomplete measurement after 26 ms.
#if DEBUG
    reportDuration = 0;   // Zero marks a missing echo, not zero distance.
    reportPending = true; // Requests a NO ECHO message.
#endif
    return; // Retains the last valid target and LED mode.
  }

  switch (echoState) { // Runs the appropriate stage without waiting in a loop.
    case IDLE: // No measurement currently active.
      if (now - lastMeasurementUs >= measurementIntervalUs &&
          digitalRead(echoPin) == LOW) { // Time for a new trigger, echo line idle.
        lastMeasurementUs = now;         // Records this measurement's start time.
        digitalWrite(trigPin, LOW);      // Ensures the trigger starts LOW.
        delayMicroseconds(2);            // Gives the trigger a clean LOW period.
        digitalWrite(trigPin, HIGH);     // Begins the ultrasonic trigger pulse.
        delayMicroseconds(10);           // Holds HIGH for the required 10 us.
        digitalWrite(trigPin, LOW);      // Ends the trigger pulse.
        triggerTimeUs = micros();       // Records when the echo wait began.
        echoState = WAITING_FOR_RISE;    // Advances to the next measurement stage.
      }
      break; // Returns control to the other tasks.

    case WAITING_FOR_RISE: // Looking for the start of the echo pulse.
      if (digitalRead(echoPin) == HIGH) { // Detects the rising edge.
        echoStartUs = micros();          // Records the pulse start time.
        echoState = WAITING_FOR_FALL;    // Advances to the falling-edge stage.
      }
      break; // Returns control while waiting for the echo.

    case WAITING_FOR_FALL: // Looking for the end of the echo pulse.
      if (digitalRead(echoPin) == LOW) { // Detects the falling edge.
        unsigned long duration = micros() - echoStartUs; // Calculates pulse width.
        echoState = IDLE;               // Marks the measurement as complete.
        if (duration > 0) processEcho(duration, micros()); // Uses a valid duration.
      }
      break; // Returns control to the other tasks.
  }
}

// -------------------- Smooth upward motion --------------------
void updateServo(unsigned long now) {
  if (stepsRemaining == 0) return; // No smoothing movement is scheduled.
  if (now - lastServoUs < servoIntervalUs) return; // Wait until the next 20 ms step.
  lastServoUs = now; // Records the time of this step.
  int difference = targetPulse - currentPulse; // Calculates the remaining movement.
  int nextPulse = currentPulse + difference / stepsRemaining; // Takes one step.
  stepsRemaining--; // Counts one completed step.
  if (stepsRemaining == 0) nextPulse = targetPulse; // Reaches the exact target.
  setServoPulse(nextPulse); // Commands the new intermediate position.
}

// -------------------- Non-blocking LED blinking --------------------
void updateLed(unsigned long now) {
  if (ledMode != LED_BLINK) return; // Solid and off modes require no blinking.
  if (now - lastBlinkUs >= blinkIntervalUs) { // Checks if 250 ms have elapsed.
    lastBlinkUs = now; // Restarts the timer for the next transition.
    ledState = !ledState; // Toggles the LED between on and off.
    digitalWrite(ledPin, ledState ? HIGH : LOW); // Applies the new LED output.
  }
}

// -------------------- Debug-only serial monitoring --------------------
#if DEBUG
void updateSerial() {
  if (!reportPending || echoState != IDLE ||
      Serial.availableForWrite() < 48) return; // Print only when idle, with buffer room.
  reportPending = false; // Marks the pending report as handled.

  if (reportDuration == 0) { // Checks for a missing echo.
    Serial.println(F("NO ECHO | Holding last indication")); // Prints the warning.
    return; // Avoids showing a false zero-foot distance.
  }

  // Round the measured distance to thousandths of a foot, using integers.
  unsigned long distance1000 = (reportDuration * 1715UL + 1524UL) / 3048UL;
  Serial.print(F("Distance: "));    // Prints the distance label from flash memory.
  Serial.print(distance1000 / 1000); // Prints the whole number of feet.
  Serial.print('.');                // Prints the decimal point.
  unsigned long fraction = distance1000 % 1000; // Extracts three decimal places.
  if (fraction < 100) Serial.print('0'); // Pads a missing hundreds digit.
  if (fraction < 10) Serial.print('0');  // Pads a missing tens digit.
  Serial.print(fraction);           // Prints the fractional part of the distance.
  Serial.print(F(" ft | Echo: "));   // Prints units and the echo label.
  Serial.print(reportDuration);      // Prints the raw echo time for troubleshooting.
  Serial.println(F(" us"));          // Prints microsecond units and a newline.
}
#endif // Excludes the entire serial function from non-debug builds.

// -------------------- Setup: runs once --------------------
void setup() {
#if DEBUG
  Serial.begin(115200); // Starts serial communication at the selected baud rate.
  Serial.println(F("Parking Indicator Initialized")); // Prints a startup message.
#endif
  pinMode(trigPin, OUTPUT); // Configures the trigger pin to send signals.
  pinMode(echoPin, INPUT);  // Configures the echo pin to receive signals.
  pinMode(ledPin, OUTPUT);  // Configures the LED pin as an output.
  digitalWrite(trigPin, LOW); // Starts with the trigger inactive.
  digitalWrite(ledPin, LOW);  // Starts with the LED off.
  myServo.attach(servoPin);   // Connects the servo object to D9.
  myServo.writeMicroseconds(maxPulseUs); // Starts the flag at nominal 170 degrees.
  lastMeasurementUs = micros() - measurementIntervalUs; // Makes first trigger due.
  lastServoUs = micros(); // Initializes the servo update timer.
}

// -------------------- Main loop: repeats continuously --------------------
void loop() {
  updateSensor(micros()); // Checks for a new measurement or an echo edge.
  updateServo(micros());  // Performs an upward smoothing step when due.
  updateLed(micros());    // Updates blinking without interrupting measurements.
#if DEBUG
  updateSerial();         // Prints a pending measurement when safe to do so.
#endif
}
```

#### Video of Assisted Code
<iframe width="560" height="315" src="https://www.youtube.com/embed/026mbVc0J4o?si=v-A4HZzSw6lWgjGD" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

##### What Changed
Clearly, the sensor begins to notice the car sooner, and it seems the range that it continuously senses the car is now around 8.5-9ft. For this video it seemed to be a bit jumpy (especially with the random spike while stationary), but it still was overall smoother. When running other tests directly one to one, the smoothness was far more apparent. The difference in overall delay is something that can be incredibly difficult to measure since I can not make the car move fast at a constant rate. Additionally, the randomly, varying distance issue seems to be a bit there. So while I feel it did help with the delay a bit, it wasn't significant.



## Assembly
### Sensor Stand
<iframe width="560" height="315" src="https://www.youtube.com/embed/VBQueB4dQzw?si=NlX6yokhmEwS5asM" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Servo Attachment
<iframe width="560" height="315" src="https://www.youtube.com/embed/RZLSCED1gh4?si=TxSKDng79HllOMa9" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### LED Attachment
<iframe width="560" height="315" src="https://www.youtube.com/embed/qbVbfUp1bfA?si=wLiWAp0KEsdW6GUZ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


### Circuit Wiring  
<img width="1923" height="1297" alt="image" src="https://github.com/user-attachments/assets/5c4988f7-7dad-4d8f-b9e4-990a3a9183ba" />


<iframe width="560" height="315" src="https://www.youtube.com/embed/m_Esbq5WVRQ?si=V0Lek0Xf1OlycNNY" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
## Presentation Slide
![Inserted Picture](gif/Project_Presentation.webp)
## Final Video
<iframe width="560" height="315" src="https://www.youtube.com/embed/wDkMoqs4YlQ?si=vOJsO1PZNVGl-irG" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
