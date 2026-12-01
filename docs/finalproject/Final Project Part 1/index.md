# Final Project Part 1

## Research


### Spiral Design Process
The Spiral Design Process is an iterative, risk-driven approach where a project repeatedly moves through planning, risk analysis, engineering, and evaluation rather than trying to create the final solution in one attempt. Barry Boehm's original Spiral Model emphasizes identifying and reducing the most important risks during every cycle. For the first part, planning establishes the objective of the current iteration, requirements, constraints, resources, and what needs to be accomplished next. Next, risk analysis identifies uncertainties or possible failures and explores ways to reduce them before investing too much time. Then, Engineering involves designing, modeling, manufacturing, and testing a prototype. Lastly, Evaluation compares the result with the original requirements and feedback, revealing what should change during the next cycle. This repeated structure allows each prototype to become progressively more complete and less risky. For this project, I could use each spiral to test one uncertain feature before committing to the full prototype. For example, if my design uses a FDM press fit, I could first manufacture a small tolerance test. I would evaluate its fit, modify the dimensions or print settings, and then begin another spiral. This approach would reduce wasted material and let testing evidence guide the final design. 


### FDM anisotropic
FDM creates parts by depositing plastic filament as individual lines of material and stacking those lines layer by layer. Because the lines are continuous while neighboring lines and layers depend on bonding with one another, the finished part does not have identical mechanical properties in every direction, which is called anisotropy. Throughout this semester, we learned that FDM polymers shows that build orientation and raster direction significantly affect tensile strength and stiffness, with the bonding of the layers of often creating the greatest weakness in specific directions. This matters if my prototype contains a clip, bracket, hook, hinge, or other part that experiences bending or pulling. If the main load tries to separate printed layers, the component could fail sooner than the same geometry oriented so the filament paths run along the load. Therefore, I would orient important FDM parts so major forces act mainly along the deposited roads rather than pulling layers apart. Other ways we learned in class include increasing wall layers, improving part thickness around stressed areas, using smaller layer heights where appropriate, increasing bonding through suitable extrusion temperatures, and adjusting raster direction or infill. As we learned, choices like orientation and layer height can greatly improve mechanical performance. Anothery way is that material choice is also important because different thermoplastics have different toughness and layer bonding behavior. While anisotropy is mostly a disadvantage, I can orient filament paths to reinforce the directions in which the prototype needs the greatest strength.


