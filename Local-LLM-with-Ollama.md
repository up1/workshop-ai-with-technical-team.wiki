# Local LLM with Ollama
* [Ollama 3](https://ollama.com/)
* [LiteLLM](https://www.litellm.ai/)
* [Open Web UI](https://openwebui.com/)

## Install Ollama
* Download from https://ollama.com/

List of models
```
$ollama list
NAME           	ID          	SIZE  	MODIFIED    
llama3.1:latest	91ab477bec9d	4.7 GB	10 days ago
```

Start server
```
$ollama serve

$ollama ps
NAME           	ID          	SIZE  	PROCESSOR	UNTIL              
llama3.1:latest	91ab477bec9d	6.7 GB	100% GPU 	4 minutes from now
```
