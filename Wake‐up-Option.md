# Summary
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/cb86867f-bda9-4b7c-ac86-970fcfffd078)  
Intersections between 3D backgrounds and camera-facing sprites are often problematic, especially in Top-View games.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/bd66453d-499f-4504-9a30-4079da334453)

The Wake-up option eliminates this problem to some extent, but should be implemented with caution because it does not work well from a near-vertical perspective and other side effects are to be expected.  

Caution:  
This is only for AnimSpriteRender component (provided by A2S).  

# How to setup
When using material instances based on embedded materials (M_AnimSprite/M_AnimSprite_Toon), check "bWakeSprite" to enable this option.  
"WakeRate" determines the strength of its effect.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/bd88e376-34ee-4d1b-9d60-9cdd18007e6d)

If you use your original material, just immitate M_AnimSprite.

MF_WakeSprite does the calculation.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/f15f4f49-4fea-43a2-aad1-4ccf0aed3c0a)  

Then check "Use Subdivided Mesh" in the details of AnimSpriteRender component.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/09e1fc21-55da-443a-b3fa-8dbcd311edcf)  

# Technical Explanation
This section describes the actual effect of this option.  
This may help in analyzing the side effects that would occur.  

Wake Sprite option offsets the vertices toward the camera so that the mesh stands vertically.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/e3b57377-326c-4ef2-a8cd-1c6257813d15)  

This requires a subdivided mesh to deter image distortion.  
A2S provides a quad mesh subdivided into 8x8 rectangles.  