# L11 – Snap Fit Design for SLA Printing

## Snap Fit Research and Modeling Principles
### Choice of Snap Fit Type
As will be seen, my design for this project became way more advanced and time consuming than I anticipated. For that reason, I decided to stick with the straight cantilever snap fit since it is simple and as well as the fact I have now used it several times for this class giving me some experience to work with. 

### Cantilever Snap Fit Key Design Principles
#### Elastic Deformation
Arguably the most important principle to follow is that the cantilever beam should only elastically deforms, as in when the snap fit is bent, it should be able to return to its initial position without permanent changes. 

#### Delfection and Undercut
The article seems to treat the two almost as the same thing. Directly related to elastic deformation, the cantilever snap fit bends to allow the hook to pass over the mating component. Once the hook reaches the recess, the cantilever recovers toward its original position and locks the components together.

#### Materials
Every individual material has its own inherent mechanical properties mainly caused by its unique combination of internal structure and composition of the material. This directly affects how rigid and elastically elastic the material is so it is crucial to take this in consideration. This 

#### Root 
The fixed end of the cantilever is the most vulnerable cross-section because of the high bending stresses. A rounded transition between the cantilever and its supporting wall reduces stress concentration. Given the below graph and according to the article, .6 is pointed out to seemingly be the most optimal choice. However, it then goes on to say this is not accurate since it could result in sinks in voids. In reality, the .6 is acceptable because that section warning the use of it is specifically for injection molding and not SLA printing. 


<img width="1428" height="739" alt="image" src="https://github.com/user-attachments/assets/2b94f2c8-62fc-4492-8108-2102e5877185" />


#### Taper
Tapers can also be used like the root fillet radius to give further support to the beam and decrease strain. My straight beam the material uneven strain distribution, with maximum strain occurring at the root. According to the article, tapering reduces this problem by gradually decreasing the thickness of the cantilever from the root towards the hook. This allows the cross-section to correspond more closely to the bending moment acting along the arm, resulting in a more uniform strain distribution


<img width="1352" height="986" alt="image" src="https://github.com/user-attachments/assets/632fe44c-7e2f-4e50-9d28-76e6f069599c" />



### Mechnical Principles that Govern Performance

#### Governing Equations for Rectangular and Straight Cantilever Beam
The mechanical principles that govern the performance of my selected snap fit is dependent on the deflection and deflection force found in the article


<img width="1821" height="1252" alt="image" src="https://github.com/user-attachments/assets/519ce32b-e3f1-42ab-9125-adf907b67219" />


#### Deflection and Permissible Strain Relationship
Looking at deflection equation for my snap-fit, the deflection (y) and the strain (ε) are on the opposite sides of the equation both as numerators. What this means is that they are directly proportional with one another. Furthermore, the article states that the length of the undercut can be considered equal to the deflection in this equation. Meaning that if two Cantilever snap fits have the same geometry (length and height), but are made of different materials that give a different permissible strain, this means that the material with the larger permissible strain can take longer undercuts.

#### Undercut and Mating Force Relationship
Next, by rearranging the deflection and deflection force equations as shown:

<img width="2281" height="1237" alt="image" src="https://github.com/user-attachments/assets/d5933be6-202a-441c-b5bb-78d550b38dcc" />


It it shown that the Force and the deflection are also in a linear relationship with one another. Continuing with the line of thought that the undercut is considered to be equal to deflection, this essentially changes this relationship to show that the deflection force and the length of the undercut are directly proportional to one another. Meaning that as more force is applied, the longer the undercut needs to compensate for it. However, that force is not the mating force, but they do have a relationship with one another. Using the equation given in the article, I can relate the two and see how the mating force affects the undercut.

<img width="1356" height="765" alt="image" src="https://github.com/user-attachments/assets/d4b7ef39-50e3-4a4a-897a-9b896206ec79" />

As seen, again the undercut is directly proportional to the undercut, so it also holds that as the mating force increase so does the deflection/undercut increase.



