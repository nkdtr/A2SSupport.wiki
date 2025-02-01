A2S Version 1.12 provides an option to create SDF(Signed Distance Field) for sprites.  

![image](https://github.com/user-attachments/assets/deb413e6-7a0b-4314-8a2f-c9dac7252429)  
-R channel:Signed Distance(in pixels | positive=outer, negative=inner)  
-GB channel:Direction(normalized) from the closest point  
-Euclidean/Manhattan distances supported  

Resulting texture is like this:  
[image]  
(You need to disable "A" channel to see this)  

The use is up to you, but for example:  
-Wide outline (with gradation)  
-Aura-like effect  
