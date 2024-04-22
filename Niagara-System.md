Anim To Sprite supports capturing NiagaraSystems partially.  
![20231018114251](https://github.com/nkdtr/A2SSupport/assets/10055954/8ca1c5b4-28ef-49af-9921-bd8b35689db2)

# Limitations
## Input
NiagaraSystems for ATS need these conditions:  
* Emitters need to be deterministic (fixed random seed)
* Emitters need to be CPU sim
* Materials should be opaque or masked, and its color is output to BaseColor
* NiagaraComponent needs to be attached to an Actor
  * Engine-provided Notifies in AnimComposite does not work for this.
  * ATS provides an alternative for this

## Output
The same spec as those without NiagaraSystems.
It means:
* Sprites have Colors/Masks and Normals (no alpha/add blend)
* Lit

# How to setup
## NiagaraSystem and material
NiagaraSystem needs to be deterministic.  
 Check "Determinism" in emitter properties.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/d1a43c14-de0a-4a0f-b048-f354d644d6fe)  
Blendmode of materials for renderer needs to be Opaque or Masked.  
BaseColor needs to be connected.  
## ActorBP and Capture  
### NiagaraOnly Actor  
Attach NiagaraComponent to plain ActorBP.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/bc7ac1f4-8174-469c-bac9-7cf492ec581d)  
Since it doesn't have Skeletal animation, the length of animation needs to be set explicitly.  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/fd09b804-d216-4dbe-a6d1-43a35da6aff0)  

### Character-Attached  
Attach NiagaraComponent to SkeletalMeshComponent then it will follow skeletal mesh animations.
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/d66c292d-7af8-4439-9a0b-6a6c9b7d8385)  

If you don't want Niagara effect to be always shown, uncheck "Auto Activate" and set some ComponentTag.  

Then use AnimNotify_ActivateNS to turn on and off it (in AnimComposite or AnimSequence).  
![image](https://github.com/nkdtr/A2SSupport/assets/10055954/a5f99ecf-6415-4230-9a41-069ae2b210d9)


