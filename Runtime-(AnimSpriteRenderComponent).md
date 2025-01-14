First, there is two options to show sprites.  
1. A2S native component (only Win64 supported:other platforms are not tested)  
2. Using Paper2D (UnrealEngine builtin plugin for sprites->Visit here)  
 Usually this is the better option.

# Setting up
BP_SideViewPawn (side view) and BP_QuarterViewPawn (quarter view) are provided as samples.

1. Attach UAnimSpriteRenderComponent to your actor  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/fa31556c-80f1-48e9-aeea-24a803a4f7b0)

2. Setup its properties  
![image](https://github.com/user-attachments/assets/0055a1e9-ef61-4b8b-8be2-0a3554a14a86)  
**Anim Sprite Set** : default sprite set  
**Sprite Material Base** : base material to use (see [Materials](#materialinstances) below)  
**Auto Rotate** : enable changing direction of sprite according to the Actor's orientation  
**Use Subdivided Mesh** : if enabled, using subdivided plane instead of two-triangle plane. For [Wake-up option](https://github.com/nkdtr/A2SSupport/wiki/Wake%E2%80%90up-Option)  
**Fix Socket Transform to Billboard** : move socket according to the rotation by billboard material  
**Animation to Play** : default animation to play  

3. Set AnimSpriteSet to it(if it needs to be overridden by Actor)  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/35f0d6e4-a08e-4b3e-a3c9-6e9524557f4e)  

# Sample maps
## SideView [SideViewDemo_P]  
* AWSD : move  
* Space : jump  
* P : switch character  
* L : switch lighting  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/4db18115-ab4c-4f35-9b4c-3e57539009fe)

## QuarterView [QuarterViewMap]  
* AWSD : move  
* P : switch character  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/581517f6-66e4-4be8-9220-6a2bc9cd3eb7)

# Features
## Animation finish callback
A callback is dispatched when the animation playback is complete.  
To receive callback, bind an event to OnAnimationFinished delegate.  
The demo blueprint BP_SideViewPawn is a good sample of its use.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/0aa55a01-b66c-4379-a46f-058cac4ba0f3)

## Auto Rotation

"AutoRotate" option of AnimSpriteRenderComponent determines the appropriate sprite "orientation" (expressed as an image index) from the Actor's orientation.
It is intended to be used with Billboard materials.

QuaterViewMap is a sample of this feature.

## Material(instance)s
### Billboards / Quads  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/e450fa3e-47e5-4f61-bc86-eee4eda2178f)

The Billboard materials (MI_AnimSprite_Billboard / MI_AnimSprite_Toon_Billboard) controls the mesh so that it always faces the camera.  
This is useful when the camera is facing a variable or skewed direction.  

The non-Billboard materials (MI_AnimSprite / MI_AnimSprite_Toon) controls only the size of the Quad.  
This is a better fit for SideView.  
The limited deformation caused by the shader makes it easier to keep the socket position consistent.  

### Toon Lighting / Ordinary Lighting  

Toon materials (MI_AnimSprite_Toon/ MI_AnimSprite_Toon_Billboard) cannot directly obtain information about light sources other than parallel light sources, and lighting is performed through the MaterialParameterCollection (MPC_ToonLighting).  
The best method for setting up light sources is likely to vary from application to application, but BP_LightFinder should serve as a sample.  

For non-Toon materials (MI_AnimSprite / MI_AnimSprite_Billboard), no special precautions are required abount lighting.
