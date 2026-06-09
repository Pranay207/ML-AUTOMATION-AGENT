<p align="center">
  <a href="https://github.com/huggingface/ml-automation-agent/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-Apache_2.0-blue.svg"></a>
  <a href="https://smolagents-ml-automation-agent.hf.space/"><img alt="Website" src="https://img.shields.io/website/https/smolagents-ml-automation-agent.hf.space.svg?down_color=red&down_message=offline&up_message=online"></a>
</p>

<p align="center">
  <img src="frontend/public/smolagents.webp" alt="smolagents logo" width="160" />
</p>

# ML Automation Agent

ML Automation Agent is a Hugging Face-powered assistant for machine learning engineering. It can research tasks, write code, inspect datasets, work with models and papers, and run tools through either a local filesystem runtime or Hugging Face sandbox tooling.

## Overview

- Chat-first CLI agent for ML workflows
- Headless mode for one-shot prompts
- React + FastAPI web application
- Local model support through OpenAI-compatible endpoints
- Hugging Face router support for hosted inference
- Session persistence and trace sharing to Hugging Face datasets
- Optional Slack notifications for approvals and status updates

## Repository Structure

```text
ML AUTOMATION/
|- agent/        CLI agent, prompts, tools, session logic
|- backend/      FastAPI backend for the web app
|- frontend/     React + Vite frontend
|- configs/      Default CLI and frontend agent configs
|- scripts/      KPI, SFT, backlog, and maintenance scripts
|- tests/        Unit and integration tests
|- session_logs/ Local saved sessions
```

## Requirements

- Python 3.11+
- Node.js 18+
- npm
- A Hugging Face token for hosted-router and sandbox features
- A GitHub token for GitHub-integrated tools

## Environment Variables

Create a `.env` file in the project root:

```env
HF_TOKEN=<your-hugging-face-token>
GITHUB_TOKEN=<your-github-token>
```

Optional local model settings:

```env
LOCAL_LLM_BASE_URL=http://localhost:8000
LOCAL_LLM_API_KEY=<optional-local-api-key>
```

Optional OAuth settings for real web login:

```env
OAUTH_CLIENT_ID=<your-oauth-client-id>
OAUTH_CLIENT_SECRET=<your-oauth-client-secret>
```

If `OAUTH_CLIENT_ID` is not set, the backend runs in local dev auth mode.

## Quick Start

Install the project:

```powershell
cd "C:\Users\Shiva\Downloads\ml-automation-agent\ML AUTOMATION"
python -m pip install -e .
```

Install development dependencies for tests and linting:

```powershell
python -m pip install -e ".[dev]"
```

Run the CLI agent:

```powershell
python -m agent.main
```

Run a one-shot prompt:

```powershell
python -m agent.main "Build a data pipeline for CSV to Hugging Face."
```

## Commands

### Project Setup

```powershell
cd "C:\Users\Shiva\Downloads\ml-automation-agent\ML AUTOMATION"
python -m pip install -e .
python -m pip install -e ".[dev]"
```

### CLI Agent

Start interactive mode:

```powershell
python -m agent.main
```

Show help:

```powershell
python -m agent.main --help
```

Run a one-shot prompt:

```powershell
python -m agent.main "Fine-tune a model on my dataset"
```

Disable streaming:

```powershell
python -m agent.main --no-stream
```

Limit iterations:

```powershell
python -m agent.main --max-iterations 10
```

Use sandbox tools:

```powershell
python -m agent.main --sandbox-tools
```

Use a local model:

```powershell
python -m agent.main --model ollama/llama3.1:8b
```

Use a local model with a prompt:

```powershell
python -m agent.main --model ollama/llama3.1:8b "Summarize this dataset"
```

### Web App

Start the backend:

```powershell
cd "C:\Users\Shiva\Downloads\ml-automation-agent\ML AUTOMATION\backend"
uv run uvicorn main:app --host ::1 --port 7860
```

Fallback backend command if `uv` is unavailable:

```powershell
cd "C:\Users\Shiva\Downloads\ml-automation-agent\ML AUTOMATION\backend"
python -m uvicorn main:app --host 127.0.0.1 --port 7860
```

Start the frontend:

```powershell
cd "C:\Users\Shiva\Downloads\ml-automation-agent\ML AUTOMATION\frontend"
npm ci
npm run dev
```

Frontend URL:

```text
http://localhost:5173/
```

Backend health check:

```text
http://localhost:7860/api
http://localhost:7860/api/health
```

Preview the production frontend build:

```powershell
cd "C:\Users\Shiva\Downloads\ml-automation-agent\ML AUTOMATION\frontend"
npm run build
npm run preview
```

### Frontend

Install dependencies:

```powershell
cd "C:\Users\Shiva\Downloads\ml-automation-agent\ML AUTOMATION\frontend"
npm ci
```

Run dev server:

```powershell
npm run dev
```

Build:

```powershell
npm run build
```

Preview build:

```powershell
npm run preview
```

Lint:

```powershell
npm run lint
```

### Backend

Run backend locally:

```powershell
cd "C:\Users\Shiva\Downloads\ml-automation-agent\ML AUTOMATION\backend"
uv run uvicorn main:app --host ::1 --port 7860
```