#### How Stiffness and Geometry Affect Flexibility and Assembly Force
Stiffness is just the resistance to deform like via bending or compression/stretching.  These properties affect this deformation resistance, which has an affect on how much force is needed to apply to bend the beam to a certain distance. The dimension and shape of the geometry needed to combat a force applied to the snap fit is dependent on this stiffness. Having to look online what represents stiffness and flexibility in these equations I found stiffness (k) is k = P/Y and flexibility (C) is simply the inverse where C=1/k. What this shows is that stiffness is directly inversely proportional to flexibility (no surprises there). What the stiffness equation also shows (and taking into account mating and deflection force also being one to one) is that as stiffness increases, so does the force needed to put the snap fit in place (again no surprises). For geometry, by rearranging the previous equations (and knowing the two forces are directly proprtional we can find the following result:


<img width="1153" height="1237" alt="image" src="https://github.com/user-attachments/assets/dcfd62df-c3e9-47d8-aaba-d69498476f5f" />



This means that for force, as base doubles the force doubles with it and are directly proportional; as height doubles 8x the force is needed so they are cubically proportional; and that as length doubles 1/8th of the force is needed so they are inversely cubically proportional. The relationship between geometry and flexibility are the opposite, as base doubles then the flexibility splits in half and so they are inversely proportional; as the height doubles then flexibility decreases by 1/8th and are inversely cubically proportional; and lastly as as length doubles then the flexibility increases by 8x so they are cubically proportional.

### How SLA resin properties influence the allowable deflection and overall geometry 
The properties of SLA resin affect how much the cantilever can bend without cracking or breaking. Brittle resins may require longer, thinner arms and smaller undercuts to reduce strain. Stiffer resins require more assembly force, while resins that can withstand more strain allow greater deflection and more freedom when designing the snap-fit geometry.


## Snap Fit CAD Design
As stated before I used a straight cantilever beam to save time figuring out how to use other ones. I decided to make a case for my Arduino Uno. To do so I downloaded a replica Arduino Uno CAD, created an assembly, and built the case around it with supplemental help from measuring a real arduino.

NOTE: The process for making this took far longer to make then I anticipated. It got to a point that a ton of dimensions and parts were dependent on other parts in the assembly so showing exactly how this was made is no longer viable. I will try to show the general idea of what I did. The following is not the order in which I made case, it ended up being all over the place
### Creation of the Base
#### Base of the Base
To start, I built a base surrounding the bottom of the Arduino, with holes around the parts of the bottom of the Arduino that sticks out. This was the only part the model that was not accurate, so I had to measure the bottom of a real one in order to correctly build around it. Afterwards I simply built another layer under it to not have any components hanging out. Lastly I built a thin layer at the top to set an offest boundary surrounding the arduino to make sure it had enough room.



<img width="1165" height="1135" alt="image" src="https://github.com/user-attachments/assets/7059bcf7-eedd-4624-a5e7-6cd5e63e6c46" />


<img width="1293" height="605" alt="image" src="https://github.com/user-attachments/assets/26f28f41-ca38-4ab7-a83f-f4e15f2b58fd" />


<img width="1553" height="975" alt="image" src="https://github.com/user-attachments/assets/75e8558b-b48d-43a4-a105-cb16f2583379" />

#### Building the Poles
Next, to keep the Arduino in place, I added circles to the base where the Arduino had its holes and extruded some poles (which I later adjusted to match along with the top part of the case).

<img width="1769" height="1209" alt="image" src="https://github.com/user-attachments/assets/d8ab8bd3-93bb-41c8-8409-3dae94d336f3" />


<img width="1419" height="803" alt="image" src="https://github.com/user-attachments/assets/c7e97bd3-e410-427c-b289-339fae1d34ad" />


#### Adding a Wall
Next I added the wall, which the height I based on the top of the case and the beams I made later.

<img width="1131" height="597" alt="image" src="https://github.com/user-attachments/assets/e9b4de3c-43d7-4088-98ba-88b2293921c0" />


### Creating the Snap Fit
Note I added the root radius after everything was finished to make alignments easier and since the front root would blend with the wall of the top of case.
#### Parametric Design
##### Pre-Set Parameters
To create the beam this time around, I decided it would be best to build around a pre-set length instead of the base and height that I have done before. For one, this made it easy to not make the case way too tall, the base and height can be built around but the case would look ridiculous if it was way too high. Second, this made it easy to adjust the connection between the undercut and the parts of the case that it would hook on. Additionally, I decided I would use three snap fits and using the same 5lbf force I have used before, therefore I only used a third of a 5lbf force for my calculations. Lastly, I simply rearranged the equations that I found in the "Undercut and Mating Force Relationship" section from earlier to solve for the base and height, only using ε = σ/E.
##### Material Parameters
To find the rest of the parameters, I went to [the FormLabs website and grabbed the material properties for their material](https://formlabs.com/products/grey-resin/) that I will use for the print. There are couple things to keep in mind. For one, I used all the material properties for the material post curing at 60 °C for 15 minutes since it maximized the strength and elasticity of the material. Second, they only gave the Ultimate Tensile Strength of the material and not the elastic strength of the material. To try and reduce the chances of breakage, I used a factor of safety of 3 to try and reduce the chances of breakage. Lastly, it gave the Flexural Modulus instead of the youngs modulus, but I read that for types of resin material like this, it is ok as a substitue. 
##### End Result
This left me with the following to use for my parametric design:

<img width="1213" height="699" alt="image" src="https://github.com/user-attachments/assets/7252043a-e60d-4d5c-9570-87a2d05b18f3" />

#### Creating the Beam
To create it, I simple created a rectangle with its base and height equal to the parameters, then I extruded it to the length I decided on.

<img width="1547" height="1047" alt="image" src="https://github.com/user-attachments/assets/504bdfce-334b-4078-8101-cf8303929457" />


#### Creating the Undercut
For the undercut, I simply created a 45-45-90 triangle at the end of the beam and made sure the undercut was equal to the deflection.

<img width="889" height="809" alt="image" src="https://github.com/user-attachments/assets/136b1e6a-8b33-438e-9cd0-c186876f7678" />


#### Cutting the Head
The thin tip would likely break off and it would make the case longer than necessary, so I also decided to cut it off a little.

<img width="1023" height="841" alt="image" src="https://github.com/user-attachments/assets/30d603c0-72de-4ccb-9bf8-45ee270453ce" />

### Start of the Top of the Case
#### Making the Base
Next I made the top of the case, where I started by drawing an outline of the bottom case. I set the poles to be flush with it


<img width="673" height="447" alt="image" src="https://github.com/user-attachments/assets/f602a964-00cd-4ecb-84d0-04d27e874d46" />
#### Adding the Snap Fit
Next, I added the Snap Fits and mated them a set distance around the edges of the top case. This was so I could then build the bottom case around it.


<img width="1163" height="1031" alt="image" src="https://github.com/user-attachments/assets/e831d310-1da6-464e-bfda-a37deb8cd99e" />

### Back to the Bottom
#### Cutting the Slots
After going back to the bottom, I then used the snap fits to cut the slots for them to fit in and the place where the undercut would lay. I made sure to give a little room to the undercut side of the beam so that it would not mesh with the case itself.


<img width="855" height="871" alt="image" src="https://github.com/user-attachments/assets/0f8791ff-6c6c-45e7-8d91-e3b4de295606" />


<img width="1521" height="1295" alt="image" src="https://github.com/user-attachments/assets/6ff7fe71-1fd5-4d9b-a96f-dc96c2e22154" />


### Having to Optimize for Printing Volume and Time
At that point, I thought I was finished (I did the other side but I no longer have that version). But when I place it in PreForm, I realized by creation was way too large and so it used too much material and would take an immense amount of time. Therefore I decided to go back to the model.
#### Adding "Vents"
My first idea was to add little slots into the sides of the model where all that material was not needed. To do so I made several rectangles with equal shapes and distances away and cut them out of the model. This actually solved the problem of actually using the model since now wires can stick out of the sides. 


<img width="1045" height="823" alt="image" src="https://github.com/user-attachments/assets/c43a5c42-b823-4dda-bdd9-e74284d6de22" />
#### Cutting Corners
Next, I decided to cut out a bunch of unnecessary material on the outer edges of the model. I tried to keep the thickness on the edges as constant as possible.


<img width="1073" height="855" alt="image" src="https://github.com/user-attachments/assets/2a316f89-2b31-4717-8452-dd22a72cc2b7" />
#### Cutting the Vents
The vents also had a ton of uncessary material, so I also sliced them up a bit while trying to give it a decent shape.


<img width="1101" height="971" alt="image" src="https://github.com/user-attachments/assets/de4cc106-d222-47eb-ada5-8d56838b53ba" />

### Back at the Top
Going back to the Top, I actually earlier traced a part of the earlier form of the bottom section. Once the bottom was finished, I went back and retraced and cut out the same things I did for the bottom.


<img width="1301" height="1083" alt="image" src="https://github.com/user-attachments/assets/f1205340-6a42-45df-8ec4-c815b869c81a" />


<img width="1069" height="965" alt="image" src="https://github.com/user-attachments/assets/b8d9b719-6279-43c1-8c15-7a54203091c3" />

#### A Little Shape Up
Lastly, I just cleaned up the slot around of the beam to make sure it would fit in without meshing while printing.

<img width="1275" height="821" alt="image" src="https://github.com/user-attachments/assets/3f7c91cd-ecb1-4e23-bf32-ee47b1db413e" />

#### Guiders for the Poles
For the last part of this step, I then added guiders for the poles so that when the case would be inevitably shaken around, they wouldn't easily break.

<img width="1267" height="1195" alt="image" src="https://github.com/user-attachments/assets/748fe4a1-76de-4c78-8b35-f09d35e4d636" />

### Adding Fillets
Once I finished, I had to export the bottom and top from the assembly to be able to even use them. Once I did, I finished the model by filleting the edges to try and make it look better.

<img width="961" height="939" alt="image" src="https://github.com/user-attachments/assets/daf32a43-39c8-48df-a53c-0bb5fbf75658" />


<img width="1075" height="1027" alt="image" src="https://github.com/user-attachments/assets/4e49b3c3-d571-4967-b21f-148dacd3395c" />


### Finished Result
As seen below, the end result came out well and they match up perfectly.


## Preprocessing and 3D Printing
Sadly, although the model came out well. It took me so long that I was unable to find the print it until the morning before class. In order for it to print within a reasonable time, I had to make some sacrifices that ended up hurting the final print greatly.

### Machine and Reason Used
I used the HallowedDodo Form 4 printer with the Grey V5 resin. The later of which I had to use in order to make sure the calculations for my snap fit to actually work.

### Build Orentation
To shorten the time as much as possible, I decided to just lay the cases "flat" on the Form 4. The z height is what slows the print greatly One issue this causes was that it allowed cupping in the little indents where the bottom of the Arduino would stick out. This really wasn't a major issue since that part of the case really didn't need dimensional accuracy. What major problem it did cause was both sides of the case to bend inwards a little bit that threw off the slots for the snap fit. This later forced me to have to sand a bit to get things to work acceptably.

### Layout and Support
For the layout and support, I simply allowed the program itself to automatically decide. I certainly don't know how to add the supports manually, and I felt low confidence that I had any idea how to lay them out correctly, so the computer would do a much better job then me

### Final Layout

<img width="1587" height="1059" alt="image" src="https://github.com/user-attachments/assets/34f769a3-977c-4623-81b3-623ec1c2bb8b" />


### Wall Thickness and Resoultion
The Form 4s do not have a wall thickness setting since that is not how SLA works. For the resolution, I used the lowest setting of .1mm layers to speed up the process even further.


### Layer Height, Print time, and Build volume
Do to the size of the print, it took up a very large build volume of about 130 ml and a 428 layer height. Despite that, surprisingly the print only took an 1 hour and a half to finish.

<img width="677" height="285" alt="image" src="https://github.com/user-attachments/assets/b7621813-f6bb-46dd-b759-7083c3f392c0" />
<img width="275" height="859" alt="image" src="https://github.com/user-attachments/assets/8a61f67e-adbe-4988-9067-4d4ebfbadab5" />

### Isotropic or Anisotropic?
[According to FormLabs](https://formlabs.com/blog/isotropy-in-SLA-3D-printing/), standard SLA prints on Formlabs printers are isotropic in their mechanical properties because resin layers chemically bond across layer boundaries during printing and post-curing. They specifically state that "as each layer is formed, the resin monomers react and form covalent bonds providing high degrees of lateral strength, but the polymerization reaction is not driven to completion; rather, the print process is modulated in a way that keeps the layer in a semi-reacted state called the green state... As the next layer is cured, the polymerization reaction will also include the groups on the previous layer, thus forming covalent bonds not just laterally, but also with the previous layer. This crosslinking is typical of all SLA printing processes. That means that on a molecular level, there is little to no difference between the Z-axis and the XY plane in terms of chemical bonds”


## Post-Processing
### Finished Print 
<img width="4000" height="3000" alt="image" src="https://github.com/user-attachments/assets/d6dfa81c-b2f5-481e-acee-17b577d8fa85" />


### Washing
After the print, I just ran it at the preset settings the fab lab has it at, so about a 5-10 minute wash


<img width="3000" height="4000" alt="image" src="https://github.com/user-attachments/assets/79e15a29-a783-46ec-bf9f-211994248519" />

### Curing
The data sheet that FormLab gave for my math required that I run the curing at 60* C for 15 minutes

<img width="3000" height="4000" alt="image" src="https://github.com/user-attachments/assets/9f50f026-dead-4862-85b0-91932ec7c3c5" />


<img width="3000" height="4000" alt="image" src="https://github.com/user-attachments/assets/46cdda4a-afc5-4867-a31b-027e0be1338d" />


### Supports
The supports were easy to take off, I just hacked them off with some clippers and it took me about 7 minutes.

<iframe width="560" height="315" src="https://www.youtube.com/embed/G_bshb3w0z0?si=W7CQ4KZVoNmlW-th" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Curing Affects
After printing with the Form 4, post-curing makes the resin stronger and stiffer, which can reduce the flexibility of the cantilever. Curing can also cause slight shrinkage, which may affect how tightly the snap-fit parts fit together

### SLA vs FDM
SLA parts generally have more consistent mechanical properties in different directions, while FDM parts tend to be weaker between layers. Standard SLA resins can also be brittle, although flexibility and strength depend on the specific resin used.

### Surface finish and dimensional precision
The Form 4 generally produces smoother surfaces, finer details and more accurate dimensions than FDM printing. This is useful for snap-fits because it allows for more precise undercut geometry and better contact between the mating parts. The problem is that it is easier to really mess up the print if you orentate it poorly like I did.

### Final Print
<img width="4000" height="3000" alt="image" src="https://github.com/user-attachments/assets/050113cc-d04d-4820-80ee-a84c5937d2cb" />


<img width="3000" height="4000" alt="image" src="https://github.com/user-attachments/assets/6e5bf048-43fd-40a3-9a11-6b9b9dd811a5" />

## Validation

### Were adjustments needed to achieve the ideal fit?
In order for me to get the fits to work well after the printing went poorly, I was forced to sand the slots for the fit A LOT. It took literal 45 minutes of careful sanding to get something acceptable. Just look at the picture below to see how messed up it was 


<img width="4000" height="3000" alt="image" src="https://github.com/user-attachments/assets/64e50ac7-6a10-4d35-aad9-5f28e29b40f9" />

### Does the snap engage securely?
After a ton of sanding, I was able to get it to fit securely. It locks into place and it would take enough force to break it for it to let go.

### Is the fit too tight or too loose?
The reason it takes a lot to force it open without pushing the snap fits is because the snap fits are very tight.... with the walls. Due to the horrible print job, the clearances with the sides of the wall are nonexistence and it adds a lot of friction which helps give it support.

### Assembly Video
<iframe width="560" height="315" src="https://www.youtube.com/embed/1YjWd2Zhlks?si=5FEEpTyrxHVYqhHt" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Lessons Learned

### Challenges Designing for Resin Flexibility and Clearance
One challenge was figuring out how much the resin could actually bend without breaking since FormLabs did not give the elastic strength of the material. To compensate for this, I decided to use a factor of safety of 3 and used the flexural modulus. Another issue was giving the snap fits enough room to bend while still making sure the case would fit securely together. Although everything lined up in the CAD model, the actual print ended up bending inwards, which got rid of a lot of the clearance and general dimesnions I had accounted for.

### SLA Tolerances and Print Orientation
What I learned from this project is that just because SLA printing is more dimensionally accurate does not necessarily mean the print will come out that way. In my case, I prioritized print time over print orientation, which ended up costing me about 45 minutes of sanding just to get the snap fits to work acceptably. If I were to do this again, I would spend more time figuring out the proper orientation and give the snap fits a little more clearance.

### SLA vs FDM Snap Fits
Arguably the biggest advantage of SLA snap fits is that the material properties are more consistent in all directions, unlike FDM where the direction of the layers can greatly affect where the snap fit breaks. SLA also allows for smoother surfaces and more precise geometries. However, the resin can be quite brittle, and as seen with my print, poor orientation can essentially get rid of the advantage of having better dimensional accuracy.

### Cost, Time, and Resources
Since I used only the labs resources, the cost was only my tuition. In total this project took me 15 hours to complete because of the creation of the model. The only resource I used external to the lab was the replica arduino model I found only that I honestly can not find again since I found it in 3D model search engine.

