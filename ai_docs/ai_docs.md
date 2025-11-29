# Always-On AI Assistant - Full Code Review & Documentation

**Version:** 0.1.1
**Last Updated:** 2025-11-29
**Status:** Functional / Development
**Python Version:** 3.10-3.11

---

## Table of Contents

1. [Project Status Summary](#project-status-summary)
2. [Architecture Overview](#architecture-overview)
3. [Module Documentation](#module-documentation)
4. [Entry Points](#entry-points)
5. [Configuration](#configuration)
6. [Prompt Templates](#prompt-templates)
7. [Commands Template](#commands-template)
8. [Dependencies](#dependencies)
9. [Code Quality Review](#code-quality-review)
10. [Security Considerations](#security-considerations)
11. [Testing](#testing)
12. [Usage Guide](#usage-guide)

---

## Project Status Summary

### Overall Status: **Functional**

| Component | Status | Notes |
|-----------|--------|-------|
| Core Speech-to-Text | Working | RealtimeSTT with Whisper models |
| Text-to-Speech | Working | ElevenLabs, pyttsx3, RealtimeTTS |
| DeepSeek Integration | Working | OpenAI-compatible API |
| Ollama Integration | Working | Local LLM support |
| Typer CLI Framework | Working | Command generation pipeline |
| Logging System | Working | Session-based with emoji formatting |
| Configuration | Working | YAML with dot-path access |

### Git Status
- **Branch:** `claude/review-document-code-01SwWSVXr2DDciCj4HA6wyF4`
- **Working Tree:** Clean
- **Recent Commits:** 5 progress commits

---

## Architecture Overview

```
+-------------------+     +------------------+     +-------------------+
|   RealtimeSTT     | --> |   TyperAgent/    | --> |   DeepSeek V3     |
|   (Speech Input)  |     |   PlainAssistant |     |   (LLM Brain)     |
+-------------------+     +------------------+     +-------------------+
                                  |
                                  v
                          +------------------+
                          |   execute()      |
                          |   (Shell Exec)   |
                          +------------------+
                                  |
                                  v
                          +------------------+     +-------------------+
                          |   Scratchpad     | --> |   ElevenLabs      |
                          |   (Memory Log)   |     |   (TTS Response)  |
                          +------------------+     +-------------------+
```

### Two Assistant Modes

| Mode | Entry Point | LLM | TTS | Purpose |
|------|-------------|-----|-----|---------|
| **Typer Assistant** | `main_typer_assistant.py` | DeepSeek V3 | ElevenLabs | Voice-to-CLI command generation |
| **Base Assistant** | `main_base_assistant.py` | Ollama (phi4) | Local (pyttsx3) | Conversational chat |

### Data Flow (Typer Assistant)

1. **Wake Word Detection**: User says "Ada" + command
2. **Speech Transcription**: RealtimeSTT converts audio to text
3. **Prompt Building**: XML template filled with typer commands + scratchpad + context
4. **Command Generation**: DeepSeek prefix_prompt generates CLI command
5. **Execution**: Shell subprocess runs the command
6. **Logging**: Result appended to scratchpad.md
7. **Feedback**: ElevenLabs speaks confirmation

---

## Module Documentation

### `modules/base_assistant.py` (108 lines)

**Class: `PlainAssistant`**

A conversational AI assistant for general chat interactions.

```python
class PlainAssistant:
    def __init__(self, logger: logging.Logger, session_id: str)
    def process_text(self, text: str) -> str
    def speak(self, text: str)
```

**Attributes:**
- `conversation_history: List[Dict]` - Maintains chat history
- `voice_type: str` - TTS engine type (local/realtime-tts/elevenlabs)
- `brain: str` - LLM model identifier (deepseek-v3/ollama:model)

**Key Features:**
- Ignores own speech (prevents feedback loop) at line 48-54
- Supports three TTS engines: pyttsx3, RealtimeTTS, ElevenLabs
- Supports both DeepSeek and Ollama backends

**Dependencies:** `deepseek.py`, `ollama.py`, `assistant_config.py`, `utils.py`

---

### `modules/typer_agent.py` (236 lines)

**Class: `TyperAgent`**

Generates and executes Typer CLI commands from natural language.

```python
class TyperAgent:
    def __init__(self, logger: logging.Logger, session_id: str)
    @classmethod
    def build_agent(cls, typer_file: str, scratchpad: List[str])
    def build_prompt(self, typer_file: str, scratchpad: str, context_files: List[str], prompt_text: str) -> str
    def process_text(self, text: str, typer_file: str, scratchpad: str, context_files: List[str], mode: str) -> str
    def think_speak(self, text: str)
    def speak(self, text: str)
```

**Execution Modes:**
| Mode | Behavior |
|------|----------|
| `default` | Generate command, save to scratchpad only |
| `execute` | Generate, execute, log to scratchpad |
| `execute-no-scratch` | Generate and execute without logging |

**Prompt Template Substitution (line 103-108):**
```python
formatted_prompt = (
    prompt_template.replace("{{typer-commands}}", typer_content)
    .replace("{{scratch_pad}}", scratchpad_content)
    .replace("{{context_files}}", context_content)
    .replace("{{natural_language_request}}", prompt_text)
)
```

**Key Method: `process_text()` (line 122-192)**
- Builds prompt with current state
- Uses `prefix_prompt()` to constrain DeepSeek output
- Handles three execution modes with markdown logging

---

### `modules/deepseek.py` (142 lines)

DeepSeek V3 API integration using OpenAI-compatible client.

**Client Initialization (line 11-13):**
```python
client = OpenAI(
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    base_url="https://api.deepseek.com/beta"
)
```

**Functions:**

| Function | Purpose | Return Type |
|----------|---------|-------------|
| `prompt(prompt, model)` | Basic completion | `str` |
| `fill_in_the_middle_prompt(prompt, suffix, model)` | FIM completion (max 4K tokens) | `str` |
| `json_prompt(prompt, model)` | JSON-formatted response | `dict` |
| `prefix_prompt(prompt, prefix, model, no_prefix)` | Constrained prefix generation | `str` |
| `prefix_then_stop_prompt(prompt, prefix, suffix, model)` | Prefix + suffix constraint | `str` |
| `conversational_prompt(messages, system_prompt, model)` | Multi-turn chat | `str` |

**Key Feature - Prefix Prompting (line 64-87):**
```python
messages = [
    {"role": "user", "content": prompt},
    {"role": "assistant", "content": prefix, "prefix": True},
]
```
Forces the model to start its response with the given prefix (e.g., `uv run python commands/template.py`).

---

### `modules/ollama.py` (33 lines)

Local LLM integration via Ollama.

```python
def conversational_prompt(
    messages: List[Dict[str, str]],
    system_prompt: str = "You are a helpful conversational assistant...",
    model: str = "phi4",
) -> str
```

**Default Model:** `phi4`
**Supports:** Any locally installed Ollama model via config

---

### `modules/execute_python.py` (25 lines)

Shell command execution utilities.

```python
def execute_uv_python(command: str, file_path: str) -> str
def execute(command: str) -> str
```

**Security Note:** Uses `shell=True` for command execution (line 16). This is intentional for command chaining support (`&&`), but requires trusted input.

---

### `modules/assistant_config.py` (43 lines)

YAML configuration loader with dot-path access.

```python
def get_config(dot_path_key: str, config_path: str = "assistant_config.yml") -> str
def get_config_file(config_path: str) -> str
```

**Usage:**
```python
get_config("typer_assistant.brain")  # Returns "deepseek-v3"
get_config("base_assistant.elevenlabs_voice")  # Returns "WejK3H1m7MI9CHnIjW9K"
```

Uses `dpath` library for path traversal.

---

### `modules/utils.py` (118 lines)

Utility functions for file paths, logging, and parsing.

**File Utilities:**
```python
def build_file_path(name: str) -> str              # Creates output/name
def build_file_name_session(name: str, session_id: str) -> str  # Creates output/session_id/name
def to_json_file_pretty(name: str, content: Union[Dict, List])
```

**Session Management:**
```python
def create_session_logger_id() -> str  # Returns: "20251129-143052-a1b2c3"
```

**Logging System (line 60-106):**
- Custom `EmojiFormatter` class with level-specific emojis
- Dual handlers: file + stdout
- Session-specific log files in `output/{session_id}/session.log`

**Emoji Mapping:**
| Level | Emoji |
|-------|-------|
| INFO | info |
| WARNING | warning |
| ERROR | x |
| CRITICAL | fire |
| DEBUG | bug |

**Markdown Parser (line 109-117):**
```python
def parse_markdown_backticks(str) -> str
```
Extracts code from markdown code blocks.

---

### `modules/data_types.py` (7 lines)

Pydantic models for data validation.

```python
class MockDataType(BaseModel):
    id: int
    name: str
```

---

## Entry Points

### `main_typer_assistant.py` (101 lines)

**Commands:**
- `ping` - Simple health check
- `awaken` - Main voice-to-command interface

**Awaken Command Options:**
```bash
uv run python main_typer_assistant.py awaken \
  --typer-file commands/template.py \
  --scratchpad scratchpad.md \
  --context file1.txt \
  --mode execute
```

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--typer-file` | `-f` | Path to Typer commands file | Required |
| `--scratchpad` | `-s` | Path to scratchpad markdown | Required |
| `--context` | `-c` | Additional context files | `[]` |
| `--mode` | `-m` | Execution mode | `default` |

**STT Configuration (line 42-76):**
```python
recorder = AudioToTextRecorder(
    spinner=False,
    post_speech_silence_duration=1.5,  # Wait after speech ends
    compute_type="float32",
    model="tiny.en",  # Fast but less accurate
    beam_size=8,
    batch_size=25,
    language="en",
    print_transcription_time=True,
)
```

**Wake Word Handling (line 81-84):**
```python
if assistant_name.lower() not in text.lower():
    print(f"Not {assistant_name} - ignoring")
    return
```

---

### `main_base_assistant.py` (77 lines)

**Commands:**
- `ping` - Health check
- `chat` - Conversational interface

**Usage:**
```bash
uv run python main_base_assistant.py chat
```

Uses simpler STT configuration with `tiny.en` model.

---

## Configuration

### `assistant_config.yml`

```yaml
typer_assistant:
  assistant_name: Ada
  human_companion_name: Dan
  ears: realtime-stt
  brain: deepseek-v3
  voice: elevenlabs
  elevenlabs_voice: WejK3H1m7MI9CHnIjW9K

base_assistant:
  assistant_name: Ada
  human_companion_name: Dan
  ears: realtime-stt
  brain: ollama:phi4
  voice: local
  elevenlabs_voice: WejK3H1m7MI9CHnIjW9K
```

| Field | Options | Description |
|-------|---------|-------------|
| `assistant_name` | Any string | Wake word for activation |
| `human_companion_name` | Any string | Used in response prompts |
| `ears` | `realtime-stt` | Speech-to-text engine |
| `brain` | `deepseek-v3`, `ollama:model` | LLM backend |
| `voice` | `local`, `elevenlabs`, `realtime-tts` | TTS engine |
| `elevenlabs_voice` | Voice ID | ElevenLabs voice clone ID |

### Environment Variables (`.env`)

```
DEEPSEEK_API_KEY=your_deepseek_api_key
ELEVEN_API_KEY=your_elevenlabs_api_key
```

---

## Prompt Templates

### `prompts/typer-commands.xml`

Purpose: Instruct LLM to generate valid Typer CLI commands.

**Key Instructions:**
1. Output only CLI command, no explanations
2. Use `-` for function names (not `_`)
3. Use spaces for arguments (not `=`)
4. Chain commands with `&&`
5. Return empty string for invalid requests
6. Use context files and scratchpad for decision-making

**Placeholders:**
- `{{typer-commands}}` - Full typer file content
- `{{scratch_pad}}` - Scratchpad content
- `{{context_files}}` - Additional context
- `{{natural_language_request}}` - User's request

---

### `prompts/concise-assistant-response.xml`

Purpose: Generate conversational feedback after command execution.

**Placeholders:**
- `{{latest_action}}` - Description of what was done
- `{{human_companion_name}}` - User's name
- `{{personal_ai_assistant_name}}` - Assistant's name

**Style Guidelines:**
- Short, concise, conversational
- No markdown, dashes, asterisks
- Neutral and forward-focused

---

## Commands Template

### `commands/template.py` (823 lines)

A comprehensive Typer CLI application demonstrating available commands.

**Database Schema:**
```sql
users (id, username, role, created_at)
tasks (id, task_name, priority, status, created_at)
logs (id, message, level, created_at)
```

**Available Commands:**

| Command | Purpose | Key Options |
|---------|---------|-------------|
| `ping-server` | Health check | `--wait` |
| `show-config` | Display current config | |
| `list-files` | List directory contents | `--directory` |
| `list-users` | Query users from DB | `--role` |
| `create-user` | Add user to DB | `--username`, `--role` |
| `delete-user` | Remove user | `--username` |
| `generate-report` | Create report file | `--type` (csv/txt) |
| `backup-data` | Create backup | `--name` |
| `restore-data` | Restore from backup | `--name` |
| `summarize-logs` | Log statistics | `--level` |
| `encrypt` | Caesar cipher encrypt | `--text`, `--shift` |
| `decrypt` | Caesar cipher decrypt | `--text`, `--shift` |
| `export-data` | Export table to file | `--table`, `--format` |
| `import-data` | Import from file | `--file`, `--table` |
| `diff-files` | Compare two files | `--file1`, `--file2` |

---

## Dependencies

### Core Dependencies (`pyproject.toml`)

```toml
dependencies = [
    # LLM APIs
    "anthropic>=0.39.0",
    "google-generativeai>=0.8.3",
    "ollama>=0.4.1",
    "openai[realtime]>=1.59.0",

    # LLM Wrappers
    "llm>=0.18",
    "llm-claude-3>=0.9",
    "llm-gemini>=0.4.2",

    # Speech
    "realtimestt>=0.3.93",
    "realtimetts[system]==0.4.40",
    "pyttsx3>=2.98",
    "elevenlabs>=1.50.3",

    # Framework
    "typer>=0.13.1",
    "pydantic>=2.10.2",
    "rich>=13.9.4",

    # Configuration
    "python-dotenv>=1.0.1",
    "pyyaml>=6.0.2",
    "dpath>=2.2.0",

    # Testing
    "pytest>=8.3.3",
]
```

---

## Code Quality Review

### Strengths

1. **Modular Architecture**: Clear separation of concerns between assistants, LLM integrations, and utilities
2. **Configuration-Driven**: YAML-based configuration with dot-path access
3. **Multi-Backend Support**: Supports DeepSeek, Ollama, and multiple TTS engines
4. **Comprehensive Logging**: Session-based logging with emoji formatting
5. **Prefix Prompting**: Effective use of DeepSeek's prefix feature for command generation
6. **Scratchpad Pattern**: Active memory for context persistence

### Areas for Improvement

1. **Error Handling**
   - `execute_python.py:12-24`: Catches `SubprocessError` but other exceptions could occur
   - Some exception handlers re-raise without context

2. **Type Annotations**
   - Most functions have type hints, but some are incomplete
   - `utils.py:109`: Parameter named `str` shadows built-in

3. **Code Duplication**
   - TTS initialization repeated in both assistants
   - Consider extracting to a shared TTS factory

4. **Unused Attributes**
   - `TyperAgent.previous_successful_requests` and `previous_responses` are initialized but not used

5. **Magic Strings**
   - Voice types (`"local"`, `"elevenlabs"`) could be enums
   - Model names should be constants

---

## Security Considerations

### Shell Command Execution

**Risk:** `execute_python.py:16` uses `shell=True`

```python
result = subprocess.run(
    command,
    shell=True,  # Potential command injection
    capture_output=True,
    text=True,
)
```

**Mitigation:** Commands are generated by the LLM from a constrained template. However, if the LLM is manipulated or the typer file is compromised, arbitrary commands could execute.

**Recommendation:**
- Validate generated commands against allowed patterns
- Consider sandboxing command execution
- Log all executed commands for audit

### API Keys

**Risk:** Keys stored in `.env` file

**Mitigation:**
- `.env` is in `.gitignore` (verified)
- `.env.sample` provided without actual keys

---

## Testing

### Test Files

| File | Coverage |
|------|----------|
| `tests/deepseek_test.py` | DeepSeek API functions |
| `tests/execute_python_test.py` | Shell execution |
| `tests/data_types_test.py` | Pydantic models |

### Running Tests

```bash
uv run pytest
uv run pytest -v  # Verbose
uv run pytest tests/deepseek_test.py  # Single file
```

---

## Usage Guide

### Quick Start

1. **Setup Environment**
```bash
cp .env.sample .env
# Edit .env with your API keys
uv sync
```

2. **Run Typer Assistant**
```bash
uv run python main_typer_assistant.py awaken \
  --typer-file commands/template.py \
  --scratchpad scratchpad.md \
  --mode execute
```

3. **Speak Commands**
```
"Ada, list all users"
"Ada, ping the server and wait for a response"
"Ada, create user admin123 with role admin"
```

4. **Run Chat Assistant**
```bash
uv run python main_base_assistant.py chat
```

### Quick Launch Scripts

```bash
./ada.sh  # Launch Ada with execute mode
./sonnet-architect.sh  # Aider with Claude Sonnet
./deepseek-architect.sh  # Aider with DeepSeek
```

### Custom Commands

Create a new typer file by copying `commands/template_empty.py` and implementing your own commands. Point the assistant to it with `--typer-file`.

---

## File Reference Index

| File | Lines | Purpose |
|------|-------|---------|
| `main_typer_assistant.py` | 101 | Typer assistant entry point |
| `main_base_assistant.py` | 77 | Chat assistant entry point |
| `modules/typer_agent.py` | 236 | Command generation agent |
| `modules/base_assistant.py` | 108 | Conversational assistant |
| `modules/deepseek.py` | 142 | DeepSeek API integration |
| `modules/ollama.py` | 33 | Ollama integration |
| `modules/utils.py` | 118 | Utilities and logging |
| `modules/execute_python.py` | 25 | Shell execution |
| `modules/assistant_config.py` | 43 | YAML config loader |
| `modules/data_types.py` | 7 | Pydantic models |
| `commands/template.py` | 823 | Full command template |
| `commands/template_empty.py` | 372 | Empty command skeleton |
| `prompts/typer-commands.xml` | 33 | Command generation prompt |
| `prompts/concise-assistant-response.xml` | 21 | Response generation prompt |

---

*Documentation generated by code review on 2025-11-29*
