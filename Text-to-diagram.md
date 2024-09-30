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