### SLA Shrinkage
SLA resins shrink because resin molecules move closer together as they crosslink during curing. It is important to sperate the changes in volume caused by curing from the dimensional error measured on a finished part. As I have learned in class, curing shrinkage has about a 3–11% range. But I never had the chance to confirm this since I simply used test coupons to figure out how to work around the overall dimensional changes with SLA. Using online research as a substitute, [Formlabs reports that](https://formlabs.com/products/grey-resin/) its Form 4 Grey V5 resins are can achieve up to ±0.15% XY dimensional tolerance under its stated printing conditions. Formlabs also notes that orientation affects dimensional accuracy and that parts printed directly on the build platform generally show less warpage and shrinkage (I wish I learned that for Lab 11). This also shows that resin formulations can therefore behave differently rather than sharing the 3-11% range. What this would mean for an assembled prototype, I would need to avoid designing important connection points with nominal sizes. What I would do is print a small coupon test first simulating my design, measure it with calipers, then adjust the dimensions in CAD.


### Laser Cut kerf
Kerf is the width of material removed by the laser beam during a cut. Because material disappears on both sides of the laser, not taking this into account can make an outside part slightly smaller and an internal opening slightly larger than the CAD geometry. If one thing I learn from lab 9, is that kerf is not one fixed value. Tt changes with material (even the between the exact same material), thickness, focusing, optics, power, speed, and the particular machine. For example,[ the Epilog Fusion Pro spec sheet](https://support.epiloglaser.com/laser-machine/fusion-pro/tech-specs/) states that it has a range of 0.1–0.5 mm for its kerf, but it also notes that lens choice and material thickness affect kerf characteristics. Just like for the other methods of manufacturing, I could make a kerf test coupon in the exact material I intend to use like we did for lab 9. Then I could measure the coupon and then adjust  the CAD geometry or cutting to fit the kerf. Kerf compensation directly affects whether an assembly is loose, sliding, or press-fit. Testing it early would improve joint strength and dimensional accuracy while preventing an entire laser-cut assembly from needing to be remade because every slot is slightly incorrect.


### Avoidance as an Alternative
As will be seen, I quickly realized that my project would likely need to take a significant amount of testing to get everything perfect if I try to solely use snap fits or other techniques with these types of manufacturing. So how can I reduce the amount of time and resources that would require testing, and how to ignore dimensional inaccuracies and problems like kerf? The best way is to simply try to avoid designs that would require such rigorous testing and use connections for parts that simply allow these issues to be ignored. The big savior for my project, was the use of screws. In one way, since both the filament and wood I used were relatively "soft", I can make 


## Problem Definition

### Problem 1 - No Desk Space and Wires Tangle Up
I dedicate a room in my house to my personal workshop and computer room. It is filled to the brim with random trinkets, PC accessories, and tools that take up all of my space. Even to the point that my computer table rarely has any room to place anything on top of it. I have a really nice pair of wired headphones, but it has honestly gotten to the point that I just lay them on the ground and grab them when I need to use them. Furthermore, I have a wired VR headset that I use but the wire constantly gets in the way and gets all tangled up over a session of gaming. Sometimes, I even use the two together when I want excellent audio for games that require moving around but wont rip my Headphone Cord out of my DAC. One idea I thought of is that I can build a custom pulley system for my specific setup. Essentially, it pulls in the wires for both the headphones and VR headset in a way that keeps them suspended in the air or places them on small 3D printed holder when not in use. Then I when I only need to use one of them, I can use a mechanism to let the wires loose so that I can pull on them and use them as need be. Once I am done, I just put the mechanism back and it again pulls on the wire. Additionally, when I want to use both together, I can make a connector that keeps the wires together and allows thems to not get entangled with one another.

### Problem 2 - Terrible at Parking
Another problem I deal with is that I am absolutely dreadful at parking. Every so often when I am not thinking, I drive home and park my car in the garage but either I get way too close to the large rack we have or I leave such a small space in front of the car that it can be hard to get past it. For whatever reason I just can't improve the habit, so over the years my Dad complains to me about every so often. In addition to this 3D lab portion of Sophomore Design, I am also taking Mechatronics I. When this project was getting introduced to us, we started learning in Mech I about the various components in our kit and how we can code to use some of them. In particular, we learned about actuators and I figured out how to code for a servo for a homework. Additionally, we learned about sensors and I found the ultrasonic sound sensor to be really interesting since it uses sound to tell how far away something is. While thinking of problems I could solve for this project, I drove home and my parking drove my Dad nuts. That is when I realized that maybe I could combined what I learned in both classes to solve this problem.


### Problem 3 - 



## Problem Selection
### Choice

### Why?

### How?


## Concept Development
### Approach
The way I was going to attack this problem was to try and make the best models I can from the start. Instead of writing sketches, I decided it was best for my thought process to replicate the setup for the servo and to find replicas of my servo and sensor to build around. My approach was slightly different than was probably expected, but for good reason as will be shown
### Where the Servo Will Attach
My plan to attach the servo to the garage shelves immediately hit a bit of a problem. The bar I planned to attach the servo to was not consistent at all, since the thickness and the "90 degree" bent of it was incredibly variable. Furthermore, the slots in the beam are in an inconsistent shape and are honestly not something I feel I can recreate. This immediately changed my plans for how the servo was to attach (as will be discussed next). Instead of trying to completely replicate the beam, I decided it was best to start with a simplified version of it. Later, this was the right choice since, spoiler alert, everything worked immediately on the first try. 
#### Measurements
Since the bar was not consistent, I decided that I would try to focus specifically on the section I wanted the attachment that connects the servo to the beam would be. First, I found that the thickness was around 1.6mm. The height didn't matter since it was very long, but I also measured the width of it to be around 40 mm (this isn't actually important). Next, for the slot, I simply measured the three circular "holes" and the distance from the top of the slot to the bottom of the slot. I measured the size of the center "hole" to be about 12.6 mm in diameter, and both the top and bottom hole to be about 7.16mm in diameter. Then from the top and bottom, I measured 31.62 mm. Lastly, I measured the distance from the right side of the the center hole to the side of the bar, and I was surprised to find that it was 10mm.
#### Creating Bar and Slot
When creating the model, I made some assumptions. For one, I assumed that the curved top and bottom of the slot were at an equal distance from the center of the slot. Furthermore, although its clear the sides of the slot connecting the holes together were bent outward, I kept them straight for simiplicity.
##### Outline of the Bar
To start I simply created a long rectangle with the roughly 40mm width I measure.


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

