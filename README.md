# Local Screen Assistant

A free, independent screen-control prototype inspired by voice-driven computer assistants. It uses a local Ollama vision model to propose one action at a time. Every click, typing and scroll requires approval.

## Windows setup

1. Install Python 3.11 and Ollama.
2. Run `ollama pull qwen2.5vl:3b`.
3. In this folder run `python -m pip install -r requirements.txt`.
4. Start Ollama if needed with `ollama serve`.
5. Run `python app.py`.

Type a task and select Run. Voice input records five seconds and transcribes locally using faster-whisper. The first voice run downloads the tiny model. Review the transcript before running.

Stop requests cancellation. Escape in the app also stops. PyAutoGUI’s upper-left corner fail-safe provides an additional emergency stop. An in-flight model request may take time to finish.

## Limitations

This prototype takes screenshots between actions. It does not provide continuous video, streaming speech, screen annotations or reliable autonomous execution. Screenshots are sent to the local Ollama service. Keep it bound to localhost. Use a single primary monitor at normal scaling for best coordinate accuracy. Avoid sensitive screens. Python typing may not support all Unicode characters. Model weights have their own licenses.

## Files

- app.py — desktop interface and action loop
- requirements.txt — Python dependencies
