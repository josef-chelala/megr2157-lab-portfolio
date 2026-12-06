# Final Project Part 2

## Peer Feedback Reflections
### Jack Welch


#### Complements
Jack was kind enough to give some complements. He felt that my explanation was clear and to the point. Although he wondered why I chose the ultrasonic sensor. The reason is honestly because it was the only part of the Arduino kit that I felt could get the job done. Furthermore, he complemented me for using the shelves in my garage to my advantage
#### Concern
The main concern he had about my project was any possible shrinkage of parts that might affect how it matches with other parts. Luckily I designed my project to avoid these possible issues or I was lucky to avoid them on my first try. For the only section that required me to be careful with dimensional accuracy, I ran tests to select the best fit.
#### Enhancement Recommendations
Honestly, the feedback did not provide sufficient guidance to make meaningful improvements. The first recommendation made was that I should try to consolidate the components together which would be helpful for other projects. The problem is that it goes against one of the major points of my project, where I specifically wanted to separate the servo and the sensor to be more flexible and allow people to set it up in different ways. Possibly I didn't make this clearer because the next recommendation after that kind of comes back around to what I was exactly trying to do, by implying I try to make sure the sensor will be in the best location possible for the car to be correctly sensed by ultrasonic sensor. The entire reason the sensor has its own unattached, adjustable and moveable stand was to help mitigate that issue. Other than that, there were no other recommendations for enhancements that I was given.


### Saniyah Wilson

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

#### Test



