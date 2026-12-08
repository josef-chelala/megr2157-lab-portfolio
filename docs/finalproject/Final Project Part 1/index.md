# Final Project Part 1

## Research


### Spiral Design Process
[The Spiral Design Process is an iterative, risk-driven approach where a project repeatedly moves through planning, risk analysis, engineering, and evaluation rather than trying to create the final solution in one attempt. Barry Boehm's original Spiral Model emphasizes identifying and reducing the most important risks during every cycle](https://www.cs.kent.edu/~jmaletic/cs63902/Papers/boehm1988.pdf). For the first part, planning establishes the objective of the current iteration, requirements, constraints, resources, and what needs to be accomplished next. Next, risk analysis identifies uncertainties or possible failures and explores ways to reduce them before investing too much time. Then, Engineering involves designing, modeling, manufacturing, and testing a prototype. Lastly, Evaluation compares the result with the original requirements and feedback, revealing what should change during the next cycle. This repeated structure allows each prototype to become progressively more complete and less risky. For this project, I could use each spiral to test one uncertain feature before committing to the full prototype. For example, if my design uses a FDM press fit, I could first manufacture a small tolerance test. I would evaluate its fit, modify the dimensions or print settings, and then begin another spiral. This approach would reduce wasted material and let testing evidence guide the final design. 


### FDM anisotropic
FDM creates parts by depositing plastic filament as individual lines of material and stacking those lines layer by layer. Because the lines are continuous while neighboring lines and layers depend on bonding with one another, the finished part does not have identical mechanical properties in every direction, which is called anisotropy. Throughout this semester, we learned that FDM polymers shows that build orientation and raster direction significantly affect tensile strength and stiffness, with the bonding of the layers of often creating the greatest weakness in specific directions. This matters if my prototype contains a clip, bracket, hook, hinge, or other part that experiences bending or pulling. If the main load tries to separate printed layers, the component could fail sooner than the same geometry oriented so the filament paths run along the load. Therefore, I would orient important FDM parts so major forces act mainly along the deposited roads rather than pulling layers apart. Other ways we learned in class include increasing wall layers, improving part thickness around stressed areas, using smaller layer heights where appropriate, increasing bonding through suitable extrusion temperatures, and adjusting raster direction or infill. As we learned, choices like orientation and layer height can greatly improve mechanical performance. Anothery way is that material choice is also important because different thermoplastics have different toughness and layer bonding behavior. While anisotropy is mostly a disadvantage, I can orient filament paths to reinforce the directions in which the prototype needs the greatest strength.


### SLA Shrinkage
SLA resins shrink because resin molecules move closer together as they crosslink during curing. It is important to sperate the changes in volume caused by curing from the dimensional error measured on a finished part. As I have learned in class, curing shrinkage has about a 3–11% range. But I never had the chance to confirm this since I simply used test coupons to figure out how to work around the overall dimensional changes with SLA. Using online research as a substitute, [Formlabs reports that](https://formlabs.com/products/grey-resin/) its Form 4 Grey V5 resins are can achieve up to ±0.15% XY dimensional tolerance under its stated printing conditions. Formlabs also notes that orientation affects dimensional accuracy and that parts printed directly on the build platform generally show less warpage and shrinkage (I wish I learned that for Lab 11). This also shows that resin formulations can therefore behave differently rather than sharing the 3-11% range. What this would mean for an assembled prototype, I would need to avoid designing important connection points with nominal sizes. What I would do is print a small coupon test first simulating my design, measure it with calipers, then adjust the dimensions in CAD.


### Laser Cut kerf
Kerf is the width of material removed by the laser beam during a cut. Because material disappears on both sides of the laser, not taking this into account can make an outside part slightly smaller and an internal opening slightly larger than the CAD geometry. If one thing I learn from lab 9, is that kerf is not one fixed value. Tt changes with material (even the between the exact same material), thickness, focusing, optics, power, speed, and the particular machine. For example,[ the Epilog Fusion Pro spec sheet](https://support.epiloglaser.com/laser-machine/fusion-pro/tech-specs/) states that it has a range of 0.1–0.5 mm for its kerf, but it also notes that lens choice and material thickness affect kerf characteristics. Just like for the other methods of manufacturing, I could make a kerf test coupon in the exact material I intend to use like we did for lab 9. Then I could measure the coupon and then adjust  the CAD geometry or cutting to fit the kerf. Kerf compensation directly affects whether an assembly is loose, sliding, or press-fit. Testing it early would improve joint strength and dimensional accuracy while preventing an entire laser-cut assembly from needing to be remade because every slot is slightly incorrect.


### Avoidance as an Alternative
As will be seen, I quickly realized that my project would likely need to take a significant amount of testing and time to get everything perfect if I tried to solely use snap fits or other dimensionally accurate dependent techniques with the FDM and Laser cutting I planed to use. So how can I reduce the amount of time and resources that would require testing, and how to ignore dimensional inaccuracies and problems like kerf? The best way is to simply try to avoid designs that would require such rigorous testing and use connections for parts that simply allow these issues to be ignored. Coming back to this at the end of my project, the big savior for my project was the use of screws. In one way, since both the filament and wood I used were relatively "soft", I did not have to perfectly align nor perfectly size some components or the holes for the screws. I can just make the hole position nominal and make its diameter a fraction of the screws diameter, then force the screw in tight. Additionally, the servo really does not cause an immense force on what it is attached to while turning, so, I could simply overshoot the tolerances slightly in parts that need little restriction in movement, while simply leaving the rest be

## Problem Definition

### Problem 1 - No Desk Space and Wires Tangle Up
I dedicate a room in my house to my personal workshop and computer room. It is filled to the brim with random trinkets, PC accessories, and tools that take up all of my space. Even to the point that my computer table rarely has any room to place anything on top of it. I have a really nice pair of wired headphones, but it has honestly gotten to the point that I just lay them on the ground and grab them when I need to use them. Furthermore, I have a wired VR headset that I use but the wire constantly gets in the way and gets all tangled up over a session of gaming. Sometimes, I even use the two together when I want excellent audio for games that require moving around but wont rip my Headphone Cord out of my DAC. One idea I thought of is that I can build a custom pulley system for my specific setup. Essentially, it pulls in the wires for both the headphones and VR headset in a way that keeps them suspended in the air or places them on small 3D printed holder when not in use. Then I when I only need to use one of them, I can use a mechanism to let the wires loose so that I can pull on them and use them as need be. Once I am done, I just put the mechanism back and it again pulls on the wire. Additionally, when I want to use both together, I can make a connector that keeps the wires together and allows thems to not get entangled with one another.

### Problem 2 - Terrible at Parking
Another problem I deal with is that I am absolutely dreadful at parking. Every so often when I am not thinking, I drive home and park my car in the garage but either I get way too close to the large rack we have or I leave such a small space in front of the car that it can be hard to get past it. For whatever reason I just can't improve the habit, so over the years my Dad complains to me about every so often. In addition to this 3D lab portion of Sophomore Design, I am also taking Mechatronics I. When this project was getting introduced to us, we started learning in Mech I about the various components in our kit and how we can code to use some of them. In particular, we learned about actuators and I figured out how to code for a servo for a homework. Additionally, we learned about sensors and I found the ultrasonic sound sensor to be really interesting since it uses sound to tell how far away something is. While thinking of problems I could solve for this project, I drove home and my parking drove my Dad nuts. That is when I realized that maybe I could combined what I learned in both classes to solve this problem.


### Problem 3 - Risk of Losing my Stylus
Another problem I came up with is one I tried to solve earlier in this class. Since I was a kid and started school, I always would misplace my pencils and pens easily. Each year I would go through a ton of pencils, many times having to borrow others in order to take notes or do homework. Usually I had to buy a new pack at the beginning of each school year. After using pencils and paper for two decades, I have finally bought a 2 in 1 laptop that helps me consolidate all my work and just simplifies everything for me in general. The problem is that I know that eventually I am going to lose this stylus that costs $50 bucks a pop. Online, there aren't any stylus pulley that worked with the strange shape of my pen. So the last time I tried to tackle this problem, I ended up using an attachment to the pen that attached to some chains. The problem with the chains was that they were way too big and aesthetically I looked incredibly strange. I have two other ideas that I could tackle this. One way is one I originally tried to do the first time, were I would try to 3D print a special type of spring that could collapse and extend. Another idea was to do something similar as the first problem, which is to try and make a retractable pulley system. 

## Problem Selection
### Choice
In the end, I decided that I want to get adventurous by trying to tackle and alleviate my parking situation. 

### Why?
Why did I choose a much more complicated and harder to complete project than my other ideas? I wanted to do something to challenge myself and apply the knowledge I learned throughout the semester that I learned! Ok, well, it is more because I had the solution for the problem stuck in my head, and I did not think of how complicated this really could get. I was dead set on doing this from the get go, and I am an incredibly stubborn person at times so I just stopped thinking of other problems I could solve. Now here is future me, honestly, I do not know why I did this to myself, maybe I am some sort of masochist. This took way longer than I anticipated and took work spread over weeks to complete. 


### How?
My original idea was to use an Arduino, servo, and ultrasonic sensor to sense the distance of my car and raise a flag (via rotation) as I got closer. When the flag is raised at the highest point, it stops to let me know that my car is where it needs to be. However, this isn't a one time thing, it will rotate in the opposite direction as I leave from the garage so that it is ready to be used when I get back again. 

#### Mechanical Components
To do so, first, I am going to 3D print a component that will attach the servo to a slot on the rack in my garage. Next, I will 3D print a sensor stand separate from the servo so it can be moved around depending on a persons garage setup. Also,to allow easy adjustability in the vertical direction for better aim, I will have the head of the stand to be adjustable. Lastly, I need to design the flag that can attach to a servo arm so that the servo can rotate it.

#### Coding
For the electronics, I need to write a code that will allow all of this to actually work. To do so, I will use the example code given with Arduino IDE, code our Mech I teacher taught/showed us, and code found online if it is necessary. Based on the code that I end up with, I will wire it all together.


## Concept Development
### Approach
The way I was going to attack this problem was to try and make the best models I can from the start. Instead of writing sketches, I decided it was best for my thought process to replicate the setup for the servo and to find replicas of my servo and sensor to build around. My approach was slightly different than was probably expected, but for good reason as will be shown
### Where the Servo Will Attach
My plan to attach the servo to the garage shelves immediately hit a bit of a problem. The bar I planned to attach the servo to was not consistent at all, since the thickness and the "90 degree" bent of it was incredibly variable. Furthermore, the slots in the beam are in an inconsistent shape and are honestly not something I feel I can recreate. This immediately changed my plans for how the servo was to attach (as will be discussed next). Instead of trying to completely replicate the beam, I decided it was best to start with a simplified version of it. Later, this was the right choice since, spoiler alert, everything worked immediately on the first try. 


<img width="3000" height="4000" alt="20261115_202919" src="https://github.com/user-attachments/assets/67798a03-3cf1-43cb-9b84-87cb6b4ef27d" />

#### Measurements
Since the bar was not consistent, I decided that I would try to focus specifically on the section I wanted the attachment that connects the servo to the beam would be. First, I found that the thickness was around 1.6mm. The height didn't matter since it was very long, but I also measured the width of it to be around 40 mm (this isn't actually important). Next, for the slot, I simply measured the three circular "holes" and the distance from the top of the slot to the bottom of the slot. I measured the size of the center "hole" to be about 12.6 mm in diameter, and both the top and bottom hole to be about 7.16mm in diameter. Then from the top and bottom, I measured 31.62 mm. Lastly, I measured the distance from the right side of the the center hole to the side of the bar, and I was surprised to find that it was 10mm.
#### Creating Bar and Slot
When creating the model, I made some assumptions. For one, I assumed that the curved top and bottom of the slot were at an equal distance from the center of the slot. Furthermore, although its clear the sides of the slot connecting the holes together were bent outward, I kept them straight for simiplicity.
##### Outline of the Bar
To start I simply created a long rectangle with the roughly 40mm width that I measured.


<img width="503" height="973" alt="image" src="https://github.com/user-attachments/assets/7c4df562-742d-4e3b-b478-c90d237d4db1" />
##### The Slot
The creation of the slot was easy, I simply create 3 circles in a vertical line parallel to the side of the rectangle. I gave each circle their respective diameters. Then I made two construction lines connecting the furthest sides of the outer circles to the center circle, and made their those lines half the distance I measures. Then I connected the left and right sides points (0 degrees and 180 degrees) of the outer circles to the points of the center circle that were vertically in alignment with it. Lastly I made sure the right side of the center circle was 10m away from the side of the circle like I measured.

<img width="1143" height="867" alt="image" src="https://github.com/user-attachments/assets/281a53cb-c0f0-4e59-b4dc-de94e9b543c6" />


##### Extrusion
Lastly I extruded the bar to 1.6mm like I measured
<img width="909" height="925" alt="image" src="https://github.com/user-attachments/assets/f39831e9-4e90-406a-b5b2-6923cbbe6ae5" />

### Adding the Servo
#### Finding a Servo
Instead of recreating an entire servo, I decided it was best to find one online. Luckily, [I found this servo online by 
Sergey Torshin](https://grabcad.com/library/tower-pro-sg90-micro-servo-2) that had dimensions similar to the some quick measurements I made of my actual motor.
#### Adding the Motor to the Bar
Next, I created a new assembly, and it became immediately clear how I was going to align the servo for my project. Once added, I tried making the large circular part of the servo be concentric with the center hole of the slot. To my amazement they perfectly aligned. I quickly went to my garage and, well, it is not nearly tight of a fit, but this is still good news. It gives me a starting point to work around. 


<img width="1371" height="1113" alt="image" src="https://github.com/user-attachments/assets/69f7dfa2-aa8f-4b1f-aaea-c1b7711568d9" />

### Making the Slide On Attactment
After finding out that motor could slip into the slot already, I realized that I can use this to my advantage. This gave me the idea that I could screw the servo into an attachment that wrapped around the side of the bar. After some trial and error in SolidWorks, I came up with the following.
#### Parametric Design
Due to the wackiness of this setup, it can be really hard to make tests that would allow me to figure out clearances to use for this attachment. Therefore, I decided that I would create a clearance variable and set it to .1mm for now, print the entire thing, and adjust the clearance when I test the part. Spoiler alert, this wasn't needed because it actually worked first try.


<img width="1395" height="489" alt="image" src="https://github.com/user-attachments/assets/1cbc0e2a-3695-4b6b-8c90-ce8a784aca50" />


#### A Small Step
To start, I used the offset tool in solid works to trace around the bottom area where the attachment will be placed. I set a dimension that controlled this offset and set it to the clearance variable. Now looking back at the rack picture I showed earlier, notice that there is shelf where I want to put servo in the slot It actually is slightly above the bottom of the slot. I decided to use that to my advantage. Carefully I measured the distance between the bottom of the slot and the top of the board, which I found to be about .5 mm. Instead of actually using that measure to cut bottom of the offset to make room, I deliberately used .15mm so that it would fit tightly and use the board as a base once I installed the attachment. 


<img width="1615" height="1137" alt="image" src="https://github.com/user-attachments/assets/46143350-9db5-4254-9c0b-6f6a3ea3d7ab" />

##### Extrusion
From here, I extruded the sketch so that it was 1.5 mm past the opposite side of the servo to make sure the servo can lay on top of it.

<img width="1517" height="803" alt="image" src="https://github.com/user-attachments/assets/9249f41b-9687-4e13-9f8e-5637e729ac61" />

#### A Place for the First Servo Screw
I will be using the screw holes on the servo to screw it into the attachment. To do the first one, I retraced over the step I just made, but this time I extended the top of it out above the screw hole. Since the servo will be laying on the top of the little step anyways, I decided that risking a .1m gap between the top of this extension and the bottom of that section of the servo was not worth messing up, nor worth wasting print materials and time. So I just eyeballed the height to be above the screw hole enough to make sure the screw has enough material surrounding it.

<img width="867" height="921" alt="image" src="https://github.com/user-attachments/assets/6466786f-71c4-4148-9543-9d6bb78b5c7e" />

##### Extrusion
Then I extruded it out to be the clearance distance way from the servo.

<img width="1771" height="1131" alt="image" src="https://github.com/user-attachments/assets/4a99c984-075f-40c6-93e9-f6f302776347" />

#### Block for the Other Servo Screw
Next, for the other screw hole, I did nearly the same thing again as the last two steps but in reverse order. The height was originally random again, but I later changed it for a future step. 

<img width="877" height="1221" alt="image" src="https://github.com/user-attachments/assets/e1e8fcc1-cea5-4d73-b90e-266f1267edb3" />

##### Extrusion
I extruded it in the same way as the last step. Noticed that I extruded it off the beams surface, the reason is that I feel as though that the .1mm clearance that I am applying is more than enough. The reason is that the ends of the servo where the screws are can bend easily when I install the screws, so I feel as though there is little reason to do it for this specific section of the attachment.


<img width="1169" height="1211" alt="image" src="https://github.com/user-attachments/assets/47bdf3ca-ea4e-49fa-9c90-9cac593a0cef" />


##### Extending Further to Encase
After that, I simply traced over the section above the screw hole with the clearance added. This is to also enclose the servo above as well, acting to help guide the servo in and to further keep it from moving around. I then extruded it to be align with the surface of the bottom step.


<img width="1157" height="1183" alt="image" src="https://github.com/user-attachments/assets/61f4aef2-d6d4-4c19-8ae2-a9dc3c5512d5" />


<img width="1235" height="1259" alt="image" src="https://github.com/user-attachments/assets/3edf1841-c736-4521-ab7e-f4a6327e6cc0" />


#### Starting the Wrap Around
To start the part of the attachment that will wrap around the bar, I first created a sketch on the side of the top screw encasement. For the top and bottom screw encasements, I created an outline of them. For the bottom one, I cut out .3mm between the beam surface and the sketch. The reason is how the separate piece of the entire attachment will lock everything in place. I left the gap there because the second piece will be in place of it as will be show later.


<img width="865" height="1149" alt="image" src="https://github.com/user-attachments/assets/b932bae1-b8bd-4873-8420-0cf9d1927de0" />

##### Extrusion
I did something different this time when extruding. For one, instead of making the extrusion flush with the side of the motor, I decided to extend it a little further than usual. This was to make sure that that there is a little room to adjust the servo if somehow the screw holes on the servo could not align with the screw holes on the attachment. Additionally, I extruded in the opposite direction to not leave a gap between the little step and the beginning of the wrap around.  


<img width="1125" height="1429" alt="image" src="https://github.com/user-attachments/assets/6184a1ab-a0ea-4bf6-801c-57cca3892311" />


<img width="461" height="1375" alt="image" src="https://github.com/user-attachments/assets/20290c59-7a23-43bd-8d44-0716fe22efea" />

#### Extending It Out
Next, I simply just extended the wrap around out, aligning a rectangle around the outline of the previous step. Note though that I made it flush with the bar surface again without the .3mm gap since it is no longer necessary. This extension also acts a surface on the side of the servo to further act as a guide and give some further support to the screws if it somehow rotates excessively. 


<img width="539" height="1055" alt="image" src="https://github.com/user-attachments/assets/a7c4aa67-4077-4748-a6af-6a18f69215d7" />

##### Extrusion
When extruding, I make it stick out from the side of the beam by the preset clearance. Notice in the second image all the tiny little gaps and extensions I made in the last two steps. 


<img width="1161" height="1187" alt="image" src="https://github.com/user-attachments/assets/91b1460b-b31b-4af4-9235-d99b056f404d" />


<img width="881" height="1288" alt="image" src="https://github.com/user-attachments/assets/0ec0f2ae-b570-47a7-ac9f-11ed1711e28e" />


#### Wrapping Around the Side
Using the side of the previous extrusion as a base, I created a new sketch. First I traced over the side of both the sketch plane surface and the side of the beam. Next, I made a secondary rectangle and cut the line separating the two rectangles. The little bite in the bottom left corner is for the second part of the attachment that will help lock everything in place. The sticking out part is obviously to help wrap around the beam, however, there is a specific reason that I chose 4mm. When the servo turns its arm, I need to make sure that it will not ram into the sides of the wrap around. At the same time, I need to make sure the wrap around is thick enough that it will not break. Luckily, the arm attachment juts out a bit further, so it allows me to make the wrap around thick without any issues. So after measuring the distance from the beam to the back surface of the arm, I found that 4mm was more than enough for a good clearance and thickness. 


<img width="817" height="1125" alt="image" src="https://github.com/user-attachments/assets/66ffdb1b-fbe6-4188-89cc-54d1a0d45d38" />

##### Extrusion
Still a little worried that the wrap around could break off with the applied torque from the motor (that I realized later was rather weak). I decided that I would extruded it out 1mm further than the 4mm thickess from the sketch.


<img width="1145" height="991" alt="image" src="https://github.com/user-attachments/assets/c01e1abf-4412-489c-8c07-269b4feba7f9" />


#### Finishing the Wrap Around
For the last part of the wrap around, I created a sketch on the inside of the 4mm section I just created and simply traced it. At this point I got a little nervous that maybe I should not have made the other side flush with the surface of the beam, so I decided I would add a clearance of .15mm compensate for it. 

<img width="445" height="1129" alt="image" src="https://github.com/user-attachments/assets/1a8a3c85-a0a8-47da-9e2a-41d504a907be" />


##### Extrusion
Lastly, I simply extruded it 8mm because I felt it was more than enough reach and to still give a 2mm gap between the slot hole and the end of the wrap around.

<img width="681" height="957" alt="image" src="https://github.com/user-attachments/assets/b0b8d602-4d61-4513-b7f6-d2b710604d6d" />

#### Adding the Servo Screw Holes
I added the screw holes for the servo screws. My plan is to use the actual servo screws that came with the Arduino kit to ensure they fit nicely. Instead of making the holes the same size as the ones on the servo, I decided to make them about half diameter size. Since the tips of the screws are sharp, I will force them in to make sure that they can get a good grip on the attactment. Then I simply cut the holes all the way through

<img width="661" height="1283" alt="image" src="https://github.com/user-attachments/assets/d4990f6e-ba83-40d4-a1fd-fd5e10f92ebb" />

#### Adding the Screw Hole For the Locking Arm
Next, I added the screw hole to which the locking arm will attach to. In this case, I used the hole wizard to cut out a M1 sized screw hole. I was not certain whether I was going to use a M1 or M2 at this point, so I set it to M1 and I would just tap the hole if necessary. The depth of the hole I changed later once I create the Locking Arm to fit a pre-chosen length for a screw. The reason I didn't cut all the way through was out of fear there would be too thin of a layer between the hole and the top of the little step. So I chose the longest possible screw that would fit. The second picture is when the locking arm is connected to it.

<img width="1297" height="1279" alt="image" src="https://github.com/user-attachments/assets/bd17453b-90ab-4623-89d9-134e08772ee2" />


<img width="1417" height="1047" alt="image" src="https://github.com/user-attachments/assets/19a4d404-aee0-45e4-9aec-aefe1f5b3a2f" />

#### Extending the Arm
To create the next place for the second screw, I decided to add a thin cylinder to the side of the slide on. The original reason was because this screw section will be further away from the servo's output shaft. There was also a slim possibility that I was going to use an M3 screw as well which its threads are 3.4mm. For those reasons, I wanted to make sure there was enough material surrounding the screw hole for added protection. With the added protection, it gave at most around 5mm (depending on the screw) surrounding the hole. This honestly was overkill as I later settles on M2, but I personally really liked the look of it so I kept it. Now, the following pictures of the sketches are not accurate to what I originally made. After finishing this model and the locking arm, there was an error in SolidWorks and I had to recover these parts of the model in a very obtuse way. For that reason, the next two steps are shown in the right order, but it was reversed in the model. So, I created a 13mm circle and aligned it with the bottom of the slide on and the inner corner of the slide on. If I leave it like this, there would be a small little gap of empty space. So covered it up with a rectangle and cut the connected section of the circle.


<img width="1331" height="1075" alt="image" src="https://github.com/user-attachments/assets/e2be65ba-5341-4c2c-af2e-ee9b26c993c3" />


<img width="1213" height="851" alt="image" src="https://github.com/user-attachments/assets/8542f605-b79c-4e6a-999f-9dcb8c0b60a0" />


##### Extrusion
To extrude it, I push it up to the back of the part to have a flush surface.


<img width="1567" height="1261" alt="image" src="https://github.com/user-attachments/assets/0a930163-d617-4c50-9141-35f596d79cea" />

##### Cutting the slot for the arm
Then, I cut out the corner of the slide on fit that was in the way. This is where part of the arm will slide into. To make sure that there was enough space between the edges of the slot between the two parts, I increased the radius by .1mm. Then I cut extrude cut the sketch


<img width="1359" height="1355" alt="image" src="https://github.com/user-attachments/assets/8e05d98a-e263-40c0-9ed5-489533a3591e" />


<img width="1781" height="1311" alt="image" src="https://github.com/user-attachments/assets/209de1dd-f160-4b9a-8a20-5e21f2bb248b" />

#### Adding the Last Hole
To finish the slide on, I added the second M1 hole to center of the created cylinder.


<img width="1785" height="1137" alt="image" src="https://github.com/user-attachments/assets/2c37e400-418d-4041-abca-1857a26c6fd1" />


#### Finished Slide On
<img width="897" height="1079" alt="image" src="https://github.com/user-attachments/assets/b82366b9-013c-4281-b5ce-73ac156bfea8" />

### Creating the Locking Arm
Creating the locking arm was far more simpler. I essentially created a new model in an assembly with the slide on in it and traced around it
#### Jutted Out Surface
First I created a sketch on the front wrapped around surface of the slide on. Then I simply created an 0mm offset of the surface with the two holes (of the original sketch of it). 


<img width="1407" height="987" alt="image" src="https://github.com/user-attachments/assets/30dda8e9-39a9-412f-8087-74ed87669e55" />

##### Extrusion
Then I made the sketch extrude to the surface of the slide on's two holes.

<img width="1307" height="941" alt="image" src="https://github.com/user-attachments/assets/8c5d6fbb-f2b2-413b-8643-19b5f21c744c" />

#### The Long Piece of the Arm
For the next part I simply traced over the front face of the slide on. Except, I made an offset with a (newly made) clearance of the top surface that will be in contact of with the slide on. This was to make sure it would fit correctly.


<img width="1729" height="1181" alt="image" src="https://github.com/user-attachments/assets/8bc97712-74c3-429c-80e5-0fd51a91c82c" />

##### Extrusion
I extruded it the same way as the last time, except now to the surface of the cylinder. 

<img width="1649" height="1021" alt="image" src="https://github.com/user-attachments/assets/07a51e36-9801-47cf-bc3b-7f27b36c28d0" />

#### Adding the Screw Hole
I could of done this in the last step, but I lasted added the M1 screw hole in the same place as the slide on's relative hole. 

<img width="1429" height="1243" alt="image" src="https://github.com/user-attachments/assets/cffb66b2-c573-4190-9aee-abb485d39278" />

#### Finished Lock Arm
<img width="1503" height="777" alt="image" src="https://github.com/user-attachments/assets/49b8bcd9-1480-4f78-bdca-bae6c0240e4e" />

### Creating the Base for the Adjustable Sensor Stand
With the hardest model done, next up is the sensor stand. Since it might be required to adjust the servo to face the car correctly, I decided to use a classic method in the 3D print scene of using a second order pin joint with the screw and nut as a pin to create an adjustable stand. What is nice about using a screw and nut as a pin is that tolerances and clearances for this base and the link for the head for the sensor are not required to be perfect. Its better too overshoot the screws threads since the tightening of the nut is what keeps everything in place.
#### Creating the Base of the Base
To start, I simply created sketch of a rectangle centered on the axis. Originally, this base was much wider, this is because the sensor at the top will have wires pulling on it, essentially creating a lever. So these (relatively) large dimensions were used to stop the sensor from tipping over. However, this would take a lot to more time and materials to print. So I changed it later to 25mm and created a fix that will be seen in a second. The 55mm was for


<img width="1055" height="1267" alt="image" src="https://github.com/user-attachments/assets/b09d4847-4c66-4faa-bf2d-83aea5a871ac" />
##### Extruding
Since there will not be a significant amount of force applied to the sensor stand nor is the sensor heavy, so I decided to make the thickness just 7.5mm.


<img width="1117" height="1173" alt="image" src="https://github.com/user-attachments/assets/4b8e2f9d-ad5e-4fd7-b390-bae7a18db88a" />

#### Starting the Pair of Links
To start with the creation of the joints, I made a rectangle with one side flush and center with the side of the base of the base. I decided on a height of 15mm because I am going to make all joints 5mm. Then I made the width 17.5mm, this is because I am going to cut in a M5 sized hole so I wanted at least 6mm surrounding the screw. The links will be in tension and the sensor is supposed to be moveable, so if it drops on the floor, it has a higher chance of breaking surrounding the hole. 


<img width="1539" height="1035" alt="image" src="https://github.com/user-attachments/assets/771a9fa0-1708-4c2c-9156-efcf01e960f9" />
##### Extrusion
Using a ruler to estimate the height of the base, I decided on extruding it 35mm. The reason is that it was nice balance of height, on one hand I would like it to be reasonable tall enough to be used in situations where the front of a car maybe too high (or even low depending on the installed location). On the other hand, you don't want it to be so tall that it can be easy to tip over if it was bumped on its head or pulled by the wires.


<img width="1551" height="1179" alt="image" src="https://github.com/user-attachments/assets/49eee66f-a7da-4234-aa5b-2c309bb9c221" />
#### Cutting the Block into Shape
To finally create the two links, I simply created a rectangle aligned along and across the width of the previous extrusion, made it 5mm tall, and cut the rectangle to the surface of the base of the base.


<img width="1447" height="953" alt="image" src="https://github.com/user-attachments/assets/0908dec2-d301-481f-b72a-3fa28978aeb5" />

<img width="1141" height="1169" alt="image" src="https://github.com/user-attachments/assets/5cae7a34-378f-4266-8286-98183f3aef26" />

##### Cutting the Screw hole
Then I used the hole wizard tool to cut a M5 sized hole into it using a construction line to ensure that there is a 6mm radius from the top of the links. The reason I chose M5 is simply because I have a set of them with nuts.


<img width="1565" height="995" alt="image" src="https://github.com/user-attachments/assets/f67a4390-5119-456e-83d2-ef71c10e7666" />
 


##### Curving the Top
By making all the links a half circle on the top will allow the senor rotate further along the screw axis. This is because the corners at the top "stick out further" when all links are parallel and could hit other parts of the stand or even the wires. Curving it removes that blockage but still keeps the thickness surrounding the screw at least 6mm. To do so, I simply filleted the corners until they made a complete circle at the top.


<img width="1429" height="1209" alt="image" src="https://github.com/user-attachments/assets/d5ce3a29-6db6-4239-8f1a-e4f8c0163892" />

#### Fixing the Lever Issue
Since the base of the base has its side only 7.5mm away from the closest sides of each link, then it can be relatively easy to tip over with a bit of force. As stated before, I had a wider base before to compensate, but that would take extra time and resources to print so I got rid of it. My solution to that is to just have only a slim "stick" extending from the back of the stand. Again, the forces it will face are not extreme, so just by having a little material from the back sticking out will make all the difference to counteract any horizontal torque it may face. To create it, I simply made a rectangle centered on the back of the stand with the same thickness. Then I just made the sides of it align with the outer sides of the link for aesthetics (and its thickness is more then enough). 


<img width="1393" height="1025" alt="image" src="https://github.com/user-attachments/assets/257ab7d6-f59c-4cee-823c-4fea5f3b6e90" />

##### Extrusion
Then I simply extruded it 25mm to make the total width 55mm like I originally planned with the first base.


<img width="1481" height="1181" alt="image" src="https://github.com/user-attachments/assets/104703b2-097e-4327-97f4-a82bd8be3499" />

#### Reducing Link Stress Concentrations
To finish the base of the stand off, I need to reduce stress concentrations at the 90 degree corners at the bottom of the links. To do so, I need to use the stress concentration formula for a radius that is used a the corner. .6 times the thickness of the beam perpendicular to the force is used normally larger radii giving diminishing returns as seen in the graph below. 3mm is .6 of the 5mm thickness of the links, so I simply filleted the corners with a 3mm radius. I also did on the back as well just for the heck of it.


<img width="386" height="325" alt="image" src="https://github.com/user-attachments/assets/c1f4353a-df35-423e-a0f3-dec25e5463c2" />


<img width="1425" height="847" alt="image" src="https://github.com/user-attachments/assets/e5885170-b293-4f87-a52f-a6d2e7a3362f" />


#### Finished Base
<img width="1527" height="1231" alt="image" src="https://github.com/user-attachments/assets/2cef411f-8731-4349-81eb-6ccbf61adad0" />


### Creating the Sensor Head
With the base finished, I now need to create the head for the sensor. To do so, I decided making it in an assembly with the base as a reference.

#### Making the Final Link
To create the link, I created a new model in the assembly and made a sketch in on the interior sides of the base's links. I simply created a circle at the center of the M5 and made the diameter equal the diameter of the top of the other links. Then from the half circle point I created a rectangle that extended outward 26mm.


<img width="981" height="1085" alt="image" src="https://github.com/user-attachments/assets/6915ca99-bca5-40d6-a254-313a752c9dcd" />

##### Extrusion
Then, like the other links, I made it 5mm thick. The reason I am making everything nominal and tightly packed in the model is because the use of the nut and screw will take care of any tolerance issues. If they come out too tight, then I just loosen the nut and it works. If it is too loosen, then I just tighten it and it works. 


<img width="921" height="1305" alt="image" src="https://github.com/user-attachments/assets/885eb4d0-a0e0-4792-ab51-b915da61ec1f" />

#### Cutting the Last M5 Hole
Next, I simply cut another M5 hole and I used the others as the reference for placement.

<img width="1553" height="1183" alt="image" src="https://github.com/user-attachments/assets/db32fb12-aad9-4b20-8de9-c077d9172052" />

#### Adding the Sensor For Reference
To make the rest of the head easier and more accurate, I decided to again [download a 3D model for the component](https://grabcad.com/library/hc-sr04-15) and add it to the assembly. Once added, I made sure that the center of both the ultrasonic sensor and the link were aligned with one another. Lying before that there would me no tolerances, I decided to have a .2mm clearance between the top of the link and the bottom of the sensor. While I want the top of the link to support the sensor, I want to make sure that there is wiggle room to ensure that the way I am attaching the ultrasonic sensor to the stand will work as intended. Lastly, I made the transmitter and receiver stick out a little bit over the front of the link. This was solely just to make the modeling easier later. It should be noted that the reason the pins are on the top is because the link would keep the sensor from being centered. 


<img width="843" height="1151" alt="image" src="https://github.com/user-attachments/assets/030399bc-6119-4190-91dd-6056f08e734e" />


#### Creating the Main Body of the Head
This is the most important part of the sensor build. My goal is to essentially create a type of fit around the head so that I can push it in place with out much movement and but little force. The problem is that I do not like the fits in the Machinery's Handbook for this specific purpose, either they would be too tight for my liking, but at the same time I don't want it to run freely. Additionally, I would need to take into account additional tolerances from the 3d printer, the unknown PLA I was about to use, and the fact that the transmitter and the receiver are made of a different type of material (metal, maybe aluminum). So I decided to run test prints and figure out the clearance that felt best for me. This process is discussed in the next section. However, in the end I landed on a .1mm nominal clearance. To make the body, I first started by using the straight slot tool, this basically creates shapes that look like links. Essential you click on two points (in this case the center of the transmitter and receiver) and then move the cursor perpendicular to the line between the two points to chose a width. Once that was done, I then used the offset entity tool to create concentric circles around the transmitter and receivers. Next, I dimensioned the circle to be .05mm larger in radius (giving it the .1mm clearance my tests landed on). Afterwards, I set the straight shot to have its half circles to be 5mm larger then the previous traced circles, that way there is no way for any snapping at the edges may occur over time. Lastly, I added a little tab on the side of the link. I am going to use this as a way to attach the main body to its link. 


<img width="1626" height="1244" alt="circlecirlcedotdot" src="https://github.com/user-attachments/assets/6b697c83-2d93-4d2c-9d45-58fe62d1c064" />


<img width="1341" height="1488" alt="image" src="https://github.com/user-attachments/assets/4bc9ae47-2c58-47a3-9478-55daec6298fb" />

##### Extrusion
When running the test, I set the thickness for the tests to be 5mm. I really liked the way it came out and since the testing was based around this thickness as well, I decided to stick with it and extrude the main body the same way.


<img width="1415" height="1151" alt="image" src="https://github.com/user-attachments/assets/0e3e3519-a8ce-413b-b4ea-b1bb6f90936c" />

#### Adding a Little More Support to the Body
Next, I decided to have a part of the tab stick further into the link to give it a bit more structure and a thicker connection. To do so, I simply created a sketch that aligned with the side of the tab, except I had it increase the tab length by 4.5mm. Additionally, I purposeful left a .3mm gap from the top of the link. I was fine with the link itself giving a little possible support for slight sag. However, I wanted the fit itself to be the main source of support to ensure that the aim was based off that mostly alone. 


<img width="1549" height="1231" alt="image" src="https://github.com/user-attachments/assets/0b7f2a38-b607-42dc-9839-00063cb86dc6" />

##### Extrusion
I simply extruded it to sides of the tab. 


<img width="1437" height="899" alt="image" src="https://github.com/user-attachments/assets/47a29df6-7e95-48d6-b916-0f678aa08dc2" />


#### Aesthetics
For the last part of the sensor stand, I simply used fillets to smooth all the corners of the main body to make the head look a little bit like a robot.


<img width="1601" height="1263" alt="image" src="https://github.com/user-attachments/assets/9a9dcd15-ba44-43f7-b38a-188bf1fa0ee4" />

### Making the Circuit and Coding
Since technically this portion was not asked for, I will give a brief summary of this section. The code itself explains what each line of code does and how this overall works, so I think a summary is acceptable.

#### Circuit Layout
The strangest part of this circuit is that I decided it was best for me to make the servo have its own power source to ensure it would receive as much power as possible. The main reason for this is that servo torque and current are directly proportional to one another, and I need as much torque as possible to raise the flag. The sensor and the data transfer for the servo were connected directly to the Arduino while the Arduino was planned to be connected to a USB power adapter. I ended up just using my laptop as a power source since the two seperate power sources were causing interference with one another.


<img width="2213" height="1339" alt="image" src="https://github.com/user-attachments/assets/f019d1ff-b119-401b-8337-698269786ec9" />

#### Coding
Coding took a lot longer then I would have liked. The code below explains everything on how the circuit works in detail and the sources I used to make it. In summary, the sensor shoots out an audio signal from the transmitter, this signal then bounces off an object back to the receiver. These two points in time are sent to the Arduino that then calculates using the speed of sound the distance the signal went. The Arduino then equates the distance found from 13ft to 3.55ft to it respective angle from 170 degrees to 0 degrees (in the real world more like 260 degrees to 90 degrees on a unit circle). This angle is then sent to the servo for it to rotate to. However, this happens continuously,  so as the car moves forward or backward the entire code will keep the servo moving along with it until the sensor cannot find the car or the car gets too close.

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
pulseIn: https://docs.arduino.cc/language-reference/en/functions/advanced-io/pulseIn/


Further includes code that I learned from Mechatronics I, including documentation from examples the Professor gave

I did use AI to just more easily know what the readings the sensor was getting to debug. I will point them out 
*/
#include <Servo.h>  // Includes the library for controlling the servo.

Servo myServo;  // Creates a servo object.

int trigPin = 8;   // Sensor trig pin
int echoPin = 7;   // Sensor echo pin
int servoPin = 9;   // Servo pin

// below is in feet
float safedis = 13.0;   // Max distance of sensor according to sensor spec sheet in feet
float maxdis = 3.55;  // Max safe distance to park car without garage door hitting car (shortened further for safety)

void setup() {  
  Serial.begin(115200);    // Starts the Serial Monitor at 115200 baud, recommended in class for more accurate readings

  pinMode(trigPin, OUTPUT);  // Allows the Arduino to trigger the sensor.
  pinMode(echoPin, INPUT);  // Allows the Arduino to read the echo.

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

    // Needed help from ChatGPT in this section when I was trying to debug, I got it mostly working 
    // but this allows me to more easily tell what is happening
    Serial.print("Distance: ");    // Prints the distance label.
    Serial.print(distance, 3);     // Prints the distance to three decimal places.
    Serial.print(" ft | Echo: ");  // Prints units and the echo label.
    Serial.print(duration);        // Prints the raw echo time.
    Serial.println(" us");         // Prints microseconds and starts a new line.
  }
  else {                            // The sensor did not receive a complete echo.
    Serial.println("NO ECHO");      // Reports the missing reading. Recommended by ChatGPT
  }
  // With no echo, keep the previous servo position.

  // Spec sheet indicates to use higher than 60ms delay
  delay(65);  // Waits 65 ms before starting another measurement, debugging showed 65 was better
}

```

### Creating the Flag Arm
Now it is time to make the arm which went far better then I expected. To start, the rotational speed for the motor is the most important part for this project for safety and being able to park at a correct position. The time between which the servo rotates to match the distance of the car is not perfect, there is inherent latency between the time the sensor "sees" the car, the Arduino processing the code, and the time it takes the servo to rotates to the positions sent by the Arduino. I am unable to control the first and for the second it is really hard for me to control/reduce the latency as an inexperienced coder. However, I have have a decent understanding of the last one. As I have learned in mechatronics, a motors torque and speed are inversely proportional to one another. Focusing on the arm, torque increases as the arm's weight increases and as well as the dimensions/moment of inertia increase and get further away from the output shaft on the motor. Combining everything, this means that as weight and moment of inertia increase, the speed of rotation decreases as well. My initial plan was to create a model with parametric design that used torque equations, torque vs speed equations, specs of the servo, material properties of the wood, and other aspects for the creation of the servo arm. However, once I actually held the wood in my hand and saw its limited size, I noticed the wood was incredibly light, and it was a little bigger than a foot in length. I decided to try first making a model with varying widths with the longest arm the wood could handle and test those out. Then if it was too long, I could just cut off some of the length. Lastly, since the wood has a """constant""" thickness, I do not need to worry about that.


It should be noted that I seemed to have lost the original CAD file I used, but everything else uses the original.

#### Starting the Model
First, I [found a CAD file online of the servo arm I am planning on using](https://grabcad.com/library/tower-pro-micro-servo-sg90-horn-1). After importing it I made a sketch on the flat side of the surface. To start, I simply created small screw holes in the arm's holes that I will screw into. I made them incredibly small so that I could use some wood screws to force it together since I will not be using nuts to reduce weight. The center hole was enlarged more because the servo is threaded, although I still made it slightly smaller just in case.


<img width="2215" height="1099" alt="image" src="https://github.com/user-attachments/assets/e68d5591-6caa-4d1a-a1ab-6085ccce3279" />

#### Creating the Main Body
Next, from the center of the circles, I created lines to use as a reference while making the body and connected them together to make a rhombus. I set them to 11mm from the center of each outer circle to give extra room for the servo arm, but more so because I was expecting to cut sand down the sharp edges to reduce extra mass and only left them to ensure the laser cutting would be successful. Later, I decided to not change it because I really like the way it came out and looked. Additionally, since that section was right next to the output shaft and was very light, it doesn't add much torque. 


<img width="1609" height="1053" alt="image" src="https://github.com/user-attachments/assets/0cac362c-3bbd-4796-bebb-589869f7d8db" />

#### Adding the Stick
To start, I created a rectangle that has the part of it connected to the body move back and forth inside of the rhombus depending on the thickness of the stick. The length outside the rhombus is set and unchanged to 8.5 inches from the tip of the rhombus, which I decided on after looking at the sheet of wood and decideing this was the max length to make sure it would print without issues. 


<img width="1854" height="1244" alt="vary" src="https://github.com/user-attachments/assets/84c1fc1f-4d98-480b-a287-17da6678441d" />

#### Varied Width
For the last part of the model, I set the width of the stick as a parameter. When I was going to cut to test, I decided to just try .25 inches and .125 inches.


<img width="985" height="477" alt="image" src="https://github.com/user-attachments/assets/7ad4d425-8903-4823-a725-0ec568197619" />



<img width="1931" height="557" alt="image" src="https://github.com/user-attachments/assets/61363d31-5ff9-4142-a5c0-6e0857e3829d" />

#### Extrusion
Thickness is unimportant since the laser cutter just uses the surface of the part that needs to be cut, but I set it to about 2.7mm which is the thickness we found in Lab 9.


#### Final Model
<img width="1957" height="489" alt="image" src="https://github.com/user-attachments/assets/bd863487-94e4-4f14-bac7-620f8d358a17" />











## Testing Critical Features
For all 3D print jobs I used the PC_10 Prusa Printer in the Fab Lab.
### Servo Slide On and Locking Arm
#### Printing
##### Importing
To create the combo, I exported the CAD models I created as step files. I will be using PrusaSlicer, and step files are the easiest format to export from SolidWorks and then import into the program with very little loss in dimensional accuracy. When importing, I set it to the max settings.

<img width="767" height="661" alt="image" src="https://github.com/user-attachments/assets/8d734ed0-d779-4b2c-8896-176d46db5bf7" />

##### Orentation
###### Locking Arm
The locking arm was very easy to decide on an orientation, I simply kept in on its flattest side with no overhangs. For one, overhangs would cause a rougher surface finish and dimensional inaccuracies. Also circular and rounded edges come out with no stepping and overall better dimensional accuracy. Building off that, the screw holes are the most important part of this component, since the main point is to align them perfectly with the slide on. By having higher dimensional accuracy, it makes that easier while also allowing the screw to have less issues fitting inside. Sure it might be better to lay the layers perpendicular to the torque direction, but that would simply be overkill and hurt everything else in the print.

<img width="1281" height="515" alt="image" src="https://github.com/user-attachments/assets/36fbf0ef-04e3-4f96-a47c-11c5e8a7f26e" />


###### Slide On
This was a much harder choice because no matter what orientation I choose, there will be trade offs. For example, if I lay it on its flattest side, the screw holes will be more accurate. However, the wrap around will have a significant amount of overhang, will need a ton of supports to stay up, and will therefore lead to a lot of dimensional inaccuracies. After weighing the pros and cons, I decided to lay it on the top of the wrap around. Two important parts of the print are the wrap around and the slot for the locking arm. The prior is likely the most important component of this model, because this is the part of component that will be in contact with the wildly varying metal bar. I want this part to be as accurate as possible to accommodate for this issue, and so that there is as much contact surface area with the bar itself as possible to allow a tighter fit. With the slot for the locking arm, I also want this to be more precise because this will help with alignment. While the screw holes allow the two components to connect to one another, if you cannot align them correctly, then what is even the point. What about the cons? The screw holes might very slightly collapse or become smaller then what was wanted, making it a little harder to screw into and accurately. However, I can always tap these hole to increase there size, so this is a fixable problem. Another problem is that there will be a decent amount of overhangs requiring support, luckily, these sections do not need dimensional accuracy as much (or at all) as other parts of the components. 


<img width="1625" height="1299" alt="image" src="https://github.com/user-attachments/assets/b983afb6-2240-4795-8549-56b7c889a7e7" />

##### Layer Height
This will be the same for every 3D printed component, I will be setting the layer height to the highest quality the printer can do, specifically to PrusaSlicer's 0.15mm Structural setting (structural essentially increasing quality through settings like slowing the print). Thinner layer heights and slower printing speeds have a lot of major positives for mechanical components. As a couple of examples, they allow higher dimensional accuracy, better surface finishes, less warping, and increased layer adhesion. These benefits help mechanical parts to fit better with one another, allow better functioning, and increase their strength. 

##### Wall Thickness
Another adjustment I made was change the number of walls to 6. As I leaned through out the semester, it is better to increase the number of walls to 4-8 for mechanical components. Walls help increase the same properties as layer height does, but it takes it a step further with mechanical stresses. It doesn't just increase strength, it also allows it to handle other types as well including bending, twisting, and impacts. Most importantly, [it is also recommended to increase the number of walls when screws are used](https://www.clt3dprinting.com/blog/infill-vs-walls-what-makes-3d-prints-strong/),because thin walls can buckle or crack when a screw is installed. This is due to the high compression forces that are applied at the screw hole while screwing and even lingering stresses once it is installed. In the end, I decided to take the middle ground with 6 walls.

##### Infill
Like I have done for every single project in this class, I decided to just use gyroid again. Its properties essentially are the best overall for mechanical components when print time and bending are not a factor, such as allowing the walls to have increased stress resistance in all directions unlike other types of supports. Again as I have said a lot now, I learned throughout the semester that for mechanical components it is best to set the infill percentage from 50-80%. Because the slide on and locking arm will be facing the most force, so I decided to set it to the max of 80% to reduce any chances of it breaking or wearing out over time.

##### Supports
Since I was forced to allow 90 degree overhangs, that in return means I am forced to use supports. For that reason, I turned on supports and I decided to set the support type to organic. Organic stops supports from creating their base on top of surfaces of the print while still reaching the same places. With how my print is setup, it would have other support types build off the top of some surfaces which hurts its surface finish and dimensional accuracy. So I stuck with organic to avoid those issues. 

##### Brim
Lastly, I decided to add a brim to the print to ensure the part would adhere to the surface and not cause any warping. 

##### Overall Settings
<img width="861" height="717" alt="image" src="https://github.com/user-attachments/assets/119fdbaa-0142-4436-9f68-c40029fb0a78" />

##### Sliced and Amount of Time
In the end, the print time will be 1 about hour and three minutes which isn't the worst considering some of the more extreme settings chosen.

<img width="2736" height="1573" alt="image" src="https://github.com/user-attachments/assets/b0f2076c-0397-4b2e-be71-7a25842bd02d" />


#### Printing

<iframe width="560" height="315" src="https://www.youtube.com/embed/TMJBUQY2_SM?si=fIfoxXrOb9ir-hzX" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

#### Partially Testing
##### Does It Latch On Correctly?
It came out near perfectly. All the screw holes line up, the slide on and locking arm fit in perfectly, and the the attachment itself doesn't move much. There is one problem, the servo does wobble a bit. Now this isn't the problem with the component, kinda, the main problem is that I didn't have the right screw driver and I was starting to strip the screws I used that came with the servo. These screws specifically fit into the servos slots, so I could not mess that up. Now, and this will become apparent in the assembly section in part two, it can be rather difficult to screw in the bottom screw that attaches the servo to the attachment. That is a bit of a design flaw, but it would technically work if I had the right screw driver for the job. Is this something that could maybe be fixed for part 2? Well, keep in mind that after all the endless testing I have done for this project, not once was the wobble an issue, not even a little bit. So to be quiet honest, I just completely ignored this issue and focused on other things instead.


<iframe width="560" height="315" src="https://www.youtube.com/embed/7li2PIoiRNU?si=VVTI2aAgJRo9U-Qa" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Can the Servo Turn Without Issue?
As seen in the video, the servo doesn't rotate out of its place without the flag and doesn't hit the side of the wrap around. Later, this is still the case when the flag is later attached.


<iframe width="560" height="315" src="https://www.youtube.com/embed/xk7peCNfv2g?si=6am6-fp6kGKEiv-e" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>





### Sensor Stand
#### Testing to Find the Clearnce 
Before printing the model, I had to find out what clearance I need between the transmitter/receiver and the printed model. My plan is to simply create testing parts to find it. I will be using a .05mm, .1mm, .15mm, and lastly .20mm clearances to test.
##### Creating the Test
To create the test, I made an assembly with the ultrasonic sensor and created a new part within the assembly. Then within the new part, I created a parameter to adjust the clearance. 


<img width="505" height="297" alt="4" src="https://github.com/user-attachments/assets/ff9213da-e26e-417a-ae50-01ea4135c704" />

###### Making the Sketch
To make the sketch, I created an offset of the diameters of both the transmitter and receiver. Then I used the dimensioning tool to set the increased radius to my parameter. Lastly, I used the straight shot tool to wrap the two holes and finished the sketch. 


<img width="1151" height="673" alt="3" src="https://github.com/user-attachments/assets/e49e0bcf-723f-4a9d-bb7b-5355366813df" />


<img width="1165" height="1115" alt="5" src="https://github.com/user-attachments/assets/0e21993e-565f-42ab-86e2-4d30fe57b6a4" />


<img width="1579" height="765" alt="6" src="https://github.com/user-attachments/assets/ab49ca43-dc77-4510-baf7-34be15be2419" />

###### Extrusion
For no reason in particular, I extruded the sketch out to 5mm. I liked the thickness enough that I actually ended up using it for the final model. 


<img width="1801" height="1095" alt="7" src="https://github.com/user-attachments/assets/0b7bc4a6-393f-4780-90b5-fb26fc07c0ea" />

###### Adding Text to Differentiate 
Lastly, I added text to the side of the of each model that showed the size of the clearance used with a .5mm cut into the print.


<img width="1325" height="799" alt="9" src="https://github.com/user-attachments/assets/220a9af3-c196-4922-8370-e6eb53bb689d" />
###### Importing and Printing
After importing each model, I changed all the settings to the same ones I will be using for the actual sensor stand for better results. These settings will be explain later. Then I printed the tests.



<img width="2702" height="933" alt="10" src="https://github.com/user-attachments/assets/35973e21-5d94-4b7c-82e0-c860f19eaf87" />


<img width="8160" height="1973" alt="20261205_224932" src="https://github.com/user-attachments/assets/66cecb09-4e81-4910-b406-7d606c3f07c0" />

##### Test Results
The test was simple, all I need to do is push each test print into the sensor and take it off. I chose based on which clearance took an acceptable amount of force to push it in or take off while not allowing it to fall off. In the end, I felt that a .1mm clearance gave the best fit since it was the tightest option that I felt wasn't too hard to push on and off. With this selected, I went back to the stand model and set the clearance to .1mm

#### Setup to Print the Stand
##### Orentation
###### Head
After importing the models the same way as earlier, I needed to orientate them a bit. For the head of the stand, I simply laid it on its flatest side. The most important reason is, like the screw holes for the locking arm, this allowed the holes for the sensor to fit in to be as dimensionally accurate as possible. Additionally, that is how my tests were printed so they must match for the tests to even be worth while. Furthermore, the accuracy of the link and its hole was utterly unnecessary as I explained when making the model. What was nice is that the link itself didn't need any support and only the hole.


<img width="1185" height="743" alt="image" src="https://github.com/user-attachments/assets/2ee81a23-bfcc-4cf8-94a7-34887068b86b" />

###### Stand Base
The stand was also easy to orientate. There were only two reasonable choices to make that didn't have excessive supports, either have the bottom of the base of the base or the links lay flat on the surface of the bed. I decided to have the base of the base to lay on the bed because it took 10 minutes less to print. It really didn't matter much because the only major force it will be facing is compressive force from the screw and nut. Orientating the layers to be perpendicular to the force would require a large amount of supports. This would be a massive waste in materials and print time. 


<img width="1259" height="1001" alt="image" src="https://github.com/user-attachments/assets/11558938-830c-4db1-99f6-e7375faef57f" />

##### Almost the Same Settings
All but one major setting was kept the same as what was used for the servo components. All the settings have the same reasons that I chose them for, so refer to the slide on and locking arms settings for those explanations.

##### Infill Density
The one difference is that I set the infill percentage to 50%, the bottom of the mechanical component infill range of 50% to 80% I talked about earlier. The reason is that I do not expect it to really face any major forces, so it doesn't need nearly as much infill to stay protected. Even the compressive force from the nut and screw will be distributed across all three links. It is really just if it drops on the floor.

##### Sliced and Print Time
Finally, I sliced the model and found it would take 2 hours and 4 minutes to complete the print.

<img width="2736" height="1033" alt="image" src="https://github.com/user-attachments/assets/b5fff803-0848-4f8f-9132-3f7ff0ce4c05" />

#### Printing
<iframe width="560" height="315" src="https://www.youtube.com/embed/Pb6H3uUvtTI?si=iDH2rsi1fsvO9zFu" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


#### Testing
As seen, the nut and screw worked perfectly to lock the head in place. Additionally the fit I wanted for the sensor worked exactly like I wanted as well. 

<iframe width="560" height="315" src="https://www.youtube.com/embed/drfOmahoU_w?si=rUstZgkJjSv2iOx8" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>





### Cutting the Flag
The laser cutter used was the LA-4 Epilog Laser Cutter.

#### Creating the Outline to Cut
##### Creating the DXF file
First, I need to take a "picture" of the front of the flag arm to send it to Inkscape. This is done by exporting the surface as a DXF file. It is done by right clicking the surface, selecting the export DXF option, setting the name of the file, and just clicking green checkmarks and oks. As seen below:


<img width="2406" height="1304" alt="makingtheflag" src="https://github.com/user-attachments/assets/fa3ae210-77f3-4fbf-b62b-fdc7eb38af75" />

##### Sending the File to InkScape then Epilog
To be able to send the file to the laser cutter, we were taught to send it via InkScape. To do so, I dragged and dropped the file into it, positioned the stick at the top of the sheet, hit print, selected the printer, and hit print again to send it to the Epilog Program.


<img width="2702" height="1598" alt="addingthefile" src="https://github.com/user-attachments/assets/921cffd6-c42a-4ec7-a394-912db698d4c4" />

#### Cutting Settings
After sending the file to Epilog, I then adjusted the settings. Well, after a couple of tries. Because I am cutting, I set the process type to vector and bumped up the power to 100%. After that, I set the frequency to 20% like we used in Lab 9. Lastly, I had to cut a couple times to find the right speed. Originally I set it to 20% speed but it didn't cut all the way through for some reason. After some trial and error, 5% was the number that let the laser to push on through to the other side. The rest I kept at the default settings like what was recommended in class.


<img width="599" height="773" alt="image" src="https://github.com/user-attachments/assets/6272b2cd-3175-40bb-a9e8-f614df5189fa" />
#### General Setup
With everything ready to go, I just had to set the printer up. For my laser cut, I will be using the LA-4 laser cutter found in the Fab Lab. First I made sure the ventilation was on and that I opened all the slots in the ventilation tubing connected to my chosen laser cutter. I also turned on the pump under the laser cutter as well. After pushing the wood to the top left corner of the machine, I then leveled the bed with the focus gauge. Lastly, I used the camera to make sure that ever was aligned. 


<iframe width="560" height="315" src="https://www.youtube.com/embed/scZ9aAzxKdE?si=FjOiJb2ZNj_LGJy5" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
#### Cutting 
After everything ready to go, I set the file to the laser cutter and hit the start button


<iframe width="560" height="315" src="https://www.youtube.com/embed/zYV0X4wtl3Q?si=2smQcDDoMP7aQ715" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
#### Testing
Before I could seriously test the flag, there was one problem. As will be shown in a second, the power supply that I was going to originally turned out to be broke. So the following test is after I got the new power supply in part two. To start, I first tested the thicker stick. I screwed it into the servo arm, uploaded the code that would swing the arm in full motion back and fourth to test an extreme situation, attached the servo to the arduino, and ran the code.  I wasn't expecting a good result but....


<iframe width="560" height="315" src="https://www.youtube.com/embed/6W-l8zJQge0?si=amXyh12BXif4sreH" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


It worked far better than I imagined. I knew the wood was light, but this was running without a hitch. At this point, I decided to just not make any more cuts or adjust the model. This work perfectly fine, and I didn't want to waste the last bit of wood left for the class. 

#### One Last Touch
There was just one piece missing left for the stick, well, its flag. To add a flag, I cut off a small square piece off a completely shredded shirt I was going to throw out. Then I glued it to the top of the stick. Now it is complete


<img width="3000" height="4000" alt="20261123_223044" src="https://github.com/user-attachments/assets/e7778171-49bc-4797-8d44-b7044f18112a" />



### Testing the Circuit
It should be noted that I will show only the final assembly at the 
#### One Problem
With everything setup, it was finally time to test the circuit. Except, there was a bit of a problem. Originally, I was going to use both the MB V2 Power Supply (shown below) and its personal wall plug that were included in the Arduino kit to power the servo separately. This was to ensure that the servo would be powered up to the max. However, I could not get the circuit to work in time for the peer to peer presentation that was to signify the end of Part 1 of this project. As it turns out, it was because the power supply was broken (this will all be explained in part 2). So to actually finish this, I have to treat the new replacement power supply as the bridge that connects part 1 and part 2. In other words, some sections of part 1 had to be retrofitted with the new power supply to test this sections components and really the entire circuit.

#### Post Assembly 


#### Results
In the end, the code worked excellently. There were some issues with flag starting later than I desired as well as some jitter, but the rest worked out great. Now for Part 2.

<iframe width="560" height="315" src="https://www.youtube.com/embed/36qSXxo-n5k?si=nIi9DZkzqZeFhJsW" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>



## Video Presentation 

<iframe width="560" height="315" src="https://www.youtube.com/embed/TObCjmWLiPo?si=zfPKFojwugD1C8uL" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
