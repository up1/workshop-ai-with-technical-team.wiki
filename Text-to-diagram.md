# Text to diagram
* Python
* OpenAI API
* [Mermaid diagram](https://mermaid.js.org/)
* [Streamlit](https://streamlit.io/)

## 0. Setup environment
```
$python -m venv ./demo/venv
$source ./demo/venv/bin/activate
```

## 1. Install dependencies
* File `requirements.txt`

```
streamlit
Pillow
```

Run
```
$pip install -r requirements.txt
```

## 2. Create file `mermaid.py`
* To generate diagram from [Mermaid Ink](https://mermaid.ink/)

```
import base64
from PIL import Image
import requests
import io

def generate_diagram(graph):
    graphbytes = graph.encode("ascii")
    base64_bytes = base64.b64encode(graphbytes)
    base64_string = base64_bytes.decode("ascii")
    img = Image.open(io.BytesIO(requests.get(
        'https://mermaid.ink/img/' + base64_string).content))
    return img
```

## 3. Create file `prompt.py`
* Create prompt template
* Send question to OpenAI

```
from openai import OpenAI
import streamlit as st

def generate_prompt(prompt, chart_type, direction):
    # Preset instruction messages for the model
    messages = [
        {
            "role": "user",
            "content": "You are a bot that only communicates in Mermaid.js formatted markdown.",
        },
        {
            "role": "user",
            "content": "Do not provide any additional information or notes, ONLY markdown.",
        },
    ]

    # Generate prompt using OpenAI model
    prompt_formatted = f"""
    Generate markdown for mermaid.js for a chart of type {chart_type}
    with the following details and only return the markdown that can be pasted into a mermaid.js viewer:
    {prompt}
    """

    # Add prompt to messages
    messages.append({"role": "user", "content": prompt_formatted})

    return messages


# Generate response using OpenAI model
def SendChatRequest(prompt, chart_type, direction):

    # Assemble the prompt
    full_prompt = generate_prompt(prompt, chart_type, direction)

    # Send prompt to OpenAI
    openai_api_key = st.session_state.get("OPENAI_API_KEY")
    client = OpenAI(api_key=openai_api_key)
    response = client.chat.completions.create(
        model="gpt-4o", messages=full_prompt, max_tokens=1000
    )
    graph = response.choices[0].message.content
    print(graph)

    # Remove ```mermaid and ``` from the response
    graph = graph.replace("```mermaid", "")
    graph = graph.replace("```", "")

    print(graph)
    return graph
```
