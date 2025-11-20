# Purpose

Setup a custom virtual human using an imported [Character Creator](https://www.reallusion.com/character-creator/) asset in the SampleScene of the VHUnityHDRP or VHUnityURP project.

# Requirements

* Latest [VHToolkit release](https://github.com/USC-ICT/vhtoolkit/releases) with Unity VHUnityHDRP or VHUnityURP project.

# Prerequisites

* Completed all Unity import steps for the character, including the building of materials and prefab generation, from the [How to Create and Integrate a Customized Character from Character Creator](https://github.com/USC-ICT/vhtoolkit/wiki/How-to-Create-and-Integrate-a-Customized-Character-from-Character-Creator) tutorial.
* Setup of any cloud-based services not included with the provided project that will be necessary for a customized use case. 

# Steps

1. Open the SampleScene of the respective project. 
2. Select the prefab of the imported CC character.
3. Animator, set Controller to CCMaleAvatarController or CCFemaleAvatarController (refer to steps in the next section for "Override" controller) and set Avatar to CC_Default_AvatarAvatar
4. Add the following components:
   * VH Character Profile (add voice(s), NonverbalBehaviorGeneratorSystemCCFemale or Male, and custom prompt)
   * Mecanim Character (set Starting Posture and Voice Name)
   * Gaze Controller_IK
   * Facial Animation Player_Animator (not currently working; however, set Animator to the current CC prefab)
   * Head Controller (set Neck Transform Name to current CC prefab transform, e.g. CC_Base_Head; Nod Amplifer as 10)
   * Blink Controller (set Eye Lid Controller Params values according to current CC, e.g., 045_blink_lf and 045_blink_rf) 
   * Saccade Controller (set Eye Transform Names according to current CC, e.g., CC_Base_L_Eye and CC_Base_R_Eye; Mode -> Listen, Magnitude Scalar as 0.6; expand and ensure Eye Transform Name, Is Inverted -> Off) 
   * Generic Male Adult Gesture Map
   * BML Event Handler (set Character Controller to MechanimManager (in scene) and Cutscene Prefab to Cutscene01; Trim BML Timing When Parsing -> Off)

   Optional:
   * Animator Messenger
   * Listening Controller (set Head Controller to current CC)
   * Mirroring Controller (set Character to current CC)
5. Add SoundNode as child object to CC prefab.

   Note: Refer to values used for the component fields in the reference images that follow of an example CC virtual human.

6. Ensure changes saved.
7. Drag prefab into scene at approximate location of Civilian Kevin; disable Civilian Kevin object in scene.
8. Play scene and test the virtual human's capabilities and dialogue.

# Character Creator 5 VH Additional Steps

New CC5 characters may have additional brow, eye lash and facial hair child layers inside the FBX which include blend shapes but do not animate by default with the corresponding Animator Controller. Instead, an "Override" Animator Controller with specific assets must be setup for the character. 

<img width="555" height="875" alt="Unity_Ride_Visemes" src="https://github.com/user-attachments/assets/f146c24c-f8fb-4085-a81a-22886414bd22" />

1. Top menu, select Ride > Visemes
2. In the Visemes window, drag the desired CC5 asset prefab to the Character Root field (e.g. ccJohn)
3. Ensure Output Folder path is correct to save generated assets
3. Drag the associated base Animator Controller to the window (e.g. CCMaleAnimatorController)
4. Click Generate All to generate all the face shapes specific to this character, using all the skinned mesh renderers present on this character (attachments, beards, etc.)
5. Click Create Override Controller to generate the override mentioned above and assign it to the prefab.
<img width="558" height="438" alt="Unity_Controller_Override" src="https://github.com/user-attachments/assets/fe70026d-0840-49b1-98b8-a38ebb3403b7" />

# Reference Images

Refer to the components and their values in the reference images below for successful setup of an example CC virtual human prefab.

<img width="626" height="1262" alt="CC_VH_Components1" src="https://github.com/user-attachments/assets/867af9a9-605a-4c37-a6f3-b701b210e4b6" />

<img width="627" height="1321" alt="CC_VH_Components2" src="https://github.com/user-attachments/assets/c76926fa-e089-43d4-82ff-348f167fc26e" />

<img width="627" height="1175" alt="CC_VH_Components3" src="https://github.com/user-attachments/assets/ad2e1cfd-064e-49b9-8a38-75fbb651aec5" />

