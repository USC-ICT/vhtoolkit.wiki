# Purpose

Process user video (e.g., webcam) and optional audio to extract features. Can be used for mirroring behavior, backchanneling, and feature extraction. 

# Organization

* Cloud: 
  * [AWS Rekognition REST service](https://aws.amazon.com/rekognition), requires API key
  * [Azure Face](https://learn.microsoft.com/en-us/azure/ai-services/face/overview-identity), requires API key. Not publicly available, requires permission for access
* Local: 
  * Endpoint for [OpenFace](https://github.com/CMU-MultiComp-Lab/OpenFace-3.0), a comprehensive toolkit for facial feature extraction, supporting face landmark detection, action unit detection, emotion recognition, and gaze estimation.
  * Endpoint for [DeepFace](https://github.com/serengil/deepface), an open source face recognition and facial attribute analysis (age, gender, emotion and race) framework for python, wrapping state-of-the-art models. 

# Approach

VHToolkit captures data from a commodity webcam and provides an analysis of head pose, emotional facial expressions, and user characteristics (e.g., gender, age), with optional acoustic voice analysis, see table below.

| Emotion | Head Pose | Characteristics |
| :---- | :---- | :---- |
| Anger: 0 \- 1  | Pitch: double | Gender: string |
| Contempt: 0 \- 1 | Roll: double | Age: double |
| Disgust: 0 \- 1 | Yaw: double | HairColor: string |
| Fear: 0 \- 1 | ForeheadOccluded: bool | Glasses: string |
| Happiness: 0 \- 1 | EyeOccluded: bool | Mustache: 0 \- 1 |
| Neutral: 0 \- 1 | MouthOccluded: bool | Beard: 0 \- 1 |
| Sadness: 0 \- 1 |  |  |

These attributes can be extended if a new implemented technology provides additional data. All audio-visual sensing functionality is defined in a C\# Sensing namespace. A C\# interface (ISensingSystem) extends the core ISystem interface and provides a SensingRequest and SensingResponse, which are extensions of the core Request and Response classes. Finally, three specialized C\# interfaces define the main sensing capabilities: ISensingEmotionSystem, ISensingHeadSystem, and SensingCharacteristicsSystem.

Each has their own Request and Response definitions that are more specialized than the general Sensing ones. These three abstract interfaces are implemented with the specifics for AWS Rekognition and DeepFace. The latter is running as a local endpoint, so that for both local and cloud services, the API uses the same REST-based approach. The Request gets constructed from 1\) the general REST web call required information (e.g., Endpoint, Key), 2\) to be requested results (e.g., emotions, gender), and 3\) the webcam image data. The resulting object and asynchronous callback function uses the central RIDE web services functionality, which 1\) sends the web request, 2\) awaits the response, and 3\) provides the result to the specialized Sensing system that made the request. This system will process the result (a JSON text string) and return a C\# object to the callback.

```cs
   Globals.api.systemAccessSystem.GetSystem<ISensingEmotionSystem>(m_awsRekognition.id).AnalyzeEmotions(m_imageData, OnCompleteEmotion);    

   void OnCompleteEmotion(SensingResponse r)  
   {  
       m_uiEmotions.text = "Surprise: " + r.surprise;  
   }
```

## Local Services

Use the load and unload scripts in \RideServices\Services for OpenFace 3.0. See [here](https://github.com/USC-ICT/vhtoolkit/wiki/Set-Up-Local-AI-Services-with-Docker) for setup details.

# Usage

The ISensingSystem interface provides a SensingRequest and SensingResponse, that get specialized further into ISensingEmotionSystem, ISensingHeadSystem, and SensingCharacteristicsSystem. 

To request Emotion information from AWS Rekognition:

```cs
   Globals.api.systemAccessSystem.GetSystem<ISensingEmotionSystem>(m_awsRekognition.id).AnalyzeEmotions(m_imageData, OnCompleteEmotion);   
```

With:

* ISensingEmotionSystem: the type of RIDE system  
* m_awsRekognition: the RIDE system defined, initialized, and registered earlier  
* AnalyzeEmotions: the Sensing function to process Emotion data  
* m_imageData: the image from the webcam  
* OnCompleteEmotion: the callback function

Once a response has been received, the callback function is called:

```cs
   void OnCompleteEmotion(SensingResponse r)  
   {  
      m_uiEmotions.text = "Surprise: " + r.surprise;  
   }
```

With:

* SensingResponse r: the serialized C\# object created from the returned JSON   
* m_uiEmotions: a UI text field to display emotion information  
* r.surprise: the surprise value from the returned Sensing object

# Limitations

* Especially with cloud services, latency and bandwidth issues may result in slower results. There is a tradeoff between quality and speed, by choosing the image compression level. The interval between sending each image can be set in the code. 

# Known Issues

* N/A