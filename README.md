![Screen Assistant Plus banner](banner.svg)

# Local Screen Assistant

A local desktop assistant prototype powered by Python and Ollama. The assistant proposes screen actions for your approval.

## Features

- **Assistant Plus** — optional screen preview, task log and Stop button.
- **Voice input** — the original app records a short clip and transcribes it locally with Whisper.
- **Action approval** — review proposed clicks, typing and scrolling before execution.

## Windows setup

Install Python 3.11 and Ollama, then run these commands in the project folder.

~~~powershell
ollama pull qwen2.5vl:3b
python -m pip install -r requirements.txt
python assistant_plus.py
~~~

Start Ollama with `ollama serve` if it is not already running. For the original voice interface, run `python app.py`. The first voice run downloads the Whisper model.

## Using the assistant

Enter a task, select **Run task**, and review each proposed action. Use **Stop** or Escape in the app to request cancellation. PyAutoGUI also provides an upper-left corner fail-safe.

## Limitations

This is an experimental prototype. Preview uses periodic screenshots while idle. Voice input is available in the original app. Model requests may take time, and cancellation may wait for an in-flight request. Avoid sensitive screens and review each action. Model weights have separate licenses.

## Files

| File | Purpose |
| --- | --- |
| `assistant_plus.py` | Preview and task log interface |
| `app.py` | Original interface with voice input |
| `requirements.txt` | Python dependencies |
| `banner.svg` | Project artwork |
