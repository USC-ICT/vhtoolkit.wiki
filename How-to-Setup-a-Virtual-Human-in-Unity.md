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

# Reference Images

<img width="760" height="1418" alt="ccJohn02" src="https://github.com/user-attachments/assets/8181ccf7-60f7-4117-bc4d-88791890db03" />

<img width="747" height="1258" alt="ccJohn03" src="https://github.com/user-attachments/assets/d187659c-df4b-44b1-9282-43bffc4e39eb" />

