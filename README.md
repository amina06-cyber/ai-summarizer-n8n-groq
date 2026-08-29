# AI-Powered Summarizer

An AI summarizer I built using **n8n** to make dealing with long content a little less painful.
You can give it **text, an article URL, a PDF, or a YouTube URL**, and it processes the content and turns it into a concise summary.
I originally started with just text, but then I kept thinking, *“okay, but what about articles?”* Then PDFs. Then YouTube. At some point I had basically decided that I didn't want to read anything myself.

## Demo
https://github.com/user-attachments/assets/f49b20da-05db-4a18-a95d-f75c9a03c561

## What it can do

* Summarize **text**
* Summarize **articles from URLs**
* Summarize **PDFs**
* Summarize **YouTube videos**
* Choose between **Quick, Standard, and Detailed** summaries
* Choose how the content is explained: **ELI5, Beginner, Standard, or Academic**

## How it works
The workflow first figures out what type of content was provided and sends it through the appropriate processing steps.

```text
Input
  ↓
Identify content type
  ↓
Extract/process content
  ↓
LLM
  ↓
Summary
```
For YouTube videos, I used **Supadata** to handle transcript extraction.

## Why I built it
This was my first proper project with **n8n**, so I mainly wanted to understand how AI automation actually works beyond just sending a prompt to an LLM.
I ended up working with conditional logic, expressions, APIs, content extraction, and LLM integration. And, naturally, quite a bit of debugging when one input worked perfectly and another suddenly decided it didn't.
The biggest takeaway was that building an AI workflow is less about the LLM itself and more about everything that happens **before and after** it.

## Tech Stack

* **n8n**
* **LLMs**
* **Supadata**
* **APIs**
* **Content extraction**
* **JavaScript expressions**

## Workflow
The complete n8n workflow is included in this repository as a JSON file.
**Note:** API keys and credentials are not included. You'll need to add your own credentials when importing the workflow.

**Built with n8n + LLMs + automation**



