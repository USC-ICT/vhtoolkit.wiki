# Overview
For local services on desktops and laptops, the VHToolkit uses a local endpoint wrapped around an AI model, which are often developed on Linux with Python. These can run on Windows with the Windows Subsystem for Linux (WSL). 

This tutorial shows how to set up a local NLP solution that uses [Rasa](https://rasa.com/). We run Rasa as a local endpoint Python server that the VHToolkit connects to. Note that this setup currently uses OpenAI ChatGPT as a cloud service fallback LLM. 

# Requirements
* [GitHub account](https://github.com/signup)
* Rasa Pro license key, to request from https://rasa.com/rasa-pro-developer-edition-license-key-request/
* OpenAI license key, currently required as a fall back; see [Getting Started](https://github.com/USC-ICT/vhtoolkit/wiki/Getting-Started)
* On Windows: Windows Subsystem for Linux ([WSL](https://github.com/USC-ICT/vhtoolkit/wiki/Install-Windows-Subsystem-for-Linux-(WSL)-to-use-Local-AI-Models))

# Installation and Setup

## Install WSL

See [here](https://github.com/USC-ICT/vhtoolkit/wiki/Install-Windows-Subsystem-for-Linux-(WSL)-to-use-Local-AI-Models) how to set up WSL.

## Create a Conda environment
Open a command line (Windows key + R > type ‘cmd’) and type:
```
wsl ~
conda create -n nlp_rasa_env python=3.9
conda init  
conda activate nlp_rasa_env
```

## Clone the Rasa VH configuration code
In the correct Conda environment ('conda activate nlp_rasa_env'), type:

```
git clone https://github.com/USC-ICT/rasa_vh_assistant
```

## Set Up License Key Environment Variables
For a one time testing of using keys, and in the correct Conda environment ('conda activate nlp_rasa_env'), type:
```
export RASA_LICENSE=<your-rasa-key>
export OPENAI_API_KEY=<your-openai-key
```

To set these up as environment variables, open a separate Windows PowerShell, and type:
```
[System.Environment]::SetEnvironmentVariable('RASA_LICENSE', '<your-rasa-key>' ,'USER')
[System.Environment]::SetEnvironmentVariable('OPENAI_API_KEY', '<your-openai-key' ,'USER')
```


## Install Rasa
In the correct Conda environment ('conda activate nlp_rasa_env'), type:

```
cd rasa_vh_assistant
pip install uv
uv pip install rasa-pro --extra-index-url=https://europe-west3-python.pkg.dev/rasa-releases/rasa-pro-python/simple/
rasa train
```

## Run Rasa
In the correct Conda environment ('conda activate nlp_rasa_env'), type:
```
rasa run --enable-api --cors "*" --port 8080
```

# Test Rasa in VHToolkit Unity sample project

* Make sure the local Rasa endpoint server is running following the instructions above  
* In Unity, go to the Main debug menu  
* Click Rasa to select the proper NLP system  
* Talk to the character 