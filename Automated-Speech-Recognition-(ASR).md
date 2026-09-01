# Purpose
Provides speech recognition through 3rd party providers.

# Organization
ASR functionality is part of the RIDE Cognition package. In Unity, it is part of the RideSystemsCognition prefab.

# Approach
RIDE provides an ISpeechRecognitionSystem interface that can be implemented for various ASR providers. The user speaks into the microphone, the data is used locally or sent to a cloud service to be processed, and text is returned. Depending on the specific ASR provider, additional features may be present (e.g., continuous speech recognition, end of sentence detection, in-progress partial recognition). 

## Main Functions and Events

To start/stop recognizing, use:
* StartRecognizing();
* StopRecognizing();

Use the following events to handle responses from the system:
* RecognizingStarted
* RecognizingStopped
* PartialSpeechRecognized (if supported by the implementation: intermediate results as recognition is ongoing)
* SpeechRecognized (final result)

Other configuration settings:
* AutoSilenceTimeoutSeconds: gets or sets the timeout (in seconds) after which recognition stops if no speech is detected
* InitialSilenceTimeoutSeconds: gets or sets the timeout (in seconds) to wait for the first spoken word before aborting recognition
* IsRecognizing: gets whether recognition is currently active.
* RecognizedSpeech: gets the most recently recognized speech.
* SelectedMicrophone: gets the name of the currently selected microphone.
* SetMicrophone: sets the microphone to be used for input, by name.
  * Note that some implementations do not support changing the microphone

## Implementations 

### Cloud Services

Includes Azure Speech, OpenAI Realtime, ElevenLabs, and Gemini. These cloud services can be used on most hardware platforms and OS’s. All except for Azure Speech use a REST API. 

For Azure Speech, VHToolkit has two implementations:
* Most platforms use SpeechRecognitionSystemAzure, which uses the [MS Speech SDK](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-sdk). See this [GitHub sample](https://github.com/Azure-Samples/cognitive-services-speech-sdk) for details.
* WebGL uses SpeechRecognitionSystemAzureWebGL, using the [Cognitive Services Speech SDK for JavaScript](https://learn.microsoft.com/en-us/javascript/api/overview/azure/microsoft-cognitiveservices-speech-sdk-readme?view=azure-node-latest).
 
Azure requires a key, see [Getting Start](https://github.com/USC-ICT/vhtoolkit/wiki/Getting-Started).

### Mobile

Can leverages native ASR for both iOS and Android, using the 3rd party Unity asset [KKSpeechRecognizer](https://assetstore.unity.com/packages/tools/audio/mobile-speech-recognizer-73036). Due to the Unity Asset Store's licensing agreement, its packages can not be redistributed. Developers can add them to the VH sample projects themselves. Please [contact us](https://vhtoolkit.ict.usc.edu/vhtk-download.html) if you have any questions.

The default is using a cloud ASR service (e.g., OpenAI, Azure).

### Windows

Uses Windows’ native speech recognition feature. This requires Speech Recognition to be enabled in the Windows Settings. See [here](https://support.microsoft.com/en-us/windows/use-voice-recognition-in-windows-83ff75bd-63eb-0b6c-18d4-6fae94050571f) for details, for both both Windows 10 and 11.

### Whisper

Local endpoint, running as a Docker container. Use the load and unload scripts in \RideServices\Services for Faster Whisper. See [here](https://github.com/USC-ICT/vhtoolkit/wiki/Set-Up-Local-AI-Services-with-Docker) for setup details.

# Limitations
Requires 3rd party software, see above.

# Known Issues
Requires microphone authorization from the hardware.