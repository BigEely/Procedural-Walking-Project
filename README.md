Procedural Walking with IK in Unity

##--How To Implement--
1) Open Animator Controller -> Layers Tab -> Base Layer -> Gear Icon -> Enable IK Pass
2) In Animator Controller -> Parameters Tab -> Create 2 Float Parameters "IKLFootWeight" & "IKRFootWeight" (Used to determine when to use IK)
3) In Character Animations FBX create 2 new Curves -> Title them "IKLFootWeight" & "IKRFootWeight" -> Assign curve values (1 = On, 0 = Off) -> Do this for all animations where you want IK
4) Put Script onto Character Game Object
5) Set GameObject's Tag and Layer to "Player"
6) In Script properties -> LayerMask = Every layer except Player
7) Everything walkable gameObject's tag = "Walkable"
8) Adjust script variables to get desired effect

##--Debug Mode--
1) Green Rays = IK is Active
2) Red Rays = Ik is Inactive
