# Purpose

Utilize the CC Character Setup automation tool to quickly setup a custom virtual human using an imported [Character Creator](https://www.reallusion.com/character-creator/) asset in the SampleScene of the VHUnityHDRP or VHUnityURP project.

# Requirements

* Latest [VHToolkit release](https://github.com/USC-ICT/vhtoolkit/releases) with Unity VHUnityHDRP or VHUnityURP project.

# Prerequisites

* Completed all Unity import steps for the character, including the building of materials and prefab generation, from the [How to Create and Integrate a Customized Character from Character Creator](https://github.com/USC-ICT/vhtoolkit/wiki/How-to-Create-and-Integrate-a-Customized-Character-from-Character-Creator) tutorial.
* Setup of any cloud-based services not included with the provided project that will be necessary for a customized use case. 

# Steps

1. Open the SampleScene of the respective project.
2. Unity top menu, select Ride > CC Character Setup.
3. In the left pane, select the prefab of the imported CC character.

<img width="1573" height="1279" alt="CCSetupTool1" src="https://github.com/user-attachments/assets/92cdea87-979b-4f64-b9f2-d2e29d5b3c28" />

4. The top section of the right pane will indicate if all necessary files of the built character folder structure are Found (green) or Missing (red). The VH Prefab will report Missing, which is expected. If any of the other assets are Missing, proceed to Step 1 and use the CC Importer tool to complete building of the character assets. 
5. Under Step 2, change the AnimationController and Starting Poster to either Male or Female depending upon the imported CC character.
6. Although set automatically based upon best practices from internal pipeline testing, modify any fields as necessary for creation of the VH. Ensure Neck and Eye Transforms match values in the FBX. 
7. Click Configure and Create VH Prefab. The automated process will add and configure the necessary VH related components and add a SoundNode to a new _VH prefab in the same Prefabs character folder. Also, its entry will now appear green in the left panel.

<img width="402" height="149" alt="CCSetupTool2" src="https://github.com/user-attachments/assets/450dc02f-d58d-4aa1-a3e2-474be8d04bbb" />

<img width="544" height="211" alt="CCSetupTool6" src="https://github.com/user-attachments/assets/e3838818-6a14-4adc-9567-6f587cf8fc55" />

8. Add the new character _VH prefab to the SampleScene under Characters > CC in the hierarchy and position it at the origin. 

<img width="398" height="259" alt="CCSetupToolHierarchy" src="https://github.com/user-attachments/assets/b1f8d2c4-e24e-42f1-a4a4-4a6b2b48e068" />

9. Select the prefab and populate the following component fields not handled by the CC Character Setup tool:
   * VH Character Profile, add to NVBG the NonverbalBehaviorGeneratorSystemCCFemale or NonverbalBehaviorGeneratorSystemCCMale scene object
   * Eyelid Controller_Blend Shapes, set Dependencies Blink Controller and Gaze Provider values to current CC prefab
   * BML Event Handler, set Character Controller to MechanimManager (in scene) and Cutscene Prefab to Cutscene01f
   * Listening Controller, set Head Controller to current CC prefab
   * Mirroring Controller set Character to current CC prefab

<img width="692" height="118" alt="CCSetupTool3" src="https://github.com/user-attachments/assets/35b6ac22-202d-4cbf-9afd-bfee55d8e97b" />

<img width="689" height="123" alt="CCSetupTool4" src="https://github.com/user-attachments/assets/467d30e8-6f0d-4866-b689-e913d834e584" />

<img width="690" height="540" alt="CCSetupTool5" src="https://github.com/user-attachments/assets/3db5ce27-7d8b-4f45-b908-b8c14e0e2eb4" />

10. Once finished, hide the CC prefab by unchecking the corresponding box in the Inspector tab.

<img width="244" height="83" alt="CCSetupInspector" src="https://github.com/user-attachments/assets/c993ab0f-6b2d-4e41-9c99-f6d7fb692cb9" />

11. Ensure all changes saved.
12. Play scene and test the CC VH's capabilities and dialogue.

# Troubleshooting

* Refer to the [How to Setup a Virtual Human in Unity - Manual](https://github.com/USC-ICT/vhtoolkit/wiki/How-to-Setup-a-Virtual-Human-in-Unity-%E2%80%90-Manual) tutorial for more details on the VH components and recommended values. 

* If the jaw of the CC VH remains open during idle animations at run-time, remove the bone reference from the avatar definition using the following steps: 

   In the CC prefab Animator component, select the Avatar to find it within the Project pane and select it. 
   * Click Configure Avatar
   <img width="573" height="121" alt="Avatar_Mapping" src="https://github.com/user-attachments/assets/1aad386a-ca5e-4c5f-ad4c-a0afba869caa" />
   
   * Under Mapping, select Head
   * Select the Jaw field and clear the transform by selecting None

   <img width="571" height="645" alt="Avatar_Mapping_1" src="https://github.com/user-attachments/assets/eb3a1cd6-87b5-453f-a3b6-eb6ca0f8399e" />

   * Click Apply then Done to exit the configuration screen
  