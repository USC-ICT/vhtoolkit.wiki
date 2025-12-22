# Unity Projects
The Virtual Human Toolkit (VHToolkit) consists of a Unity application that includes characters, nonverbal behavior generation, and nonverbal behavior realization, together with integrations to audio-visual sensing, speech recognition, natural language processing, and text-to-speech services. It comes with two sample Unity projects, for each of its main rendering pipelines:
* URP (Universal Rendering Pipeline): lower fidelity graphics that run on all platforms, including mobile and the web
* HDRP (High Definition Rendering Pipeline): higher fidelity graphics that mainly run on desktops

Choose whichever project best fits your hardware platform. Both projects are feature par, only differing in the Unity rendering pipeline used. For details on downloading and installing Unity, see below.

# AI Cloud Services and API Keys
The VHToolkit uses AI Cloud services. The provided [executable release](https://github.com/USC-ICT/vhtoolkit/releases) can be run directly out of the box. For the Unity projects, you'll need to create and enter your own API keys in the configuration file. Most of these service offer a free tier. For the sample project, the main required services are:
* [Azure Speech](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-to-text), for speech recognition. In the Azure console, [create a Speech resource](https://learn.microsoft.com/en-us/azure/developer/intro/azure-developer-create-resources) and create an API key from the API Access menu. 
* [ChatGPT](https://openai.com/api), for natural language processing. In the Organization Settings of the API Platform, select the [API Keys](https://platform.openai.com/settings/organization/api-keys) menu to create your key. 
* [AWS Polly](https://aws.amazon.com/polly), for text-to-speech synthesis. In the AWS Console, create an AWS Polly resource, and [create an access key and a secret key](https://docs.aws.amazon.com/polly/latest/dg/getting-started.html). 

To add your own API keys to the VHToolkit, in Unity:
* Use the Debug menu at the top left and go to the Config sub menu
  * <img width="348" height="140" alt="image" src="https://github.com/user-attachments/assets/2dedcbd8-797f-4494-b69c-7907a3785099" />
* Click Open Folder Location and open the ride.json file
* Add your keys to the appropriate sections:
  * AzureSpeech
  * OpenAIChatGPT
  * AWSPolly
* Save the file
* Restart the Unity project 

# Unity Packages

The VHToolkit is powered by the [RIDE](https://ride.ict.usc.edu) platform, which is distributed through packages. These packages can be used independently for Unity-based AI development, with native integrations with AWS, Azure, OpenAI, and Stability AI, among others. 

The VHToolkit Unity sample projects use the following packages:
* RIDE.Cognition: contains interfaces, implementations, and samples for audio-visual sensing, speech recognition, natural language processing and text-to-speech
* RIDE.VH: contains the interface, implementation, and sample for nonverbal behavior generation

Both packages automatically pull in dependent packages, including RIDE.Abstract and RIDE.Core, which contain the main RIDE API and implementations for core functionality, including logging, configuration, web service interfaces, etc.

# Hardware and Software Requirements
* Unity version: 6000.1.5f1
* Unity Editor system requirements
  * [Unity 6000.1](https://docs.unity3d.com/6000.1/Documentation/Manual/system-requirements.html)
* Development environment: 
  * Main development OS: Windows
  * IDE: MS Visual Studio 2022
  * Supporting tools: Git; required for certain Unity packages
  * Lip sync generation for pre-recorded audio: [FaceFX](https://facefx.com) (requires separately license)

# Unity Download and Installation
* Download and install the [Unity Hub](https://unity.com/unity-hub)
* Run the Unity Hub and log in with a Unity account
* Note there's no need to download a Unity version yet

# Loading the Unity Project
* Choose a project folder per the preferred rendering pipeline, either VHUnityHDRP or VHUnityURP
* In the main project folder, run 'runUnity.bat' for Windows, or 'runUnity.sh' for MacOS
  * Note that this automatically downloads the proper version of Unity if it has not yet been installed
  * Note that for MacOS, this requires [Mono](https://www.mono-project.com). To install Mono, first install [Brew](https://brew.sh), then from a terminal type 'brew install mono'
* Open and Play the main scene, Assets/Scenes/SampleScene

# Navigating the SampleScene
* Guidance for use of the scene is displayed in the initial Overview menu of the [Debug Menu](https://github.com/USC-ICT/vhtoolkit/wiki/Debug-Menu) in the upper left of the screen. 
  * <img width="637" height="359" alt="HDRP_VH_01" src="https://github.com/user-attachments/assets/47a5b514-26c2-4fb8-a199-3eab0c8a7161" />
* Advance to the Main panel and click *Character* and select from characters made in-house by the ICT, or a sub-set of characters from the Microsoft Rocketbox Avatar library.
  * <img width="637" height="359" alt="HDRP_VH_02" src="https://github.com/user-attachments/assets/800feb95-937d-4501-9635-dbdf2821afce" />
* Use the various capabilities buttons to switch and compare different cloud services.

# Build Profiles

* The default Build Profile is for Windows, and includes only the SampleScene. VH character asset bundles will download at runtime, similar to when playing in-editor. 
  * Note, if generating a local standalone build, initial compile may take 1.5+ hours due to HDRP/URP shader compilation. The subsequent iterative compile times will be much quicker.
