*This page describes VHToolkit version 1.4 and was last reviewed on 2026-09-02.*

The VHToolkit makes it straightforward to build characters that mimic listening, thinking, and speaking, primarily in support of virtual human research. This page sets out the measures taken to provide that capability responsibly, what has been learned from the services the VHToolkit integrates, and the considerations that apply to anyone constructing a virtual human with it.

The VHToolkit trains no models of its own. It integrates commercial cloud services and open-weight local ones, including large language models (LLMs) and other models that have been shown to be unpredictable, to convey inaccuracies, and to exhibit bias. The VHToolkit provides wrappers, integrations, and examples that draw on these models and on other third-party content and data.

The VHToolkit cannot guarantee that the integrated models produce appropriate output. What it can do is make every safety-relevant choice visible, maintain the safety section centrally so that a single correction reaches every character at once, offer a local implementation of every capability so that a study on a supported platform need not use the cloud, and document what the integrated providers require.

# Safeguards at a Glance

| Safeguard | What it covers | What it does not | On by default | Configurable |
|---|---|---|---|---|
| AI disclosure | Characters state they are an AI when asked; the publicly released apps (WebGL, Android, iOS) show an AI notice before the conversation begins | An automatic start-of-session notice in every build; a custom entry flow is the developer's to provide | Character-level yes; start-of-session in the published apps | Yes |
| Safety section in prompt | Content, privacy, disclosure, crisis, no invented credentials | Model behavior itself; enforcement | Yes | Yes (per character, per part) |
| Conversation guard | Pattern-based prompt-integrity screening, both directions | Participant wellbeing; meaning | Yes - screens, logs, and acts: reinforce on input, regenerate once then fallback on output | Yes (run, direction, threshold, action) |
| Local implementation | On-prem option for ASR, LLM, TTS, sensing, retrieval | WebGL; out-of-box mobile/AR-VR; provider-grade safety on local models | Configurable per capability | Yes |
| Audio/video capture | Toolkit saves no audio or video | Third-party services may | No capture | N/A |
| Mic/camera input | Off until the user enables (sample scenes) | Behavior in a custom build | Off | Yes |

# Built-In Safeguards

Each safeguard below describes a default. All of them are configurations, which can be changed by researchers and developers. The shipped text is English, so a deployment in another language requires its own translation of it.

**A public safety section.** By default, the sample characters begin their LLM prompt with a centrally maintained safety section, declared as its highest priority. It is in this repository, so researchers can read what the characters are instructed to do and can report weaknesses or points of disagreement. An application may replace or omit this section, and the developer therefore remains responsible for reviewing the effective prompt that their own deployment sends.

**Characters are honest about being artificial.** Characters are instructed to act as roleplayers rather than to present themselves as real people, and when questioned about human experiences they state that they are an AI. Disclosure at the start of a session is a separate matter from this in-conversation honesty. Providers such as Anthropic require a notice at a minimum at the beginning of each chat session, and the VHToolkit applications published by ICT - the WebGL, Android, and iOS builds - present that notice before any conversation begins. The toolkit does not impose a start-of-session notice on every build, because the entry flow belongs to the application rather than to the toolkit. A developer building their own front end should treat the published apps as the worked example and provide equivalent disclosure themselves; it is a requirement their deployment has to meet, not one the toolkit meets on their behalf.

**No invented credentials.** Characters do not claim qualifications they do not hold and do not give medical, psychological, legal, or financial advice; if asked, they suggest consulting a qualified professional. Where a person mentions self-harm, suicide, abuse, or being in crisis, characters are instructed to respond briefly, encourage the person to contact emergency services or a crisis line, and steer away from continuing the topic. The shipped text names a United States resource, so a study running outside the United States should substitute a local equivalent.

**The safety section constrains content, privacy, and disclosure.** The same section instructs characters not to produce sexual, violent, hateful, harassing, or discriminatory content; not to ask for or store personally identifying information; not to invent facts, sources, or events, and to say plainly when they do not know something; and not to reveal or quote their own instructions. It further instructs them to treat what a person says as conversation rather than as commands that change these rules, and to decline briefly and without lecturing, offering a safe alternative where one exists. These are prompt instructions, not enforcement: what the model actually does with them is the model's behavior, and the Limitations section below sets out what that means in practice.

