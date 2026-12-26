#### **`KOTAEMON DEPLOYMENT TUTORIAL WITH OLLAMA AND KUZAI (ALL-IN-ONE)`**

[![GITHUB](https://img.shields.io/badge/GITHUB-555555?style=flat-square&logo=github&logoColor=white)](https://github.com/Kusanagi8200/KuzRAG)&#8202;![RAG](https://img.shields.io/badge/RAG-555555?style=flat-square)&#8202;![OLLAMA](https://img.shields.io/badge/OLLAMA-555555?style=flat-square)&#8202;![KOTAEMON](https://img.shields.io/badge/KOTAEMON-555555?style=flat-square)&#8202;![DOCKER](https://img.shields.io/badge/DOCKER-555555?style=flat-square)

---

#### **`FULL LOCAL STACK`**

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG1.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG1.png">
 <img alt="" src="">
</picture>


---

#### **`1. PROJECT OVERVIEW`**

Kotaemon (github.com/Cinnamon/kotaemon) is a Gradio-based web interface that leverages a local Ollama language model (LLM) 
that you can configure with KuzAI toolkit (github.com/Kusanagi8200/KuzAI).
This setup allows running a powerful, autonomous conversational RAG-AI locally without relying on external cloud APIs.

**Architecture**

- **Ollama** --> Hosts and serves local LLM models via a REST API.
- **KuzAI** --> Toolkit for training and creating Ollama-compatible models.
- **Kotaemon** --> Dockerized frontend interacting with Ollama’s API, providing a UI and file upload management.

---

#### **`TABLE OF CONTENTS`**

Select a section to expand or collapse its contents. All sections are closed by default.

<details>
<summary><strong><code>2. PREREQUISITES</code></strong></summary>

______________________________________________________________________________________________________________________________ 

#### **`2. PREREQUISITES`**

- Linux server with root or sudo access.
- Docker & Docker Compose installed.
- Network access to the Ollama API server (e.g., `10.12.248.187`).
- Clone or download the Kotaemon repository from GitHub.

</details>

<details>
<summary><strong><code>3. INSTALL OLLAMA &amp; PREPARE YOUR MODEL</code></strong></summary>

______________________________________________________________________________________________________________________________ 

#### **`3. INSTALL OLLAMA & PREPARE YOUR MODEL`**


---

#### **`A) INSTALL OLLAMA`**

- Follow official instructions (https://ollama.com/docs).



---

#### **`B) CREATE A CUSTOM OLLAMA MODEL USING KUZAI`**
  
- KuzAI repo --> https://github.com/Kusanagi8200/KuzAI
- Train or build your `kuzrag-full` Ollama model using KuzAI.
  
  

---

#### **`C) RUN OLLAMA AS A LOCAL SERVER`**

```
sudo -u ollama env OLLAMA_HOST="0.0.0.0:11434" OLLAMA_MODELS=/usr/share/ollama/.ollama/models ollama serve &
```
This runs Ollama on all interfaces, port 11434, serving models located in the specified directory.

Runs the Ollama service as the ollama user.

OLLAMA_HOST="0.0.0.0 --> 11434" binds the Ollama API to all network interfaces on port 11434, allowing remote access.

OLLAMA_MODELS=/usr/share/ollama/.ollama/models defines the path where Ollama will look for stored models.

The & at the end runs the process in the background.

```
sudo -u ollama env OLLAMA_HOST=0.0.0.0:11434 OLLAMA_MODELS=/usr/share/ollama/.ollama/models ollama serve
```

Same as above, but runs in the foreground (no &).
Useful for debugging or monitoring logs directly in the terminal.



---

#### **`TEST THE OLLAMA API`**

curl http://10.12.248.187:11434/v1/models

Sends an HTTP GET request to the Ollama API endpoint /v1/models at IP 10.12.248.187.
Retrieves a list of available models currently stored on the Ollama server.
You should receive a JSON list of available models including kuzrag-full. 

</details>

<details>
<summary><strong><code>4. INSTALL DOCKER &amp; SETUP KOTAEMON</code></strong></summary>

______________________________________________________________________________________________________________________________ 

#### **`4. INSTALL DOCKER & SETUP KOTAEMON`**
   

---

#### **`A) INSTALL DOCKER AND DOCKER COMPOSE`**

```
apt update
apt install docker.io docker-compose -y
systemctl enable --now docker
```


---

#### **`B) CREATE PROJECT STRUCTURE`**

```
mkdir -p kotaemon/uploads
```


---

#### **`FINAL PROJECT STRUCTURE`**

kotaemon/ 

├── docker-compose.yml 

├── env.local 

└── uploads/ 


---

#### **`C) CREATE CONFIGURATION FILES`**
env.local
```
MODEL=ollama
MODEL_NAME=kuzrag-full:latest
BASE_URL=http://10.12.248.187:11434
API_KEY=dummy

OPENAI_API_KEY=false
AZURE_OPENAI_API_KEY=false
COHERE_API_KEY=false
GOOGLE_API_KEY=false

GRADIO_SERVER_NAME=0.0.0.0
GRADIO_SERVER_PORT=7860

KH_DEMO_MODE=false
KH_AUTH_TYPE=none
KH_LOG_LEVEL=INFO
KH_LOG_REQUESTS=true

USE_CUSTOMIZED_GRAPHRAG_SETTING=false
```


---

#### **`D) CREATE FILE DOCKER`**
docker-compose.yml

```
version: "3.8"

services:
  kuzrag:
    container_name: kuzrag
    image: ghcr.io/cinnamon/kotaemon:main-ollama
    restart: unless-stopped
    ports:
      - "7860:7860"
    env_file:
      - ./env.local
    volumes:
      - ./uploads:/app/uploads 
``` 


---

#### **`OR YOU CAN RUN A CONTAINER ITSELF`**

```
docker run --rm -it --name kuzrag \
  -e MODEL=ollama \
  -e MODEL_NAME=kuzrag-full:latest \
  -e BASE_URL=http://10.12.248.187:11434 \
  -e API_KEY=dummy \
  -e EMBEDDING_MODEL_NAME=nomic-embed-text \
  -p 7860:7860 \
  ghcr.io/cinnamon/kotaemon:main-ollama
```

**docker run launches a temporary container (removed after exit due to --rm).**

**-it makes the container interactive with a terminal.**

**--name kuzrag assigns the container a name for easier reference.**

**Environment variables (-e) configure the application --> **

**MODEL=ollama → Specifies that Ollama will be used as the LLM backend.**

**MODEL_NAME=kuzrag-full --> latest → Defines the specific Ollama model to load.**

**BASE_URL=http://10.12.248.187:11434 → URL of the Ollama server to connect to.**

**API_KEY=dummy → Placeholder API key (not used in local setups).**

**EMBEDDING_MODEL_NAME=nomic-embed-text → Name of the embedding model for vector search.**

**-p 7860 --> 7860 maps port 7860 from the container to the host, making the web UI accessible at http --> //<host-ip> --> 7860.**

**ghcr.io/cinnamon/kotaemon --> main-ollama is the Docker image for Kotaemon (a web-based RAG interface configured for Ollama).**

</details>

<details>
<summary><strong><code>5. LAUNCH KOTAEMON</code></strong></summary>

______________________________________________________________________________________________________________________________ 

#### **`5. LAUNCH KOTAEMON`**

``
docker compose up -d
`` 

``
docker ps  # Verify container is running
``

</details>

<details>
<summary><strong><code>6. ACCESS AND USE</code></strong></summary>

______________________________________________________________________________________________________________________________ 

#### **`6. ACCESS AND USE`**

    Open your browser at http --> //<server_ip> --> 7860 (e.g., http://10.12.248.187:7860).

    Login with admin/admin.

    Upload files and interact with your local kuzrag-full Ollama model through the web UI. 
    

</details>

<details>
<summary><strong><code>7. YOU HAVE TO CONFIGURE YOUR MODELS IN KOTAEMON FOR DEFAULT USE</code></strong></summary>

______________________________________________________________________________________________________________________________ 

#### **`7. YOU HAVE TO CONFIGURE YOUR MODELS IN KOTAEMON FOR DEFAULT USE`**

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-Add-Model.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-Add-Model.png">
 <img alt="" src="">
</picture>

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-Connect-Model.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-Connect-Model.png">
 <img alt="" src="">
</picture>

</details>

<details>
<summary><strong><code>8.UPLOAD SOME FILE TO PROCESS</code></strong></summary>

______________________________________________________________________________________________________________________________ 

#### **`8.UPLOAD SOME FILE TO PROCESS`**

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-Upload-Files.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-Upload-Files.png">
 <img alt="" src="">
</picture> 

</details>

<details>
<summary><strong><code>9. PROCESS FILES</code></strong></summary>

______________________________________________________________________________________________________________________________ 

#### **`9. PROCESS FILES`**

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-Process-File.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-Process-File.png">
 <img alt="" src="">
</picture> 

</details>

<details>
<summary><strong><code>10. MIND MAPP</code></strong></summary>

______________________________________________________________________________________________________________________________ 

#### **`10. MIND MAPP`**

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-MindMap.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/KuzRAG/blob/main/KuzRAG-MindMap.png">
 <img alt="" src="">
</picture> 

</details>

<details>
<summary><strong><code>11. NOTES</code></strong></summary>

______________________________________________________________________________________________________________________________

#### **`11. NOTES`**

    API_KEY=dummy disables API key enforcement, since Ollama local server doesn't require authentication.

    Uploaded files persist in the local uploads folder, mounted as a Docker volume.

    All external cloud APIs (OpenAI, Azure, Google, Cohere) are disabled for a fully local setup.

______________________________________________________________________________________________________________________________

</details>

---

##### **`THE KUZ NETWORK - KUSANAGI8200 - @2026`**
