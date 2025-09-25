## Purpose
Provides speech recognition through 3rd party providers.

## Organization
### Child objects of RideSystemsVH prefab:
* WindowsSpeechRecognitionSystem
* AzureSpeechRecognitionSystem
* MobileSpeechRecognitionSystem

## Approach
RIDE provides an ISpeechRecognitionSystem interface that can be implemented for various ASR providers. The user speaks into the microphone, the data is used locally or sent to a cloud service to be processed, and text is returned. Depending on the specific ASR provider, additional features may be present (e.g., continuous speech recognition, end of sentence detection, in-progress partial recognition). The main components are:
* SystemInit(): initialize, configure specific ASR provider, and set microphone 
* OnRecognizingStarted(): start recording
* OnRecognizingStopped(): stop recording 

The VH Sandbox demo implements 3 different ASR providers:
* Mobile: leverages native ASR support for both iOS and Android. Uses the 3rd party asset [KKSpeechRecognizer](https://assetstore.unity.com/packages/tools/audio/mobile-speech-recognizer-73036). 
* Azure: provides a cloud service that can be used on most hardware platforms and OS’s. Requires the [MS Speech SDK](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-sdk).
* Windows: uses Windows’ native speech recognition feature. Only works on Windows.

## Limitations
Requires 3rd party software, see above.

## Known Issues
Requires microphone authorization from the hardware.