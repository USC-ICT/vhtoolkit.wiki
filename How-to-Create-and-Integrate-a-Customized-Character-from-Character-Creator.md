# Purpose

Set up a new character from [Character Creator](https://www.reallusion.com/character-creator/), prepare it for export, and then import into Unity.

If new to Character Creator, please review the official [Reallusion Courses](https://courses.reallusion.com/home/character-creator) for in-depth tutorials.

# Requirements

* Unity Editor  
* [Character Creator 4 or 5 license](https://www.reallusion.com/character-creator/)
  * Clothing and hair assets, either free or purchased from [Reallusion Content Store](https://www.reallusion.com/contentstore/)
  * Note: CC5 trial version can be used for evaluation purposes (time period of 30 days and 30 Unity .fbx exports)

# Steps

1. Recommend starting with one of the provided CC4 or CC5 base characters
2. Adjust face and body morphs as desired
3. Adjust hair and makeup as desired. 
4. Apply clothing and skin assets as desired  
   * NOTE: Ensure any custom assets are placed in the following local folder on your Windows machine: C:\Users\Public\Documents\Reallusion\Reallusion Custom\Cloth\Others
   * This includes Clothing, Accessory and Hair assets
5. As appropriate, select the clothing assets in the *Scene* tab, and then enable *Smooth Mesh* in the *Modify* tab to improve appearance  
6. Set FacialProfileEditor/Viseme setting to *1:1 Direct*  
<img width="625" height="941" alt="image" src="https://github.com/user-attachments/assets/8011f43a-cbb4-4405-962c-083bd51e3ae2" />

7. Export with settings below (click the gear icon at the top to see all settings): 
   * File/Export/FBX/ClothedCharacter  
<img width="1205" height="879" alt="image" src="https://github.com/user-attachments/assets/01476c16-ee9c-4088-9d57-ba12c56296cd" />

   * Target Tool Preset: Select Unity 3D and FBX Options, Mesh
   * Other Settings: Ensure options checked as in the image; *Use Subdivided Mesh* checked to apply smoothing to the exported assets
   * *Convert Skinned Expressions to Morphs* must be enabled to export viseme blendshapes  
     1. *Mouth Open as Morph* must be disabled. Exporting with both options enabled will create duplicate sets of blendshapes  
   * Make sure the export path is set to an empty folder; while the name of the folder and FBX can be arbitrary, it is good practice to name both the same, after the character name (e.g., ccAaron)

# How to Import to Unity

1. Launch runUnity.bat from the main project folder of the preferred rendering pipeline, either VHUnityHDRP or VHUnityURP
2. Ensure [Character Creator Plugin](https://www.reallusion.com/auto-setup/unity/download.html) is installed and present (Reallusion top menu option)
3. Copy the character folder (e.g., ccAaron) from the previous section into the Unity project's \Assets\Art\Characters; this will import the assets
4. Open the CC plugin window: Reallusion > Import Characters
5. Select the new character from the list on the left side of the window; it should be grey
6. Select desired quality options:
   * Recommend *High Quality Materials* instead of *Basic Materials*
   * Ensure *Bake Separate Prefab* selected
6. Click *Build Materials* button to process the shaders and materials
   * Note: Hair assets may appear white and shiny depending on Unity’s lighting settings. To fix this, select the material of the affected asset and enable *Receive SSR Transparent*
7. Once complete, the character folder now contains several new sub folders, including Prefabs, in which the new character's prefab can be found. This prefab is the basis for turning the character art model into an interactive virtual human, see [the next tutorial](https://github.com/USC-ICT/vhtoolkit/wiki/How-to-Setup-a-Virtual-Human-in-Unity).

# Known Issues
* Some versions of the Reallusion Unity plugin (CCiC Tools) have a bug where one of the eyes is being driven incorrectly. This results in being cross-eyed when playing saccades. The workaround is to turn off the BoneDrive component in the character prefab, part of the Body game object.
