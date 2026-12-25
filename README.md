AlterEgo MAX Bot (Alpha v0.1) 🤖

AlterEgo MAX Bot is a lightweight, privacy-first desktop automation agent for MAX Web (web.max.ru). Inspired by Alter Ego from Danganronpa, it runs quietly in your Windows system tray, automatically checks in on your behalf in daily group polls, and sends attendance messages to your supervisor—so you can sleep in without missing a check-in.
Status: v0.1.0-alpha — Battle-tested in real life across a full month of internship.

✨ Key Features

• Zero-Cost Autonomous Mode (No API Key Required): Uses a smart built-in keyword matcher by default to detect positive attendance options (e.g., "На месте", "Присутствую", "✅") at $0 cost.
• Flexible AI Engine (ai_engine.py):
	• keywords (default) — 100% free, instant local heuristic matching.
	• ollama — Connect to your local LLM via Ollama (http://localhost:11434/v1) for full offline AI reasoning.
	• api — Connect any OpenAI-compatible cloud endpoint (DeepSeek, OpenAI, OpenRouter, etc.).
	• Cascading Fallback: If an API key runs out of credits (402), times out, or Ollama isn't running, the bot seamlessly falls back to local keyword matching without crashing.
• Interactive Console TUI (setup_tui.py): Configure chats, schedules, AI providers, test AI responses, and log in to MAX Web via QR code—no manual code editing required.
• Human-Like Behavior & Anti-Misclick Protection: Randomized daily check-in windows (e.g., 10:00–10:59), weekday-only scheduling, auto-scroll into view, media-overlay detection, and Your choice vote verification.
• System Tray Integration: Minimalist background daemon (tray_app.py) with live status indicators, manual trigger, quick login window, and log viewer.

🚀 Quick Start (Windows)


Prerequisites

• Windows 10 / 11
• Python 3.10+ installed and added to PATH

Installation & Setup

1. Download and extract the latest release archive (or clone this repository to your PC).
2. Double-click start.bat. On first run, it automatically creates a virtual environment (.venv), installs dependencies from requirements.txt, downloads Playwright's Firefox engine, and generates a clean settings.json from settings.example.json.
3. Follow the TUI Setup Wizard:
	• Option 1: Set your group chat name, poll keyword, supervisor's contact name, check-in message, and active hours.
	• Option 2: Choose your AI engine (keywords, ollama, or api) and run a live test.
	• Option 3: Open MAX Web in Firefox and scan the QR code to save your local browser session (max_firefox_profile/).
	• Option 4: Launch the bot in the system tray (and optionally enable Windows startup).

📁 Project Structure

• start.bat — One-click bootstrapper & TUI launcher
• setup_tui.py — Interactive console configuration wizard
• tray_app.py — Background scheduler & Windows system tray app
• worker.py — Playwright browser automation & vote verifier
• ai_engine.py — Modular AI selector (Keywords / Ollama / Cloud API)
• settings_store.py — Safe JSON config loader & validator
• settings.example.json — Clean configuration template
• max_checkin.vbs — Silent background launcher (no console window)
• requirements.txt — Python dependencies
• .gitignore — Excludes personal sessions, keys, logs, and screenshots

🔒 Privacy & Security

• 100% Local Data: Your browser session (max_firefox_profile/), personal settings (settings.json), daily state (state.json), and logs (bot.log) never leave your machine and are excluded from Git via .gitignore.
• Safe to Share: Before zipping your folder to share with friends, make sure to delete settings.json, state.json, bot.log, and max_firefox_profile/ so only clean templates remain.

🗺️ Roadmap (v0.2+)

• Modern Desktop GUI (customtkinter) replacing the console TUI
• Standalone .exe release via PyInstaller
• Support for multiple check-in schedules and custom poll rules

⚠️ Disclaimer

This tool is intended for personal productivity and educational purposes. Use it responsibly and in accordance with your organization's or institution's policies.