![image](https://github.com/nkdtr/A2SSupport/assets/10055954/ebe00ea1-6e7b-4743-8632-a0ea00d084ec)  

# Preparation
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/e8337b8e-2470-4365-afe4-8f243b86f18e)  
To enter the Paper2D / PaperZD workflow, check "Output Paper2D Assets" on the left bottom of the main Editor Utility Widget(named EUW_AnimSpriteCapture).  
Then Paper2D sprites and flipbooks will be generated when the capture is performed.  
The capturing procedure can be seen in the video below.  
[![Video](http://img.youtube.com/vi/n7JTS03zo6c/0.jpg)](https://youtu.be/n7JTS03zo6c)  

## Paper2D Sprites
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/3117880d-7a06-4893-827d-f5ebacebc6ed)  
Automatically clipped sprites are generated with properties filled and ready to use.  
### Pivot and pixel per unit  
Automatically set.  
Sprite character can be shown the same size and the same position as the original (captured) character.  
### Normal map  
Automatically set.  
This does not have an effect with the default material (unlit sprite material).  
You need to use set a lit material on the Sprite or Flipbook component to show the character.  
[![Video](http://img.youtube.com/vi/D7Z-B7ca7pA/0.jpg)](https://youtu.be/D7Z-B7ca7pA?t=64)

### Sockets
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/77215bb9-d1ca-4a14-9d09-d8f3d0525712)  
If "SocketNames" are specified in CaptureSettings, captured socket transforms are automatically reflected into sprites.  
Bone names are also valid here.  

## Paper2D Flipbooks
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/4986addc-9594-4ee4-9b56-dbe9df4b21c4)  
Flipbooks are also generated for each animation and direction (if set).  
Framerate is set automatically and the animation is shown the same speed as the original skeletal animation (if its speed is not modified in the EUW).  
[![Video](http://img.youtube.com/vi/D7Z-B7ca7pA/0.jpg)](https://youtu.be/D7Z-B7ca7pA)  

## PaperZD Multi-directional flipbooks
[PaperZD in Code Plugins - UE Marketplace](https://www.unrealengine.com/marketplace/en-US/product/paperzd)  
PaperZD is a plugin that makes development of sprite based games significantly convenient.  
Sprites and flipbooks made with AnimToSprite works well with it.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/83ea6ba8-5b72-4709-bd78-a94ce9426434)  
By setting multiple "Rotations" in the capture settings, flipbooks for each direction are created.  
Set them in PaperZD AnimationSequence to define multi-directional animation.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/3f681340-ae6b-4a62-8818-fe56d4145675)
