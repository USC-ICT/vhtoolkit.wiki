The VHToolkit defines 5 high-level capabilities:

* Automated speech recognition (ASR): turn user speech audio into text.  
* Audio-visual sensing: process user image data and optional audio data to extract user attributes.  
* Natural language processing (NLP): takes user text input and generates character text output.  
* Text-to-speech generation (TTS): turns character text into speech audio.  
* Nonverbal behavior generation & realization (NVB): creates and executes nonverbal behaviors (e.g., lipsync, head movements, gestures) from character text and speech.

For most of these capabilities, the VHToolkit implements several technology options, both cloud and local, see table below. Local options are typically provided natively by the operating system, or set up by the developer as a local endpoint. 

| Capability | Cloud | Local / on-prem |
|---|---|---|
| Language models (NLP) | Anthropic Claude, AWS Lex, OpenAI ChatGPT, Google Gemini | Ollama, Rasa, vLLM (any OpenAI-compatible endpoint) |
| Speech recognition (ASR) | Azure Speech, Google Gemini, OpenAI Realtime | Faster-Whisper, platform-native (Windows/Android/iOS) |
| Speech synthesis (TTS) | ElevenLabs (incl. voice cloning), AWS Polly, Azure, Google Gemini | Kokoro, Piper, XTTS v2 |
| Knowledge grounding (RAG) | OpenAI semantic embeddings | Unity-embedded lexical, hybrid |
| Sensing | AWS Rekognition, Azure Face (requires MS approval) | DeepFace, OpenFace |

Note that not all technologies are available for all platforms. Local Android and iOS ASR requires separate Unity Asset Store packages and development.