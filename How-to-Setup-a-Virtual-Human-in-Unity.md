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
3. Add the following components:
   * VH Character Profile
   * Mecanim Character
   * Gaze Controller_IK
   * Facial Animation Player_Animator (not currently working)
   * Head Controller
   * Blink Controller
   * Saccade Controller
   * Generic Male Adult Gesture Map
   * BML Event Handler
   * Character Controller -> MecanimManager (in scene)
   * Cutscene Prefab -> Cutscene01 (in scene)
   * Trim BML Timing When Parsing -> Off

   Optional:
   * Animator Messenger
   * Listening Controller
   * Mirroring Controller

   Note: Refer to values used for the component fields in the reference images of an example CC virtual human.

4. Ensure changes saved.
5. Drag prefab into scene at approximate location of Civilian Kevin; disable Civilian Kevin object in scene.
6. Play scene and test the virtual human's capabilities and dialogue.

# Character Creator 5 Additional Steps

New CC5 characters may have additional brow, eye lash and facial hair child layers inside the FBX which include blend shapes but do not animate by default with the corresponding Animator Controller. Instead, an "Override" Animator Controller with specific assets must be setup for the character. 

<img width="555" height="875" alt="Unity_Ride_Visemes" src="https://github.com/user-attachments/assets/f146c24c-f8fb-4085-a81a-22886414bd22" />

1. Top menu, select RIDE > Visemes
2. In the Visemes window, drag the desired CC5 asset prefab to the Character Root field (e.g. ccJohn)
3. Ensure Output Folder path is correct to save generated assets
3. Drag the associated base Animator Controller to the window (e.g. CCMaleAnimatorController)
4. Click Generate All to generate all the face shapes specific to this character, using all the skinned mesh renderers present on this character (attachments, beards, etc.)
5. Click Create Override Controller to generate the override mentioned above and assign it to the prefab.
<img width="558" height="438" alt="Unity_Controller_Override" src="https://github.com/user-attachments/assets/fe70026d-0840-49b1-98b8-a38ebb3403b7" />

# Reference Images

<img width="626" height="1262" alt="CC_VH_Components1" src="https://github.com/user-attachments/assets/867af9a9-605a-4c37-a6f3-b701b210e4b6" />

<img width="627" height="1321" alt="CC_VH_Components2" src="https://github.com/user-attachments/assets/c76926fa-e089-43d4-82ff-348f167fc26e" />

<img width="627" height="1175" alt="CC_VH_Components3" src="https://github.com/user-attachments/assets/ad2e1cfd-064e-49b9-8a38-75fbb651aec5" />

