# local-llm-chat

One HTML file that lets you chat with a local LLM running through Ollama. No install, nothing to build, no server to run. You open it in a browser and talk to the model.

I wrote this because I wanted to chat with the LLM running on my laptop from my phone while sitting on the sofa, and the existing options were all either install-heavy desktop apps or Docker setups that were overkill for what I needed.

## What it does

The dropdown at the top reads whatever models you have installed in Ollama. Pick one, type a message, hit send. Responses stream in word by word instead of dumping all at once. Conversation history is kept in the page so follow-up questions actually work. Theme is dark. It looks fine on a phone.

There's a small dot next to the title that tells you whether it can talk to Ollama or not. Green = working, red = no.

## Setup

You need Ollama installed and at least one model pulled. If you don't have a model yet:

```
ollama pull qwen2.5:3b
```

Out of the box Ollama only accepts requests from localhost, so if you want to use this from another device on your network (the whole point, in my case), you have to tell it otherwise. Two environment variables:

- `OLLAMA_HOST` = `0.0.0.0:11434`
- `OLLAMA_ORIGINS` = `*`

On Windows, set those as user environment variables and restart the Ollama tray app. The CORS one (`OLLAMA_ORIGINS`) is the part most people miss and then can't figure out why the browser is silently failing.

Also open port 11434 in the firewall if you're on Windows:

```
netsh advfirewall firewall add rule name="Ollama" dir=in action=allow protocol=TCP localport=11434
```

Find your laptop's IP with `ipconfig` (look for IPv4 under your Wi-Fi adapter), then edit the `HOST` constant near the top of the script in `chat.html`:

```js
const HOST = "http://192.168.1.4:11434";
```

Save and open it in a browser. If you're using it from your phone, just email the file to yourself, or put it on Google Drive, or serve it with `python -m http.server` and hit the IP.

## How it talks to Ollama

`GET /api/tags` for the list of installed models. `POST /api/chat` with `stream: true` for chatting. The response body is read as a stream, each chunk is a JSON object with a partial token, the script appends them to the DOM as they arrive. That's the whole thing.

## What it isn't

No auth, no saved chat history between page reloads, no document upload, no plugins. If you want any of that, use Open WebUI. This is for when you don't want to install Open WebUI.
