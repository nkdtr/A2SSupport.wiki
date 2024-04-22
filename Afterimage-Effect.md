![image](https://github.com/nkdtr/A2SSupport/assets/10055954/2167d309-848c-4f8e-b539-73570fe950ed)  
A2S Version 1.9 provides a component to add afterimage effects.  
It is a bit heavy because it spawns Actors, but it is a useful effect.  

Caution:  
This is only for AnimSpriteRender component (provided by A2S).  

# How to use
## 1. Attach component  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/7cab1e05-e574-4876-af73-b924639d2ddb)  
Add BP_SpriteAfterImageSpawner to an actor which has AnimSpriteRender component.  

## 2. Activate
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/924a6b67-ec0e-4855-950a-f1300a22039d)  
This component is not activated by default.  
Use Activate function or check "Auto Activate" in the Details.  

# Customization
You can control the appearance of afterimages by creating materials or changing the properties.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/35639311-68a7-4a52-8bf3-e0751685af81)  
## Properties
### -CaptureMaterial:
The material used to create textures for afterimages.  
This is less likely to be modified.  

### -SpawnRate
Number of spawned afterimage sprite per second.  

### -AfterImageMaterial
The material that determines the appearance of the afterimage sprites.  

### -LifeSpan
### -ColorOverTime  
Used in the standard (provided) AfterImageMaterial to define the colors and opacities of afterimage sprites over time.  

### -AutoActivate
If checked, the afterimage effect will be active when the game starts.  

## Examples
### 1. Default
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/9ff6f64f-7495-4bdb-ad19-2508844976ef)  

### 2. Spawn Rate
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/0d640a68-13fc-4e35-bfa8-bb83cf666c1a)  
Spawn rate can be modified in the Details of the component.  

### 3. Color
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/1b6041ed-2478-4eee-b13c-820251a6c71b)  
You need to create a pair of LinearColorCurve and CurveAtlas.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/0801c62b-1996-4e7c-86c6-52c67bf3571c)  
Of course, replacing AfterImageMaterial also works.  

### 4. Using sprite colors
（The latest version of A2S contains this material as "M_SpriteAfterImage_Colored").  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/529aae4b-5e71-467c-a079-fdaae0499c51)  
You need to your customized material (based on provided M_SpriteAfterImage).  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/0389e703-6b6c-4b76-92f7-d08a8ad786bd)  
Use the RGB channel of the "Texture" in some way.  