# Text-to-Image Generation Workflow (n8n + Cloudflare Workers AI)

![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=flat&logo=n8n&logoColor=white)
![Cloudflare Workers AI](https://img.shields.io/badge/Cloudflare-Workers%20AI-F38020?style=flat&logo=cloudflare&logoColor=white)
![Model](https://img.shields.io/badge/Model-FLUX.1%20Schnell-blue?style=flat)

An automated **n8n** workflow that turns text prompts into high-quality images using the **FLUX.1 Schnell** model via **Cloudflare Workers AI**. It receives a prompt through the built-in n8n chat, calls the Cloudflare REST API, and converts the returned Base64 string into a downloadable JPEG image.

---

## Workflow Screenshot

![n8n Text-to-Image Workflow](./images/workflow.png)

*(Replace `./images/workflow.png` with the actual filename of your n8n workflow screenshot.)*

---

## Features

- **Chat-Triggered Generation:** Enter any natural language prompt directly in the n8n chat window.
- **Fast AI Image Generation:** Powered by `@cf/black-forest-labs/flux-1-schnell` on Cloudflare Workers AI.
- **Automatic File Conversion:** Converts the raw Base64 API response into a ready-to-view binary JPEG file (`image.jpg`).
- **Lightweight & Serverless:** No local GPU or Python setup required—just 3 simple nodes in n8n.

---

## How the Workflow Works

The workflow is built with **3 connected nodes**:

1. **When chat message received** *(Chat Trigger)*
   - Listens for incoming text prompts from the n8n chat interface (e.g., `"make the cat image"`).
   - Passes the user's message downstream as `chatInput`.

2. **HTTP Request** *(POST)*
   - Sends the prompt to the Cloudflare Workers AI REST API endpoint:
     ```text
     [https://api.cloudflare.com/client/v4/accounts/](https://api.cloudflare.com/client/v4/accounts/)<YOUR_ACCOUNT_ID>/ai/run/@cf/black-forest-labs/flux-1-schnell
     ```
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_API_TOKEN>`
     - `Content-Type`: `application/json`
   - **JSON Body:**
     ```json
     {
       "prompt": "{{ $json.chatInput }}"
     }
     ```
   - Cloudflare responds with a JSON object containing the image as a Base64 string under `result.image` (along with neuron usage metadata).

3. **Convert to File** *(Move Base64 String to File)*
   - Reads the Base64 string from `result.image`.
   - Converts it into a binary file output:
     - **File Name:** `image.jpg`
     - **MIME Type:** `image/jpeg`

---

## Sample Output

**Prompt:** `"make the cat image"`

![Generated Cat Image](./images/sample-output.png)

| Metric | Value (Example Run) |
|---|---|
| **Execution Time** | ~3.16s |
| **Output Format** | JPEG (`image/jpeg`) |
| **File Size** | ~435 kB |
| **Neurons Used** | ~172.8 |

---

## Prerequisites

- An [n8n](https://n8n.io/) account (Cloud or self-hosted)
- A [Cloudflare](https://www.cloudflare.com/) account with **Workers AI** enabled
- Your **Cloudflare Account ID**
- A **Cloudflare API Token** with Workers AI **Read / Run** permissions

---

## Setup Instructions

1. **Clone or download this repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
