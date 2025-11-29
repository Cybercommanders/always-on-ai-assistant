# Always-On AI Assistant - Code Review & Documentation

> **Version:** 0.1.1
> **Last Updated:** 2025-11-29
> **Python:** 3.10 - 3.11

## Executive Summary

This project implements a voice-activated AI assistant system that converts natural language speech into executable CLI commands. It features two distinct assistant architectures: a **TyperAgent** (command-generating assistant) and a **PlainAssistant** (conversational assistant), both supporting multiple AI backends and text-to-speech engines.

---

## Project Status: CLEAN

- Git status: Clean working tree
- Branch: `claude/review-document-code-01CrZzDLqFBeCXW7T2FoAr5T`
- No uncommitted changes

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         User (Speech Input)                              │
└─────────────────────────────────────┬───────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    RealtimeSTT (Speech-to-Text)                          │
│                    Model: whisper tiny.en / small.en                     │
└─────────────────────────────────────┬───────────────────────────────────┘
                                      │
            ┌─────────────────────────┴─────────────────────────┐
            ▼                                                   ▼
┌───────────────────────────┐                      ┌───────────────────────────┐
│     TyperAgent            │                      │     PlainAssistant        │
│     (Command Mode)        │                      │     (Chat Mode)           │
│                           │                      │                           │
│  Brain: DeepSeek V3       │                      │  Brain: Ollama/DeepSeek   │
│  Voice: ElevenLabs        │                      │  Voice: Local/ElevenLabs  │
│  Output: CLI Commands     │                      │  Output: Conversation     │
└─────────────┬─────────────┘                      └─────────────┬─────────────┘
              │                                                  │
              ▼                                                  ▼
┌───────────────────────────┐                      ┌───────────────────────────┐
│  Execute Shell Commands   │                      │  Text-to-Speech Output    │
│  (subprocess)             │                      │                           │
└───────────────────────────┘                      └───────────────────────────┘
```

---

## Directory Structure

```
always-on-ai-assistant/
├── main.py                      # Empty placeholder (1 line)
├── main_base_assistant.py       # Entry point for PlainAssistant chat mode
├── main_typer_assistant.py      # Entry point for TyperAgent command mode
├── assistant_config.yml         # YAML configuration for both assistants
├── pyproject.toml               # Project dependencies and metadata
├── check.py                     # Utility script (not documented)
│
├── modules/                     # Core library modules
│   ├── __init__.py
│   ├── assistant_config.py      # YAML config loader with dot-path access
│   ├── base_assistant.py        # PlainAssistant class implementation
│   ├── typer_agent.py           # TyperAgent class implementation
│   ├── deepseek.py              # DeepSeek API wrapper functions
│   ├── ollama.py                # Ollama API wrapper functions
│   ├── execute_python.py        # Shell command execution utilities
│   ├── data_types.py            # Pydantic data models
│   └── utils.py                 # Logging, file utilities, helpers
│
├── commands/                    # Typer CLI command templates
│   ├── template.py              # Full implementation with SQLite backend
│   └── template_empty.py        # Stub template for command signatures
│
├── prompts/                     # AI prompt templates (XML format)
│   ├── typer-commands.xml       # Prompt for generating Typer CLI commands
│   └── concise-assistant-response.xml  # Prompt for spoken feedback
│
├── tests/                       # Pytest test suite
│   ├── __init__.py
│   ├── data_types_test.py       # Data model tests
│   ├── deepseek_test.py         # DeepSeek API tests
│   └── execute_python_test.py   # Shell execution tests
│
├── ai_docs/                     # AI documentation
│   └── ai_docs.md               # This file
│
├── images/                      # Project images
│   └── ada-deepseek-v3.png
│
├── scratchpad.md                # Dynamic memory/log for assistant actions
├── .env.sample                  # Environment variable template
├── .python-version              # Python version specification
└── .gitignore
```

---

## Core Modules Analysis

### 1. `main_typer_assistant.py` (Entry Point - Command Mode)

**Purpose:** Provides the "awaken" command to start the voice-activated command generator.

**Key Features:**
- Uses `RealtimeSTT.AudioToTextRecorder` for speech recognition
- Configurable speech model (`tiny.en` default, `small.en`, `large-v3` options)
- Wake word activation (assistant must be addressed by name)
- Three execution modes:
  - `default`: Generate command, save to scratchpad
  - `execute`: Generate and execute command, save results to scratchpad
  - `execute-no-scratch`: Generate and execute, no logging

**CLI Usage:**
```bash
uv run python main_typer_assistant.py awaken \
  --typer-file commands/template.py \
  --scratchpad scratchpad.md \
  --mode execute
