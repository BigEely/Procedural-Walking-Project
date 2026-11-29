## Procedural Walking Animations with IK in Unity
A modular Unity script for bipedal humanoid characters that uses Inverse Kinematics (IK) to dynamically position feet directly on surfaces.  
[Link to IK Script](https://github.com/BigEely/Procedural-Walking-Project/blob/main/Procedural%20Walking/Assets/Scripts/ProceduralFeetPlacementScript.cs)

## Showcase
https://github.com/user-attachments/assets/bd3a3eb3-3b91-4b40-abfc-80bccdde37da

### How To Implement
  1) Open Animator Controller -> Layers Tab -> Base Layer -> Gear Icon -> Enable IK Pass
  2) In Animator Controller -> Parameters Tab -> Create 2 Float Parameters "IKLFootWeight" & "IKRFootWeight" (Used to determine when to use IK)
  3) In Character Animations FBX create 2 new Curves -> Title them "IKLFootWeight" & "IKRFootWeight" -> Assign curve values (1 = On, 0 = Off) -> Do this for all animations where you want IK
  4) Put the script onto the Character GameObject (requires a Character Controller component)
  5) Set the GameObject's Tag and Layer to "Player"
  6) In Script properties -> LayerMask = Every layer except Player
  7) Set every walkable GameObject's tag = "Walkable"
  8) Adjust script variables to get the desired effect

### Debug Mode
  1) Green Rays = IK is Active
  2) Red Rays = Ik is Inactive
