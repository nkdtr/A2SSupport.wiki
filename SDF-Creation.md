A2S Version 1.12 provides an option to create SDF(Signed Distance Field) for sprites.  

![image](https://github.com/user-attachments/assets/deb413e6-7a0b-4314-8a2f-c9dac7252429)  
-None : No SDF  
-Distane : Euclidean distance  
-Manhattan : Manhattan distance    

Resulting texture is like this:  
![image](https://github.com/user-attachments/assets/cfc58ce4-1d83-4a36-a72f-55428be1d43b)  
(You need to disable "A" channel to see this)  
-R channel:Signed Distance(in pixels | positive=outer, negative=inner)  
-GB channel:Direction(normalized) from the closest point  

The use is up to you, but for example:  
-Wide outline (with gradation)  
-Aura-like effect  

To use this feature, a material with the parameter “SDF” is required.  
![image](https://github.com/user-attachments/assets/5c400f06-7499-478a-b632-2103eb696145)  
Created SDF texture is automatically passed into this parameter.  