```

**Code Quality:** Good. Well-structured with clear separation of concerns.

---

### 2. `main_base_assistant.py` (Entry Point - Chat Mode)

**Purpose:** Provides a simple conversational chat interface.

**Key Features:**
- Maintains conversation history for context
- Wake word activation (must say assistant's name)
- Configurable brain (Ollama or DeepSeek) and voice (local or ElevenLabs)

**CLI Usage:**
```bash
uv run python main_base_assistant.py chat
```

**Code Quality:** Good. Clean implementation with proper error handling.

---

### 3. `modules/typer_agent.py` (TyperAgent Class)

**Purpose:** Core class for converting natural language to Typer CLI commands.

**Key Methods:**
| Method | Description |
|--------|-------------|
| `build_agent()` | Class method to create configured instance |
| `build_prompt()` | Assembles prompt from templates and context |
| `process_text()` | Main processing pipeline: prompt → AI → command → execute |
| `think_speak()` | Generates and speaks conversational feedback |
| `speak()` | ElevenLabs TTS output |

**Flow:**
1. Load typer commands file, scratchpad, and context files
2. Fill prompt template with current state
3. Send to DeepSeek with prefix constraint (`uv run python <file>`)
4. Execute generated command (if in execute mode)
5. Log results to scratchpad with timestamp
6. Speak feedback to user

**Code Quality:** Good. Modular design, but the `prefix_prompt` dependency on DeepSeek's beta API is notable.

---

### 4. `modules/base_assistant.py` (PlainAssistant Class)

**Purpose:** Simple conversational assistant maintaining chat history.

**Supported Backends:**
- **Brain:** `deepseek-v3`, `ollama:phi4`, `ollama:<any model>`
- **Voice:** `local` (pyttsx3), `realtime-tts` (SystemEngine), `elevenlabs`

**Code Quality:** Good. Clean abstraction over multiple TTS backends.

---

### 5. `modules/deepseek.py` (DeepSeek API Wrapper)

**Purpose:** Provides various prompting strategies for DeepSeek V3.

**Functions:**
| Function | Description |
|----------|-------------|
| `prompt()` | Basic completion |
| `fill_in_the_middle_prompt()` | FIM completion (max 4K tokens) |
| `json_prompt()` | Returns JSON object response |
| `prefix_prompt()` | Forces response to start with specific prefix |
| `prefix_then_stop_prompt()` | Prefix + stop sequence constraint |
| `conversational_prompt()` | Multi-turn conversation with system prompt |

**Notable:** Uses DeepSeek's beta API (`https://api.deepseek.com/beta`) for prefix prompting feature.

**Code Quality:** Good. Well-documented functions with clear parameter descriptions.

---

### 6. `modules/ollama.py` (Ollama API Wrapper)

**Purpose:** Local LLM support via Ollama.

**Functions:**
- `conversational_prompt()` - Multi-turn conversation with system prompt

**Code Quality:** Good. Simple and focused.

---

### 7. `modules/execute_python.py` (Command Execution)

**Purpose:** Execute shell commands and capture output.

**Functions:**
| Function | Description |
|----------|-------------|
| `execute()` | Run arbitrary shell command |
| `execute_uv_python()` | Run Python file with uv |

**Security Note:** Uses `shell=True` in subprocess - this is intentional for the use case but requires trusted input.

**Code Quality:** Adequate. Simple implementation, security considerations documented.

---

### 8. `modules/assistant_config.py` (Configuration Loader)

**Purpose:** Load YAML config with dot-path access (e.g., `typer_assistant.brain`).

