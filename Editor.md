This page explains how to create an AnimSpriteSet.

An AnimSpriteSet is a combination of textures and information describing how they will be trimmed and displayed as a sprite.



# How To Make AnimSpriteSet

AnimSpriteSet is the data format handled by this plug-in and used to render the sprites.
It contains multiple animations and corresponds to a single sprite character.

[![youtu.be](http://img.youtube.com/vi/n7JTS03zo6c/0.jpg)](https://youtu.be/n7JTS03zo6c)

## Opening Editor
First, opening an empty level is recommended since the editor adds actor(s) on the current level.  
And then run EUW_AnimSpriteCapture (Just click the tool bar button).  
![ToolBarButton](https://github.com/nkdtr/A2SSupport/assets/10055954/899b68f0-6bac-4cd6-a1f2-0973ded9a9f2)

## Editor parts description
![A2S_Editor_parts](https://github.com/nkdtr/A2SSupport/assets/10055954/1594cef8-fdcb-4d8c-ae84-d6cac960976d)

### ①AnimSpriteSet
Creating new AnimSpriteSet

Press "New SpriteSet" button to create a new AnimSpriteSet.

Existing AnimSpriteSet

Set "Sprite Set" in ordinary way.

D&D / Select in content browser->arrow / Choose from the dropdown list.

### ②Common capture settings

Here are the basic settings for capturing.

These settings can be overridden for each animation.

Details of the settings are described below.

### ③Animation list(combo box) and new animation
#### To create a new animation
Enter a new animation name in the textbox to the left of the "Add" button and then press the "Add" button to create a new animation.  

#### To select an existing animation
Choose from the combobox below the text "Select Animation".  

### ④Preview Sprite
A preview of the animated sprite is displayed here.  
The display scale, orientation (if set), and animation speed can be changed via controls.  

### ⑤Capture Buttons
Caution : Before doing this, animation should be set in the ⑥Animation specific capture settings. 

#### Layout
This button places actors and a frame indicating the capture area, allowing you to preview how they will be laid out on the texture.  
Back view may be the best for this.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/5b875e42-6229-4890-8ee3-33c39b2e5c2f)


#### Capture
Capture is performed and textures are generated.  
Textures are generated in the same folder as the AnimSpriteSet.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/614f7378-d7d4-429b-93f7-3b1bbccf9bda)  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/db5122ed-76e4-4062-984b-beee4d6ed502)  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/85a56206-f2d7-44d0-a866-0d7461876429)  


### ⑥Animation specific capture settings
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/907b8fd7-c969-4ddf-ad70-bc48e9213bb3)  
First, the Animation section must be set up.  
For "Anim to play" you can use AnimComposite as well as AnimSequence.  

Other items inherit common settings(②), but can be overridden by turning on the checkboxes on the left.

# Details for the Capture Settings
## Properties:

### [Cell Size]
This determines the size of the sprite in the scene and its resolution on the texture.  
There are two ways to specify them.  
- By Resolution : Sprite's size is determined by PixelSize and resolution("ResolutionX" and "ResolutionY" properties)  
- By Size : Resolution is determined by PixelSize and Sprite's size("Cell Size" property)  
"PixelSize" property is a common item that specifies the size of a single pixel in unreal units.  

### [Pivot UV]
Specifies the pivot point by a value relative to the sprite's size.  
(0.5, 0.5) means the center of the sprite.  
(0.5, 1.0) means the bottom center of the sprite.  

### [Frame Rate]
Specifies the number of frames per second.  
A higher number of frames allows for smoother animations, but increases the texture size.  

### [Socket Names]
Transforms are recorded for the specified sockets.  
This doesn't work well with Billboard materials (because they transform sprites according to the viewpoint).  

[![youtu.be](http://img.youtube.com/vi/vyiRM2_jcp8/0.jpg)](https://youtu.be/vyiRM2_jcp8)

### [Model]
Here, you specify the shape data that will be used as the source of the sprite.  
Two model types are available.  
-Actor Class : Actor class (BP is good, too) with SkeletalMeshComponent  
-Skeletal Mesh : Skeletal Mesh asset  
-Static Mesh : Static Mesh asset  
"Model Direction" property specifies which is the "forward" direction of the model.  
In most SkeletalMesh, Y+ is the forward direction, and in Actor, basically X+ is the forward direction.  

### [Cloth Sim]
If checked, cloth simulation is enabled during capture.  

### [Animation]
Specifies the original animation of the sprite.  
AnimSequence and AnimComposite are available here.  

### [Rotations]
Rotation applied to the model.  
Multiple values makes multi-directional sprite (requires more texture size).  
This button allows you to switch the rotation of the preview.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/dcdd6b62-ea0d-40cc-9264-1056df6ca008)  

### [Border Settings]
Mainly for outlines.  
"DepthGapThreshold" specifies the depth gap (in unreal unit) threshold to make in-silhouette lines.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/c326c0df-8b3b-42a8-81c9-c0ec99a70f4c)
Small "DepthGapThreshold" case (lines appear around the right arm)  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/aea9b24f-eb93-4fad-852d-06a48e37cb86)
Large "DepthGapThreshold" case

# Other Features
## To use modular characters

You need to create an Actor Blueprint to create a modular character sprite.

### 1. Static Mesh parts:
Simply attach a StaticMeshComponent to a Bone or Socket.
![Swordman01](https://github.com/nkdtr/A2SSupport/assets/10055954/b56f2bd3-6eec-4afb-91cf-edaca44b156f)  

### 2. Skeletal Mesh parts with animation:
Caution : this character is not contained in the package
![Goblin01](https://github.com/nkdtr/A2SSupport/assets/10055954/bec001de-069e-415e-b4d0-60848835a0ce)

To sync skeletal meshes, there are some optionss.

#### 1 : SetLeaderPoseComponent (old : SetMasterPoseComponent)
![Goblin02](https://github.com/nkdtr/A2SSupport/assets/10055954/d64423af-d571-4a8d-811f-6bf95e476e1d)  
Use MasterPoseComponent (Leader Pose Component in UE5.1 and later version) to combine the base SkeletalMeshComponent with the parts(they need to share the skeleton).  
[Modular Characters in Unreal Engine | Unreal Engine 5.0 Documentation](https://docs.unrealengine.com/5.0/en-US/modular-characters-in-unreal-engine/#masterposecomponent)  

#### 2 : AnimBP
If skeletons differs between the base skeletal mesh and the parts, you need to use AnimBP to match the poses.  
Place the parts mesh under the base mesh in the hierarchy and parts should have AnimBP that copies / retargets poses from base.  
![CopyPoseFromMesh](https://github.com/nkdtr/A2SSupport/assets/10055954/4d7c4326-b6c5-4817-a327-d240618c7e56)  
![RetargetPoseFromMesh](https://github.com/nkdtr/A2SSupport/assets/10055954/ee1298d1-27ec-4a1f-865b-45fbf674938a)  

## Retouching
Textures can be exported (as .TGA files) and retouched in Photoshop or other image editors.

* before  
![SwordmanSideAttack_BaseColor](https://github.com/nkdtr/A2SSupport/assets/10055954/134d4f7d-eb7e-4319-91c8-f9e730cfb5c0)  

* after  
![SwordmanSideAttack_BaseColor_retouch](https://github.com/nkdtr/A2SSupport/assets/10055954/92096a4e-a3b1-405f-b213-8d3e7e0cd9bb)  

A slash effect have been added.

By reimporting this over the original texture, the effect is added to the sprite animation.  