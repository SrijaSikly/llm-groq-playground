# LLM Playground (Groq)

A single-page web app for trying out large language models through the Groq API.

**Live:** https://srijasikly.github.io/llm-groq-playground/

## What it does
- Chat with a model and see the replies in the page.
- Choose the model from a dropdown (there is a fallback list of 6 models).
- Change temperature, max output tokens and stop sequences.
- Turn web search and reasoning on or off.
- A "Prompt analysis" panel spots prompting techniques in what you write, such as few-shot examples, chain-of-thought, role prompting, negative constraints and format constraints.
- Shows speed (time to first token, total time, tokens per second) and token usage.

## What you need
- A Groq API key (create one in the Groq console). It starts with `gsk_`.
- A modern web browser. Nothing to install.

## How to use it
1. Open the live link.
2. Paste your own Groq key into the key box.
3. Pick a model, type a prompt and send it.

## About the API key
The key is typed into the page by whoever uses it. It is never written into the code or the repository. Leave "Remember key in this tab" unticked on a shared computer.

## What it can't do yet
- Everyone needs their own Groq key.
- It runs entirely in the browser, so the key is sent from the user's own browser to Groq.
- It is one HTML file with no server, so there are no saved accounts or saved chats.