**Dependencies:** Uses `dpath` for nested dictionary traversal.

**Code Quality:** Good. Clean implementation with proper error handling.

---

### 9. `modules/utils.py` (Utilities)

**Purpose:** Shared utility functions.

**Key Functions:**
| Function | Description |
|----------|-------------|
| `build_file_path()` | Create path in output directory |
| `build_file_name_session()` | Session-specific file paths |
| `create_session_logger_id()` | Generate unique session IDs |
| `setup_logging()` | Configure emoji-formatted logging |
| `parse_markdown_backticks()` | Extract code from markdown blocks |

**Code Quality:** Good. Well-organized utilities with emoji-enabled logging.

---

## Commands Template Analysis

### `commands/template.py`

**Purpose:** Demonstration of voice-controlled database operations.

**Database:** SQLite with three tables:
- `users` (id, username, role, created_at)
- `tasks` (id, task_name, priority, status, created_at)
- `logs` (id, message, level, created_at)

**Available Commands (22 total):**

| Command | Description |
|---------|-------------|
| `ping-server` | Mock server ping with response time |
| `show-config` | Display assistant configuration |
| `list-files` | List directory contents |
| `list-users` | Query users with role filter and sorting |
| `create-user` | Create user with role |
| `delete-user` | Delete user by ID (requires --confirm) |
| `generate-report` | Export table to JSON |
| `backup-data` | Copy database to backup directory |
| `restore-data` | Restore from backup (requires --overwrite) |
| `summarize-logs` | Display log file lines |
| `upload-file` | Mock file upload |
| `download-file` | Mock file download |
| `filter-records` | Query with LIKE search |
| `compare-files` | Unified diff comparison |
| `encrypt-data` | Caesar cipher encryption (demo) |
| `decrypt-data` | Caesar cipher decryption (demo) |
| `migrate-database` | Copy database with --dry-run option |
| `queue-task` | Add task with priority |
| `remove-task` | Delete task (requires --force) |
| `list-tasks` | List tasks with filters |
| `inspect-task` | Show task details (JSON option) |

**Auto-seeding:** Database is automatically seeded with 25 rows per table on first run.

**Security Note:** `filter_records` constructs SQL with f-strings - the table name is validated but column matching uses parameterized queries.

---

### `commands/template_empty.py`

**Purpose:** Stub template showing command signatures without implementations.

Contains 30 command stubs that can be used as a starting point for new command sets.

---

## Prompt Templates

### `prompts/typer-commands.xml`

**Purpose:** Convert natural language to CLI commands.

**Template Variables:**
- `{{typer-commands}}` - The Python Typer file content
- `{{scratch_pad}}` - Current scratchpad state
- `{{context_files}}` - Additional context files
- `{{natural_language_request}}` - User's speech input

**Key Instructions:**
1. Output only CLI command (no explanations)
2. Use hyphens for command names (not underscores)
3. Use spaces for arguments (not `=`)
4. Chain multiple commands with `&&`
5. Return empty string for invalid requests

---

### `prompts/concise-assistant-response.xml`

**Purpose:** Generate brief spoken feedback after command execution.

**Template Variables:**
- `{{latest_action}}` - What was just done
- `{{human_companion_name}}` - User's name
- `{{personal_ai_assistant_name}}` - Assistant's name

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

---

## Dependencies

**Core AI/ML:**
- `anthropic>=0.39.0` - Anthropic API client
- `google-generativeai>=0.8.3` - Google Gemini API
- `openai[realtime]>=1.59.0` - OpenAI client (used for DeepSeek)
- `ollama>=0.4.1` - Local LLM support
- `llm>=0.18` / `llm-claude-3` / `llm-gemini` - LLM CLI tools

**Speech:**
- `realtimestt>=0.3.93` - Real-time speech-to-text
- `realtimetts[system]==0.4.40` - Text-to-speech
- `elevenlabs>=1.50.3` - ElevenLabs TTS API
- `pyttsx3>=2.98` - Local TTS fallback

