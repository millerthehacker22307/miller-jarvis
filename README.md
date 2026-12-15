# Miller's Jarvis

A local personal assistant that runs entirely on your own laptop — Ollama, persistent memory, a task scheduler and tools. No cloud, no tokens, nothing leaves the machine.

## The Problem

Cloud assistants are convenient, but they send every question, note and reminder to someone else's server, and they charge for it. They also forget: close the tab and the assistant no longer knows your exam dates, your plans or what you asked it to remember. A student on an 8 GB RAM laptop with no GPU needs an assistant that is private, free and genuinely remembers.

## Why I Built It

I built Miller's Jarvis to work the way a big assistant does, in miniature — a brain, a memory, a scheduler and tools — while running entirely on my own laptop, so my conversations and notes stay mine and the assistant still knows me tomorrow.

## How It Works

Jarvis has four parts. The **Brain** is a local open model served by Ollama (default `qwen3.5:4b`, chosen to fit 8 GB RAM on CPU), prompted to reason step by step before answering. The **Memory** saves facts, tasks and history in `data/memory.json` and injects them into every conversation, so Jarvis remembers across restarts — exam dates, plans and anything saved with `/remember`. The **Scheduler** runs a background thread that fires tasks at their time: simple reminders, daily repeats, or agent tasks where Jarvis does the work (for example, preparing a summary or making notes) and saves the result in `data/results/`. The **Tools** are a safe calculator (no `eval`), a clock, notes, a web page reader, and remember/schedule/list-tasks commands. The graphical app (`app.py`) is a chat window with bubbles, a live sidebar showing pending tasks and memory, and scheduled-task results appearing right in the chat; `jarvis.py` is the text version. Jarvis understands English, Hindi and Hinglish, for example: "Mera Cyber Security paper 22 Oct ko hai, yaad rakh lo" or "Kal subah 7 baje mujhe yaad dilana ki DBMS revise karna hai". Reliable built-in commands are handled in code: `/remember <fact>`, `/facts`, `/schedule <YYYY-MM-DD HH:MM> <text>`, `/tasks`, `/notes`, `/forget <text>`, `/clear` and `/model <name>`.

## Technologies Used

- Python
- Ollama, with the `qwen3.5:4b` model by default
- Tkinter for the graphical app
- JSON files (`data/memory.json`) for persistent memory
- Setup and launcher scripts for Windows (`setup_windows.bat`, `Start-Jarvis.bat`) and Linux/macOS (`setup_linux.sh`, `start-jarvis.sh`)

## Architecture

The code is split by responsibility: `brain.py` talks to Ollama, `memory.py` loads and saves facts, tasks and history, `scheduler.py` runs the background thread that fires reminders and agent tasks, `tools.py` implements the calculator, clock, notes and web reader, `jarvis.py` is the text interface and `app.py` is the graphical interface. Configuration lives in `config.json` (model, Ollama URL, name and language). Persistent state lives in `data/` — `memory.json` for facts and history, and `data/results/` for the output of scheduled agent tasks. There is no server, no database and no cloud service anywhere in the loop.

## How to Run It

The easiest way is the one-click launcher: double-click `Start-Jarvis.bat` on Windows, or run `bash start-jarvis.sh` on Linux or macOS. The launcher finds Python, installs or starts Ollama if needed, downloads the model on the first run, and opens the app window. If Python is missing it opens the Python download page — install it with "Add to PATH" ticked, then double-click again.

One-time setup is about 10 minutes: on Windows install Python 3 (python.org, tick "Add to PATH") and Ollama (ollama.com/download), then run `setup_windows.bat`; on Linux/WSL2 run `bash setup_linux.sh`; on macOS install Ollama, then run `ollama pull qwen3.5:4b`.

From a terminal, the GUI is `python app.py` and the text version is `python jarvis.py`. For background reminders without opening the app, run `python jarvis.py --check` from a scheduled task or cron job.

## Limitations

- Jarvis runs only on the machine it is installed on, so it cannot answer when the laptop is off.
- A 4-billion-parameter model on a CPU laptop is slower and less capable than a large cloud model, and it can still make mistakes.
- Memory is a local JSON file, so it is not shared between devices and has no backup unless the user backs it up.
- Web reading depends on the page being reachable and readable as text.

## What I'd Improve Next

- Add voice input and spoken replies.
- Add a web interface so Jarvis can be used from a phone on the same network.
- Add automatic backups of `data/memory.json`.
- Add more tools, such as a calendar and a file search.

## Engineering Decisions

- **A local model over a cloud API:** privacy and cost were the point — nothing leaves the machine, there are no tokens and no subscription, at the cost of a smaller, slower model.
- **A 4-billion-parameter model over a larger one:** `qwen3.5:4b` was chosen to fit 8 GB RAM on CPU, so Jarvis runs on an ordinary student laptop with no GPU.
- **Memory in a JSON file over a database:** facts, tasks and history are simple structured data, so a plain JSON file is enough, easy to inspect and easy to back up, with no database to install.
- **Built-in commands handled in code over leaving everything to the model:** commands such as `/remember` and `/schedule` are parsed deterministically, so they always work instead of depending on the model interpreting them correctly.
- **A safe calculator over Python `eval`:** arithmetic is evaluated without executing arbitrary code, so a calculation can never run something unintended.
- **A one-click launcher over manual setup only:** finding Python, starting Ollama and downloading the model are automated, so the assistant is usable by someone who has never used a terminal.

## Troubleshooting

- If Jarvis does not reply, make sure Ollama is running and the configured model is installed, then restart Jarvis.
- To back up your saved facts, tasks and history, copy `data/memory.json` to a safe place. To restore it, put the copy back in the `data` folder while Jarvis is closed.


