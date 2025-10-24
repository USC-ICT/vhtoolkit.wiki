# Purpose
The NLP system serves as an abstraction layer that provides a unified interface for interacting with multiple large language model (LLM) services. Its primary purpose is to simplify integration, enhance modularity, and allow seamless switching or concurrent use of different LLM backends.

# Organization
Assets/Ride.upm/ride.cognition/Runtime/Nlp
* NlpSystemAnthropic
* NlpSystemAWSLex
* NlpSystemChatGPT
* NlpSystemUnity

# Approach
INlpSystem (Interface): 
* defines the core contract for all NLP system implementations.
* Declares shared methods for sending requests and receiving responses.
* Specifies common data structures used across different LLM providers.
* Ensures consistency across different NLP backends.

NlpSystemUnity (Abstract Base Class):
* Implements the INlpSystem interface.
* Serves as a foundational class for all NLP service integrations.
* Provides shared logic such as:
** Request formatting and dispatch
** Logging and debugging utilities
** Basic response parsing
* Designed to reduce redundancy and promote reuse among derived classes.

Implementations (e.g., NlpSystemOpenAI, NlpSystemAWSLex, NlpSystemAzure):
* Inherit from NlpSystemUnity.
* Implement provider-specific communication with external LLM services.
* Override and extend base methods to handle:
** Authentication and API configuration
** Service-specific request/response formats

# Usage
Characters:
* Individual character configuration (e.g., LLM prompt, voice) are set per character in the VHCharacterProfile script
* Character configurations can be changed through the Debug menu > Main > NLP

Unity: 
* The provided NLP systems are in the 'Nlp' part of the RideSystemsCognition game object / prefab
* System configurations can be changed through the Debug menu > Main > NLP

Code:
Each individual implementation of a specific NLP technology (e.g., ChatGPT) has it's own RIDE system (e.g., NlpSystemChatGPT). RIDE systems need to be initialized and configured, after which the most common actions are to send user input and receive system responses to be processed further. The NLP data structures for these are variations on NlpRequest and NlpResponse.

```
NlpSystemChatGPT m_chatGPTSystem;
m_chatGPTSystem = Systems.Get<NlpSystemChatGPT>();
m_chatGPTSystem.SetSystemPrompt(profile.llmPrompt);
m_chatGPTSystem.Request(new NlpRequest(q), QuestionResponse); // Send user input and process the response in QuestionResponse

```


# Limitations
WebGL requires proxy (e.g., AWS Lambda) to mitigate [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) issues.