### Testing

Run all tests:

```powershell
cd "C:\Users\Shiva\Downloads\ml-automation-agent\ML AUTOMATION"
python -m pytest
```

If async tests fail because `pytest-asyncio` is missing, install dev extras first:

```powershell
python -m pip install -e ".[dev]"
```

Run unit tests:

```powershell
python -m pytest tests\unit
```

Run integration tests:

```powershell
python -m pytest tests\integration
```

Run one test file:

```powershell
python -m pytest tests\unit\test_llm_error_classification.py
```

### Code Quality

Run Ruff checks:

```powershell
uv run ruff check .
uv run ruff format --check .
```

Auto-format:

```powershell
uv run ruff format .
```

## Interactive Slash Commands

Available inside the running CLI agent:

```text
/help
/new
/clear
/undo
/compact
/resume [index|id|path]
/model [id]
/effort [level]
/yolo
/status
/share-traces [public|private]
/quit
exit
/exit
```

Examples:

```text
/model ollama/llama3.1:8b
/share-traces private
/resume 3
```

## Local Models

Local models are accessed through OpenAI-compatible endpoints. The agent does not load model weights directly from disk. Start your inference server first, then choose the provider-prefixed model id.

Supported prefixes:

- `ollama/`
- `vllm/`
- `lm_studio/`
- `llamacpp/`

Examples:

```powershell
python -m agent.main --model ollama/llama3.1:8b
python -m agent.main --model vllm/meta-llama/Llama-3.1-8B-Instruct
```

Inside the interactive session:

```text
/model ollama/llama3.1:8b
/model lm_studio/google/gemma-3-4b
/model llamacpp/llama-3.1-8b-instruct
```

## Sandbox Runtime

The default CLI runtime uses local filesystem tools. To use Hugging Face sandbox tooling and remote GPU test environments:

```powershell
python -m agent.main --sandbox-tools
```

To make sandbox mode the default, edit `~/.config/ml-automation-agent/cli_agent_config.json`:

```json
{ "tool_runtime": "sandbox" }
```

Sandbox mode requires `HF_TOKEN`, even when using local model workflows.

## Trace Sharing

Sessions can be uploaded to a private Hugging Face dataset in JSONL format. By default, the personal dataset is:

```text
{your-hf-username}/ml-automation-agent-sessions
```

Interactive commands:

```text
/share-traces
/share-traces public
/share-traces private
```

Disable globally:

```json
{ "share_traces": false }
```

Override the destination repository:

```json
{ "personal_trace_repo_template": "{hf_user}/my-custom-traces" }
```

## Slack Notifications

Optional Slack environment variables:

```env
SLACK_BOT_TOKEN=xoxb-...
SLACK_CHANNEL_ID=C...
ML_AUTOMATION_AGENT_SLACK_NOTIFICATIONS=false
ML_AUTOMATION_AGENT_SLACK_DESTINATION=slack.ops
ML_AUTOMATION_AGENT_SLACK_AUTO_EVENTS=approval_required,error,turn_complete
ML_AUTOMATION_AGENT_SLACK_ALLOW_AGENT_TOOL=true
ML_AUTOMATION_AGENT_SLACK_ALLOW_AUTO_EVENTS=true
```

Equivalent config snippet:

```json
{
  "messaging": {
    "enabled": true,
    "auto_event_types": ["approval_required", "error", "turn_complete"],
    "destinations": {
      "slack.ops": {
        "provider": "slack",
        "token": "${SLACK_BOT_TOKEN}",
        "channel": "${SLACK_CHANNEL_ID}",
        "allow_agent_tool": true,
        "allow_auto_events": true
      }
    }
  }
}
```

## Configuration

Main config files:

- `configs/cli_agent_config.json`
- `configs/frontend_agent_config.json`

Example MCP server configuration:

```json
{
  "model_name": "anthropic/claude-opus-4.8:fal-ai",
  "mcpServers": {
    "your-server-name": {
      "transport": "http",
      "url": "https://example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${YOUR_TOKEN}"
      }
    }
  }
}
```

## Development Notes

- Prefer `npm ci` over `npm install` in `frontend/`.
- Vite proxies `/api` and `/auth` to `http://localhost:7860`.
- If `127.0.0.1:7860` is busy, binding the backend to `::1` usually works better with the frontend proxy.
- Web sessions default to Kimi K2.6 for free users and Claude Opus 4.8 for Pro users.
- The CLI default model comes from `configs/cli_agent_config.json`.
- Production frontend builds currently succeed with a large main bundle warning; the app still builds, but chunk-splitting would improve load performance.

## Citation

If you use ML Automation Agent in your work, cite it as:

```bibtex
@Misc{ml-automation-agent,
  title =        {ML Automation Agent: an agent that autonomously researches, writes, and ships ML related code using the Hugging Face ecosystem},
  author =       {Aksel Joonas Reedi, Henri Bonamy, Yoan Di Cosmo, Leandro von Werra, Lewis Tunstall},
  howpublished = {\url{https://github.com/huggingface/ml-automation-agent}},
  year =         {2026}
}
```
