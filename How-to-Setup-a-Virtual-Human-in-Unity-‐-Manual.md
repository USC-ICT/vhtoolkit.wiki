# Purpose

Setup a custom virtual human using an imported [Character Creator](https://www.reallusion.com/character-creator/) asset in the SampleScene of the VHUnityHDRP or VHUnityURP project.

Note, this page outlines the manual approach to perform this task. Refer to the new semi-automated process to quickly integrate a CC VH in projects described in [How to Setup a Virtual Human in Unity - Automated](https://github.com/USC-ICT/vhtoolkit/wiki/How-to-Setup-a-Virtual-Human-in-Unity-%E2%80%90-Automated).

# Requirements

* Latest [VHToolkit release](https://github.com/USC-ICT/vhtoolkit/releases) with Unity VHUnityHDRP or VHUnityURP project.

# Prerequisites

* Completed all Unity import steps for the character, including the building of materials and prefab generation, from the [How to Create and Integrate a Customized Character from Character Creator](https://github.com/USC-ICT/vhtoolkit/wiki/How-to-Create-and-Integrate-a-Customized-Character-from-Character-Creator) tutorial.
* Setup of any cloud-based services not included with the provided project that will be necessary for a customized use case. 

# Steps

1. Open the SampleScene of the respective project. 
2. Select the prefab of the imported CC character.
3. Animator, set Controller to CCMaleAnimationController or CCFemaleAnimationController and set Avatar to the default associated with the .fbx.
4. Add the following components:
   * VH Character Profile, add voice(s), NonverbalBehaviorGeneratorSystemCCFemale or Male (scene object), and custom prompt
   * Mecanim Character, set Starting Posture and Voice Name
   * Gaze Controller_IK, modify Gaze Offset values per character; enable Debug Draw Gaze (and enable Gizmos in Unity Game view) to visualize eye gaze direction at run-time for debugging purposes
   * Facial Animation Player_BlendShape; ensure Viseme Modifiers and Viseme To Blend Shape Mapping values filled out completely. Refer to captures in the following section.
   * Head Controller, set Neck Transform Name to current CC prefab transform; e.g. CC_Base_Head; Nod Amplifer as 10
   * Blink Value Provider, set Eye Lid Controller Params values according to current CC; e.g., 045_blink_lf and 045_blink_rf
   * Eyelid Controller_Blend Shapes, set Dependencies Blink Controller and Gaze Provider values to current CC prefab. Ensure Eyelid Blend Shape Mapping values filled out completely. Refer to captures in the following section.
   * Saccade Controller, set Eye Transform Names according to current CC, e.g., CC_Base_L_Eye and CC_Base_R_Eye; Mode -> Listen, Magnitude Scalar as 0.6; expand and ensure Eye Transform Name, Is Inverted -> Off
   * Generic Male Adult Gesture Map
   * BML Event Handler, set Character Controller to MechanimManager (in scene) and Cutscene Prefab to Cutscene01; Trim BML Timing When Parsing -> Off

   Optional:
   * Animator Messenger
   * Listening Controller (set Head Controller to current CC)
   * Mirroring Controller (set Character to current CC)
5. Add SoundNode as child object to CC prefab.

   Note: Refer to values used for the component fields in the reference images that follow of an example CC virtual human.

6. In the CC prefab Animator component, select the Avatar to find it within the Project pane and select it. 
   * Click Configure Avatar
   <img width="573" height="121" alt="Avatar_Mapping" src="https://github.com/user-attachments/assets/1aad386a-ca5e-4c5f-ad4c-a0afba869caa" />
   
   * Under Mapping, select Head
   * Select the Jaw field and clear the transform by selecting None

   <img width="571" height="645" alt="Avatar_Mapping_1" src="https://github.com/user-attachments/assets/eb3a1cd6-87b5-453f-a3b6-eb6ca0f8399e" />

   * Click Apply then Done to exit the configuration screen
  
   Note: These steps are necessary to ensure the jaw remains closed by default for idle animations. 

7. Ensure all changes saved.
8. Drag CC prefab into scene at approximate location of Civilian Kevin; disable Civilian Kevin object in scene.
9. Play scene and test the CC virtual human's capabilities and dialogue.

# Reference Images

Refer to the components and their values in the reference images below for successful setup of an example CC virtual human prefab.

<img width="628" height="1278" alt="VH_CC_Inspector_01_New" src="https://github.com/user-attachments/assets/001b160e-1c74-416b-93c1-75ef25d3b501" />

<img width="620" height="2185" alt="VH_CC_Inspector_02-Full" src="https://github.com/user-attachments/assets/d40539fd-e4e7-4780-82cb-139a8fc6ca33" />

<img width="627" height="1265" alt="VH_CC_Inspector_03" src="https://github.com/user-attachments/assets/36cda729-0eed-4303-bf79-e38668b9a6f3" />

<img width="630" height="943" alt="VH_CC_Inspector_04" src="https://github.com/user-attachments/assets/57cb6ac3-7c86-4032-bd9d-da91bd827354" />