**Utilities:**
- `typer>=0.13.1` / `rich>=13.9.4` - CLI framework
- `pydantic>=2.10.2` - Data validation
- `pyyaml>=6.0.2` - Config parsing
- `dpath>=2.2.0` - Nested dict access
- `python-dotenv>=1.0.1` - Environment loading

---

## Test Coverage

### Test Files:

1. **`tests/data_types_test.py`** - Validates Pydantic model creation
2. **`tests/deepseek_test.py`** - Tests all DeepSeek prompt functions (requires API key)
3. **`tests/execute_python_test.py`** - Tests shell execution and uv python running

**Run Tests:**
```bash
uv run pytest tests/ -v
```

**Note:** `deepseek_test.py` requires `DEEPSEEK_API_KEY` environment variable.

---

## Code Quality Assessment

### Strengths:
1. **Modular Architecture** - Clear separation between STT, LLM, TTS, and command execution
2. **Configuration-Driven** - YAML config with dot-path access
3. **Multiple Backend Support** - Ollama (local) and DeepSeek (cloud)
4. **Good Logging** - Session-based logging with emoji formatting
5. **Prompt Engineering** - Well-structured XML prompt templates
6. **Demonstration Commands** - Comprehensive template with real database operations

### Areas for Improvement:
1. **Type Hints** - Many functions lack complete type annotations
2. **Error Handling** - Some bare `except Exception` blocks could be more specific
3. **Documentation** - Inline docstrings could be more comprehensive
4. **Tests** - Limited test coverage (no tests for TyperAgent or PlainAssistant)
5. **Security** - `shell=True` in subprocess and dynamic SQL (table names)

### Minor Issues:
- `modules/assistant_config.py:22` has a typo in the docstring: `ke{y` should be `key`
- `main.py` is an empty placeholder file
- Variable shadowing in `utils.py:109-117` (`str` parameter shadows built-in)

---

## Usage Examples

### Start TyperAgent (Voice-to-Command):
```bash
# Copy and configure environment
cp .env.sample .env
# Edit .env with DEEPSEEK_API_KEY and ELEVEN_API_KEY

# Start the assistant
uv run python main_typer_assistant.py awaken \
  --typer-file commands/template.py \
  --scratchpad scratchpad.md \
  --mode execute

# Say: "Ada, ping the server wait for a response"
```

### Start PlainAssistant (Chat Mode):
```bash
uv run python main_base_assistant.py chat
# Say: "Ada, how are you today?"
```

### Run Tests:
```bash
uv run pytest tests/ -v
```

---

## Security Considerations

1. **API Keys** - Stored in `.env` file (gitignored)
2. **Shell Execution** - Uses `shell=True` with AI-generated commands (trusted input assumed)
3. **Database** - SQLite file stored locally
4. **Encryption Demo** - Caesar cipher is for demonstration only, not secure

---

## Future Enhancements (Potential)

1. Add more LLM backend options (Claude, GPT-4, Gemini)
2. Implement streaming responses for faster TTS
3. Add command confirmation mode for destructive operations
4. Create web UI for monitoring and configuration
5. Add conversation persistence across sessions
6. Implement rate limiting for API calls
7. Add comprehensive integration tests

---

## Files Reference

| File | Lines | Purpose |
|------|-------|---------|
| `main_typer_assistant.py` | 101 | TyperAgent entry point |
| `main_base_assistant.py` | 77 | PlainAssistant entry point |
| `modules/typer_agent.py` | 236 | Command generation agent |
| `modules/base_assistant.py` | 108 | Chat assistant |
| `modules/deepseek.py` | 142 | DeepSeek API wrapper |
| `modules/ollama.py` | 33 | Ollama API wrapper |
| `modules/execute_python.py` | 25 | Shell execution |
| `modules/utils.py` | 118 | Utilities and logging |
| `modules/assistant_config.py` | 44 | Config loader |
| `modules/data_types.py` | 7 | Pydantic models |
| `commands/template.py` | 824 | Full command template |
| `commands/template_empty.py` | 373 | Stub template |
| `prompts/typer-commands.xml` | 33 | Command generation prompt |
| `prompts/concise-assistant-response.xml` | 21 | Feedback prompt |

---

*Documentation generated by Claude Code review on 2025-11-29*