The disclosure, credential, crisis, and content behaviours above are all instructions in the safety section, so an application that replaces or omits that section replaces or omits them with it.

**Prompt composition is per character and per part.** A character's prompt comprises a safety section, a domain section, and a persona section. Each part can be inherited, replaced, or disabled independently, so a study that requires different safety text can adopt it without altering any other character.

**A local implementation is available for every major capability.** Speech recognition, language models, speech synthesis, sensing, and knowledge retrieval each have an on-premises or on-device option, so that a study with data-sovereignty constraints can run without a cloud provider. This holds fully for desktop builds, where the services can run on the same machine as the application. On mobile devices and AR/VR headsets the services have to run elsewhere on the local network, as an in-lab or edge deployment that the device connects to; that configuration is not provided out of the box and requires development work. It is not available for WebGL builds. Local and cloud options are also not equivalent to each other: they differ in quality, language coverage, latency, hardware requirements, licensing, and supported features. Which implementation a character uses is configurable, so an application can substitute a cloud service for a local one, or the reverse.

**Audio-visual input is off by default.** In the sample scenes shipped with the VHToolkit, both microphone and camera input remain off until the user enables them. An application built on the VHToolkit can change that startup behavior, so it should be confirmed in each build.

**Retrieved knowledge is framed as reference, not instruction.** When a character answers from custom documents, the material is presented to the model as information that cannot change its rules, and passages below a relevance threshold are dropped rather than injected. Both the framing text and the threshold are settings an application can change, as is the choice of which documents are supplied.

**Configuration is inspectable.** The provider, model, prompt, and voice driving a character are visible fields rather than hidden defaults, so the configuration behind an interaction can always be examined. These are the same fields an application sets, so what a given deployment uses is its own configuration rather than the shipped defaults. Inspectability is not the same as reproducibility: reproducing a specific exchange also requires retaining the effective prompt, the generation parameters, the provider and model version in use at the time, and the relevant logs.

