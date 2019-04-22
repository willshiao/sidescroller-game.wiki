### Prefabs

This section describes the prefab assets (Assets/Prefabs) and their current development state. It will be updated intermittently.  Drag these into a new or existing scene to try them out.

## Bat
An Enemy **Bat** object, with a Kinematic Rigidbody2D.
Typically follows the **Hero** (will print error log if can't find him)
Have a chance to do something random (left, right, idle) for a couple seconds, at a random time but at most it is 5 seconds.  
Attack is a melee attack *(with no animation for no)*.  A short ray is cast in the direction the bat is facing to detect if the player is hit or not.
Similarly, a ray is cast to detect walls to prevent the **Bat** from glitch running into walls.
*Currently does not experience gravity and cannot navigate along the Y axis.*
When damaged, **Bat** instantiates damage numbers above its head via a child **CombatTextCanvas**. **This canvas object may need to be assigned to the camera on your scene**.

## CombatText
This is a Text object that is used on a **CombatTextCanvas** to display combat values during a battle (damage, healing, etc).
This is currently referenced on the **Bat** Prefab.

## DumplingHero
The **Hero** Object!
Controllable with keyboard inputs (controls on HeroController.cs).
Experiences all the physics, has a health counter.
Has a tiny rectangular box collider for his body, *which can be weird sometimes*.
Attack is done by enabling and disabling colliders on a child object based on the current sprite of his animation (Animator).  *This should probably be changed to a Raycast or OverlapArea call, for speed and to make body collider larger*.

## GameData
This the **GameData** object contains the Game's data and a display overlay.
**This should be used with the Main Camera Prefab to create the view of the game scene.**
The top parent contains a script mainly to control the scenes that are loaded.
**GameData** has a child Canvas with stock settings. **You will have to assign your scene's Main Camera object to Canvas / Event Camera**


Within the Canvas..
- ScoreText :  the text object that is displaying the score
- EventSystem : used for handling events on the UI
- DebugGUI...
     - Reset Scene : button which resets whichever scene you loaded
     - DebugText : text object to display under-the-hood info to devs in real time

## MainCamera
The **Main Camera** object.
Meant to be used with **GameData**.

## TestCrate
A **Test Crate** that experiences physics, and can be pushed around.

## TestGround
A **Test Ground** block that does not respond to physics.
 






 


