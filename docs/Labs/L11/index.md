# A11 – Motor Selection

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

#### Shape of the Beam
As will be discussed, 


#### Root 
The fixed end of the cantilever is the most vulnerable cross-section because of the high bending stresses. A rounded transition between the cantilever and its supporting wall reduces stress concentration. Given the below graph and according to the article, .6 is pointed out to seemingly be the most optimal choice. However, it then goes on to say this is not accurate since it could result in sinks in voids. In reality, the .6 is acceptable because that section warning the use of it is specifically for injection molding and not SLA printing. 


<img width="1428" height="739" alt="image" src="https://github.com/user-attachments/assets/2b94f2c8-62fc-4492-8108-2102e5877185" />


#### Taper
Tapers can also be used like the root fillet radius to give further support to the beam and decrease strain. My straight beam the material uneven strain distribution, with maximum strain occurring at the root. According to the article, tapering reduces this problem by gradually decreasing the thickness of the cantilever from the root towards the hook. This allows the cross-section to correspond more closely to the bending moment acting along the arm, resulting in a more uniform strain distribution


<img width="1352" height="986" alt="image" src="https://github.com/user-attachments/assets/632fe44c-7e2f-4e50-9d28-76e6f069599c" />



### Mechnical Principles that Govern Performance

#### Governing Equations for Rectangular and Straight Cantilever Beam
The mechanical principles that govern the performance of my selected snap fit is dependent on the deflection and deflection force found in ___________________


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




## Snap Fit CAD Design
As stated before
