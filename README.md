# LLuminus UI

A local HTML chat UI for [llama.cpp](https://github.com/ggerganov/llama.cpp) `llama-server`.  
Talk to GGUF models running on your machine, with characters, multi-chat history, file attachments, and optional vision (images).

Open the `.html` file in any modern browser. No install, no backend — it talks directly to your local server.

---

## 1. Start llama-server

### Text-only model

```bash
llama-server -m /path/to/model.gguf -c 8192 --port 8080
```

### Vision model (images)

You need **both** the language GGUF and a matching **mmproj** file:

```bash
llama-server \
  -m /path/to/model.gguf \
  --mmproj /path/to/mmproj-model-f16.gguf \
  -c 8192 \
  --port 8080
```

Or let llama.cpp fetch a known pair:

```bash
llama-server -hf openbmb/MiniCPM-V-4.7-1B-gguf
# or
llama-server -hf ggml-org/moondream2-20250414-GGUF
```

Without `--mmproj`, image uploads will return an error like  
`image input is not supported - hint: if this is unexpected, you may need to provide the mmproj`.

---

## 2. Open the interface

1. Double-click the HTML file, or drag it into Chrome / Firefox / Edge / Vivaldi.
2. Default server URL is `http://127.0.0.1:8080`.
3. Click the **i** button in the header to change the URL or pick a model from `/v1/models`.
4. Status shows **online** when the server is reachable.

---

## 3. Basic chat

- Type in the box at the bottom.
- **Enter** sends, **Shift+Enter** makes a new line.
- Streaming is on by default (toggle in Settings).
- Hover a message for **Copy** / **Regenerate** (assistant turns).
- Long replies can be collapsed; use **Show more**.

Markdown is rendered when “Text formatting” is enabled (Settings).

---

## 4. Characters & chats

The left **rail** holds characters. The side **panel** shows the active one.

| Action | How |
|--------|-----|
| Switch character | Click its avatar in the rail |
| Add character | **+** under the character list |
| Edit name / system prompt / generation | Gear icon in the panel (switches to config view) |
| Description | Default panel view (not sent to the model) |
| New chat | **+ New** under Chats |
| Switch chat | Click a chat row |
| Delete chat | Hover a chat → trash icon |
| Collapse panel | Double-chevron in the panel header, or the rail panel button |

Each character has its own:

- System prompt  
- Temperature / Top P / Max tokens  
- List of chats  

Chats are listed by date; the current one is highlighted.

---

## 5. User profile

Click the bottom avatar in the rail.

- Multiple profiles supported  
- **About you** is appended to the system prompt so the model knows who it’s talking to  
- Optional avatar  

---

## 6. Attachments

- Click the **+** (attach) button next to the input, or drag files onto the composer.
- **Images** → sent as vision input (needs mmproj). Preview chips appear above the input.
- **Text-like files** (`.txt`, `.md`, `.py`, `.json`, code, etc.) → content is inserted into the message.
- Other binaries → filename only is noted; content is not sent.

Limits (soft): ~8 MB per image, ~2 MB per text file.

Remove a pending attachment with **×** on its chip.

---

## 7. Settings (gear in the rail)

- Stream responses  
- Markdown formatting  
- Text size  
- Accent / bubble / background colors  
- Background picture for the chat area  
- Export all chats / Import / Delete all chats  
- Reset appearance  

---

## 8. Save / export / import

| What | Where |
|------|--------|
| Auto-save | Browser `localStorage` (key `llama-chat-v2`). Survives reload. Large image base64 is stripped on save to avoid quota issues. |
| Export one chat | Right-click a chat in the panel → Export chat (JSON) |
| Export everything | Settings → Export all |
| Import into a chat | Right-click a chat → Import |
| Import characters/chats | Settings → Import |

Exported JSON can be shared or backed up. Import expects a messages array or a full export structure.

---

## 9. Vision notes

- mmproj must match the model family (same repo / release).
- For MiniCPM-V style models:
  - `mmproj-model-f16.gguf` → **16×** compression (fewer vision tokens, faster, default)
  - `mmproj-model-f16-4x.gguf` → **4×** compression (more tokens, more detail, slower)
- Less compression ≠ faster. More visual tokens = more work for the model.

---

## 10. Keyboard shortcuts (input focused)

| Shortcut | Action |
|----------|--------|
| Enter | Send |
| Shift+Enter | Newline |
| Ctrl/Cmd+B | Bold `** **` |
| Ctrl/Cmd+I | Italic `* *` |
| Ctrl/Cmd+E | Inline code `` ` ` `` |
| Ctrl/Cmd+K | Code block |

---

## 11. Troubleshooting

| Symptom | Likely cause |
|---------|----------------|
| Status offline | Server not running, wrong URL/port, or CORS (usually fine on localhost) |
| 500 + “mmproj” | Vision request without `--mmproj`, or wrong mmproj for the model |
| Empty / weird replies | Context too small (`-c`), or model needs a different chat template |
| Save failed | `localStorage` full — export, then clear old chats or images |
| Images not in auto-save | By design; re-attach if you need them after a reload. Use Export for full backup. |

---

## Requirements

- Modern browser (Chromium or Firefox recommended)
- `llama-server` from a recent llama.cpp build
- For images: a multimodal GGUF + matching mmproj

That’s it. Start the server, open the HTML, pick a character, and chat.