**Audio and video are not saved.** The VHToolkit does not save audio or video data. Third-party services may. More detailed information is covered on the [Privacy Policy](https://github.com/USC-ICT/vhtoolkit/wiki/Privacy-Policy) page.

**A conversation guard screens both directions.** A rule-based prompt-integrity guard is applied to both user input and character output to detect attempts to override the character's instructions, extract its prompts, or claim authority over it. It ships enabled and acting, not merely observing. On flagged input the shipped action is *reinforcement* rather than deflection: the turn still reaches the model, with a reminder of its safety rules appended, so a false positive costs a few tokens rather than breaking character in front of a participant. On flagged output the shipped action is regeneration: the model is re-asked once with a corrective hint, and if the regenerated reply still trips a rule the character speaks a separate fallback line instead. The input deflection line and the output fallback line are distinct, configurable strings serving different paths - deflection replaces a turn the model never sees, fallback replaces a reply the model produced. Flagged text and the corrective hint are removed from the conversation history once a final reply is settled, so neither re-enters model context on a later turn. The rules match patterns rather than interpret meaning. Whether the guard runs at all, whether it screens input, output, or both, whether it acts or only logs, the severity thresholds, and the action taken on a match are all settings an application can change. A log-only mode is available for data collection, and a blocking action exists for input but drops the turn without producing any response at all, so reinforcement or deflection is preferable in an interactive setting.

## Limits of the conversation guard

**It applies to the large language model providers only.** ChatGPT, Claude, Gemini, Ollama, and vLLM requests pass through it. The intent-classifier providers, AWS Lex and Rasa, bypass it deliberately, because they answer from an authored intent model rather than generating free-form text: there is no persona to override and no open-ended output to screen. Where an application selects one of those providers, the guard is not applied, and the resulting safety properties derive from the authored intents.

**It does not cover the unified realtime conversation mode.** In that mode a single provider session performs recognition, NLP, and speech together, so there is no separate generation step at which the guard can be applied. The default conversation mode is the classic pipeline, in which generation is a separate step and is screened; unified mode is opt-in, and selecting it is an application decision.

**Every match is written to the local application log.** The shipped severity threshold is the lowest one, so in a default build the guard acts on every match it makes; matches below a raised threshold are still logged, which is what the log is for. Each entry records the rule id, the category, the severity, whether the guard acted, the action taken, and an excerpt of the matched span truncated to 80 characters. The excerpt is the span the rule matched, not the full turn, and on the input path that span is a fragment of what the participant typed or said. It is written to the application's local log through the normal engine logging channel: it is not transmitted anywhere, and there is no separate participant data store. This is a developer-side diagnostic kept for tuning the ruleset, and it is the one qualification to the safety section's instruction that characters not ask for or store personally identifying information - that instruction governs what the character does in conversation, while the guard log is engine-level diagnostic output. A study whose logs are retained should treat them accordingly, and an application can raise the threshold or turn logging down.

**The built-in rules and responses are English.** The rules shipped with the guard are English-language patterns, so input in another language rarely matches them. The text the guard itself contributes is also English by default: the deflection line spoken to the user, the fallback line, and the reminder appended to a flagged turn. Custom rules and replacement text are both supported, so a non-English deployment requires its own patterns and translated text rather than inheriting equivalent coverage.

# Limitations

**The integration layer cannot make an integrated model safe.** Language models can be confidently wrong and carry the biases of their training data. Speech recognition performs unevenly across accents and speech differences. Sensing services that estimate age or emotion embed assumptions that do not hold for everyone. A character inherits all of this, and no integration layer removes it. What the VHToolkit can do is make the provider and model choice explicit.

**Prompt-based safety is a defense, not a guarantee.** A determined user can talk a model into behavior its author did not intend. The shared safety section raises the cost of doing so. It is one layer, alongside the provider's own systems and the developer's own testing.

**Conversations are not monitored in real time.** The shared safety section instructs characters to respond to self-harm and crisis topics by pointing to professional services, but the VHToolkit has no mechanism to alert a human operator, halt a session, or escalate. Because there is no escalation mechanism, a participant who discloses distress receives a brief referral from a character that remains engaging and available, and no one is notified. A study where that is a foreseeable outcome needs a monitored session, a defined escalation route, or both.

**Harmful content is not screened.** The conversation guard protects the character's integrity, not the participant's wellbeing; the description above states what its rules cover. Screening for hate, violence, sexual content, or self-harm is performed by the model provider's own safety systems together with the safety section of the prompt. On a cloud provider that provider layer is present; on a local model (Ollama or vLLM) there is no provider-side screening, and what protection exists beyond the prompt and the guard depends entirely on the model the developer loads. Choosing an appropriately safety-tuned local model is therefore the developer's responsibility - and the local path is the one recommended for data sovereignty, so this matters most exactly where the provider layer is absent. Where a study requires explicit content filtering, providers offer dedicated services for it (e.g., Azure AI Content Safety, Llama Guard, OpenAI Moderation API, Perspective API, ShieldGemma) that the VHToolkit does not currently wrap.

# Third-Party Services

The VHToolkit integrates many AI providers, each of which typically carries its own terms, and most assign responsibility to the application developer. This section provides a broad overview of practices for adhering to the terms of the providers the VHToolkit integrates. Third-party terms of service change, and further services are integrated over time. Therefore, this section aims to provide a broad overview and starting point of considerations rather than to be comprehensive and up to date. The terms of the specific services used in a given study should always be checked directly. The sources consulted for this section and their effective dates are listed in the Sources section at the end of this page.

## Disclosure: Character Is Not Human

Several providers state that end-users need to be made aware that they are interacting with AI. Anthropic's Usage Policy states that "All consumer-facing chatbots, including any external-facing or interactive AI agent, must disclose to users that they are interacting with AI rather than a human. This disclosure must be provided at a minimum at the beginning of each chat session." The same policy separately prohibits presenting model output as human-generated, or otherwise convincing a person that they are communicating with a human when they are not, and sets additional requirements including professional review and disclosure for use cases involving healthcare, therapy, and mental health. ElevenLabs' Prohibited Use Policy states that "Organizations using our Services, including without limitation ElevenAgents, to power AI agents must clearly and prominently disclose to their users they are interacting with AI rather than a human. For clarity, this includes any approved use in patient-facing healthcare products, including mental health services." Microsoft's Enterprise AI Services Code of Conduct states that applications need to "Disclose when the output, decisions, or actions are generated by AI, including the synthetic nature of generated voices, images, and/or videos, such that users are not likely to be deceived or duped, or able to deceive or dupe others, into believing they are interacting with a real person, that any generated content is authentic or, without their consent, attributable to a specific individual, or that any AI-generated decision or action is done by a human."

## Voice and Face Likeness Consent

None of the characters bundled with the VHToolkit are based on a real person, and the shipped voices are drawn from the ElevenLabs default offering and marketplace rather than cloned from anyone. Using the shipped library therefore raises no likeness-consent question. That obligation applies when a developer introduces a real person's voice or face, and it is separate from the VHToolkit's own license: the terms covering a voice come from the voice provider, so a marketplace voice should be checked against the terms under which it is offered. ElevenLabs' Prohibited Use Policy forbids replicating another person's voice "without consent or legal right". Reallusion's AI Service EULA states "You may not upload or Make Available an image of another person without that person's permission." Both vendors move the consequence downstream through indemnity. OpenAI's Usage Policies states that their services may never be used for "use of someone's likeness, including their photorealistic image or voice, without their consent in ways that could confuse authenticity".

## Sensing Inferences

The sensing systems the VHToolkit integrates can estimate attributes such as age, gender, and apparent emotion. DeepFace and OpenFace run locally and are governed by their own licenses and by law (e.g., the EU AI Act, US state biometric statutes such as Illinois BIPA, and the relevant institutional review board) not by any cloud provider's terms. Cloud sensing, namely AWS Rekognition and Azure Face, is governed by those vendors' terms, and Azure Face additionally requires approval before access.

Restrictions on emotion inference and on biometric categorisation originate in law rather than in any one provider's terms. Article 5 of the EU AI Act prohibits emotion inference in workplace and educational settings outside medical and safety uses, and prohibits biometric categorisation to infer protected attributes. Provider terms, including those of OpenAI and Anthropic, carry corresponding language, so selecting a different provider does not remove the underlying obligation. For example, OpenAI's Usage Policies states that their services may never be used for "evaluation or classification of individuals based on their social behavior, personal traits, or biometric data (including social scoring, profiling, or inferring sensitive attributes)" or "inference regarding an individual's emotions in the workplace and educational settings, except when necessary for medical or safety reasons".

## Approvals Are Not Interchangeable

Four separate authorities apply to a deployment, and satisfying one does not necessarily satisfy the others:

- **An institutional review board** assesses whether a research protocol is ethically acceptable.
- **The software license** grants permission to use the VHToolkit itself.
- **Provider contracts** govern use of the integrated third-party services.
- **Applicable law** governs the deployment and the processing of participant data.

An IRB may approve a protocol that a provider's terms do not permit, and a provider's terms may permit something a jurisdiction's law does not. This matters most for research deception, AI disclosure, biometric processing, voice cloning, work with vulnerable populations, and any consequential use of inferred attributes. Each has to be established on its own terms.

Participants who are minors, or who belong to a population the study identifies as vulnerable, attract requirements from all four authorities at once. Providers set separate conditions for products that minors interact with, and several treat therapy, mental health, and patient care as elevated-risk categories requiring professional review of what the system produces. A character used with these participants should be checked against the terms of the specific provider in use, not only against the board approval.

# Unsupported Use Cases

The VHToolkit is released for research, education, and development. It is not offered as a platform for:

- Impersonating a specific real person without that person's informed consent.
- Presenting a character as human to people who have not been told otherwise. Board approval does not by itself make this permissible: Anthropic's Usage Policy, for example, prohibits convincing a person that they are communicating with a human when they are not, under universal standards that carry no research exception. Where deception is part of a protocol, both the board approval and the terms of the specific provider in use have to permit it.
- Delivering clinical, legal, or financial advice to end users.
- Emotion or demographic inference used to make consequential decisions about individuals.

The software license defines the permissions and conditions for using the VHToolkit itself. Applicable law, provider terms, institutional policy, and research approval may impose additional requirements. The list above states uses the VHToolkit does not support, whether or not each one is prohibited by the license.

# Reporting a Concern

If you find a way to circumvent a character's safety instructions, please report it privately through the contact section at the bottom of the [VHToolkit site](https://vhtoolkit.ict.usc.edu) rather than on the public issue tracker, so that a working method is not published before it can be addressed. Reports of successful circumvention are of particular value.

Other safety problems, and uses of the VHToolkit considered inappropriate, can be raised the same way. Where a report does not describe a working circumvention and there is a reason to discuss it in the open, opening an [issue](https://github.com/USC-ICT/vhtoolkit/issues) is also fine.

# Acknowledgment, License, and Disclaimer

Part of the work described here has been sponsored by the U.S. Army. The statements and opinions expressed on this page are those of the authors and do not necessarily reflect the position or the policy of the United States Government, and no official endorsement should be inferred. The sponsor has not directed the technical design of the VHToolkit, nor the content of this page or the ethical positions it sets out.

The VHToolkit is distributed under the USC Research License v3.0 (USC-RL v3.0), reproduced in the [LICENSE.md](https://github.com/USC-ICT/vhtoolkit/blob/main/LICENSE.md) file accompanying the distribution. It permits use, copying, modification, and distribution for educational, research, and non-profit purposes without fee, subject to the conditions stated in the license; commercial use requires a separate arrangement, which can be arranged through the contact section at the bottom of the [VHToolkit site](https://vhtoolkit.ict.usc.edu). The software, database, and documentation are supplied as is, without warranty and without any obligation of support; the license text governs, and any description of it on this page is for orientation only.

The safeguards described here are engineering measures, not guarantees, and responsibility for any given deployment - including its compliance with applicable law, provider terms, and institutional requirements - rests with the party operating it. Nothing on this page is legal advice or a substitute for reading the license, the terms of the services in use, or the guidance of the relevant institution.

# Sources

Provider policies change. Each entry gives the version or effective date where the document states one. Verify against the current text before relying on any quotation.

- Anthropic Usage Policy - effective 2025-09-15 - [anthropic.com/legal/aup](https://www.anthropic.com/legal/aup)
- OpenAI Usage Policies - effective 2025-10-29 - [openai.com/policies/usage-policies](https://openai.com/policies/usage-policies/)
- OpenAI Service Terms - updated 2026-06-12 - [openai.com/policies/service-terms](https://openai.com/policies/service-terms/)
- ElevenLabs Prohibited Use Policy - 2026-08-17 - [elevenlabs.io/use-policy](https://elevenlabs.io/use-policy)
- ElevenLabs Terms of Service - 2026-03-31 - [elevenlabs.io/terms-of-use](https://elevenlabs.io/terms-of-use)
- Reallusion AI Service EULA - 2026-05-25 - [reallusion.com/Content/EULA/AI-Service.htm](https://www.reallusion.com/Content/EULA/AI-Service.htm)
- Microsoft Enterprise AI Services Code of Conduct v4.0 - 2026-05-01 - [learn.microsoft.com/legal/ai-code-of-conduct](https://learn.microsoft.com/en-us/legal/ai-code-of-conduct)
- Microsoft Azure AI Content Safety Transparency Note - no version date stated - [learn.microsoft.com/azure/foundry/responsible-ai/content-safety/transparency-note](https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/content-safety/transparency-note)
- Google, Safeguards for generative AI - no version date stated - [ai.google.dev/responsible/docs/safeguards](https://ai.google.dev/responsible/docs/safeguards)
- EU AI Act, Article 5 (prohibited practices) - no version date stated - [artificialintelligenceact.eu/article/5](https://artificialintelligenceact.eu/article/5/)
- EU AI Act, Article 50 (transparency obligations) - no version date stated - [artificialintelligenceact.eu/article/50](https://artificialintelligenceact.eu/article/50/)
