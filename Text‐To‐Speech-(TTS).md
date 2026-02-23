# Purpose
Generate character speech audio files from text.

# Organization
RIDE Cognition package:
* AWSPollyTextToSpeechSystem
* ElevenLabsTextToSpeechSystem

3rd Party Services: [Amazon Polly](https://docs.aws.amazon.com/polly/) & [ElevenLabs](https://elevenlabs.io/) for generation of audio, [FaceFX](https://facefx.com/) for generation of lipsync information 

# Approach
Text-to-speech (TTS) can be used offline to create placeholder or final content, or in real-time to create dynamic speech using natural language processing. The character speech is sent to a 3rd party provider, together with a voice name. The resulting audio is processed further.

## Real-Time
RIDE TTS Systems’ main functions are:
* SystemInit(): Set up 3rd party services credential through the RIDE config system, requests available voices, and sets the viseme mapping to match visemes to that of FaceFX (the basis of VH lip-sync setup)
* StartTextToSpeechGeneration(): requests audio per the provided text and voice
* GenerateAudioSpeechMap(): requests timing information in order to generate lipsync schedule 

# Limitations
* Amazon Polly and ElevenLabs require dedicated user accounts and subscriptions
  * Note that any API keys are provided for demonstration purposes only; please replace them with custom keys for any other purposes. See https://ride.ict.usc.edu/support/documentation/config-file/ for details.
* TTS voices require a phoneme/viseme schedule in order to be used for real-time lip sync
* Audio-files may take some time to appear in the Unity editor; it is advised to force asset database refresh

# Known Issues
* The VHToolkit may only support a subset of the features offered by the external TTS API. For adding more control over the TTS request or to see alternative methods of sending and receiving information, see the external documentation (e.g., for ElevenLabs: https://elevenlabs.io/docs/api-reference/text-to-speech). 
* Similarly, the VHToolkit typically sends the agent text as-is to the external TTS service, which may offer more fine-grained control: https://elevenlabs.io/docs/overview/capabilities/text-to-speech/best-practices
