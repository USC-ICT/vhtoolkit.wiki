The VHToolkit defines 5 high-level capabilities:

* Automated speech recognition (ASR): turn user speech audio into text.  
* Audio-visual sensing: process user image data and optional audio data to extract user attributes.  
* Natural language processing (NLP): takes user text input and generates character text output.  
* Text-to-speech generation (TTS): turns character text into speech audio.  
* Nonverbal behavior generation & realization (NVB): creates and executes nonverbal behaviors (e.g., lipsync, head movements, gestures) from character text and speech.

For most of these capabilities, the VHToolkit implements several technology options, both cloud and local, see table below. Local options are typically provided natively by the operating system, or set up by the developer as a local endpoint. 

| Sensing | ASR | NLP | NVB | TTS |
| :---- | :---- | :---- | :---- | :---- |
| AWS Rekognition (cloud) | Azure Speech (cloud) | Anthropic Claude (cloud) | NVBG (cloud, custom) | AWS Polly (cloud) |
| DeepFace (local Windows) | Android (local) | AWS Lex V2 (cloud) | NVBG (local, (Unity package) | ElevenLabs (cloud) |
|  | iOS (local) | OpenAI ChatGPT (cloud) |  | MS SAPI (local Windows) |
|  | Windows (local) | RASA (local) |  |  |

Note that not all technologies are available for all platforms.