The VR solution is based on Unity's template (AR Mobile)[https://docs.unity3d.com/Packages/com.unity.template.ar-mobile@1.0/manual/index.html] that was stripped down to its core functionality: tracking (used for VR). This involved things such as removing surface tracking, movement tracking, and menus related to these functionalities. This method led to a larger amount of boilerplate located in "Assets/Boilerplate" and some preset settings that have been changed over time.

This script comes with a bunch of parameters for fine-tuning. Such as speeds, step heights, margins, et cetera. Make sure to play around with this every time you do changes to the scale of the character.

# Connecting Player With VR & Movement

The VR camera (left from the template) is attached to a prefab called "Character & Camera", which itself is located in the "Player Wrapper" prefab created for holding all player-related prefabs and scripts.

## Movement

The movement is carried out by a script called "PlayerMovement" which is connected to the player camera that's being rotated through VR. It takes the camera rotation around the Y-axis and rotates the player in this direction. To move touch the screen to access the Joystick. The joystick UI is made by using a premade joystick pack found here: "https://assetstore.unity.com/packages/tools/input-management/joystick-pack-107631".The functionality for moving using the joystick lives in the "PlayerMovement" script using the MovePlayer() and JoystickPlayerSpeed(int speedDivision) scripts. They check where you point using the joystick and then determines what speed the player should move.

*Note that the player has a Capsule Collider component to add collisions and a Rigidbody component to add gravity.*

### Climbing/Walking In Stairs

Support for walking on stairs is added and can be found in the method called "StepClimb". It uses two empty game objects which both perform raycasting in the Y-direction the player is looking at, of which one is lower than the other. It works like this:
1. The lower game object (let's say 0.1 from the floor) casts a ray with a distance of 1.0.
2. The ray cast hits a target at a distance 0.9.
3. The script continues and performs a ray cast in the same direction from the upper game object (height 0.3).
4. The ray cast from the upper object doesn't detect a collision.
5. The player moves up a bit.

This logic is similar to the one we use as humans: "Oh, a block is in my way! Can I step on to it? No, it's to high up, so I'll stay here.".