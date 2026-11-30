# first-ai-harness

A small, educational AI agent harness in Python. It wraps an external coding agent (by default the `claude` CLI) in a controlled workflow: collect context, plan, ask for human approval, run the agent, verify the result, retry if needed, and log every step.

The harness does not write code itself. It supervises an agent that does.

## How it works

```
task -> context -> plan -> human approval -> agent execution -> verification
                                                   ^                 |
                                                   +---- retry ------+ (on failure)
```

1. **Task received**: `main.py` passes a task description to the harness.
2. **Context collection** (`harness/context.py`): reads the project's source and text files (`.py`, `.md`, `.txt`, `.json`, `.toml`, `.yaml`, `.yml`), skipping `.venv` and `__pycache__`, up to a character limit.
3. **Planning** (`harness/planner.py`): builds an `ExecutionPlan` with the objective, files to inspect, expected changes and verification steps.
4. **Human approval** (`harness/orchestrator.py`): prints the plan and waits for you to type `yes`. Any other answer cancels the run.
5. **Execution** (`harness/executor.py`): runs the agent command inside the target project. Commands matching a blocklist (for example `rm -rf`, `shutdown`) are refused, and each command has a timeout.
6. **Verification** (`harness/verifier.py`): runs the test command and checks that the division-by-zero guard and its test exist.
7. **Retry**: if verification fails, the agent runs again, up to `max_retries` times.
8. **Logging** (`harness/logger.py`): every event is printed and appended to a JSONL file in `logs/`.

## Project layout

```
first-ai-harness/
├── harness/
│   ├── config.py        # HarnessConfig dataclass
│   ├── context.py       # Repository context and path-boundary check
│   ├── planner.py       # ExecutionPlan and create_plan
│   ├── executor.py      # Agent and command execution with safety checks
│   ├── verifier.py      # Test run and result checks
│   ├── logger.py        # JSONL event logger
│   └── orchestrator.py  # AIHarness workflow and human approval
├── sample_project/
│   ├── calculator.py        # Target code the agent modifies
│   └── test_calculator.py   # Tests for the calculator
├── logs/                # One .jsonl file per run
├── main.py              # Entry point and configuration
└── requirements.txt
```

## Requirements

- Python 3.10 or newer
- `pytest` (listed in `requirements.txt`)
- An agent CLI available on your `PATH`, such as `claude`, unless you use the simulated agent

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

The harness prints the proposed plan. Type `yes` to approve. Typing `y` or anything else cancels the run, and the harness reports `Harness failed.`

### Configuration

Settings live in `main.py` through `HarnessConfig`:

| Option            | Default            | Description                                      |
| ----------------- | ------------------ | ------------------------------------------------ |
| `project_path`    | required           | Directory the agent works in                     |
| `log_directory`   | required           | Where JSONL logs are written                     |
| `max_retries`     | `2`                | Extra attempts after a failed verification       |
| `timeout_seconds` | `120`              | Timeout for each command                         |
| `agent_command`   | `"simulate"`       | Agent to run (`"claude"` in `main.py`)           |
| `test_command`    | `("pytest", "-v")` | Command used to verify the result                |

### Changing the task

Edit the `task` string in `main.py`. Note that the planner and verifier are written for the division-by-zero example, so other tasks need matching changes in `planner.py` and `verifier.py`.

## Logs

Each run creates `logs/harness_<UTC timestamp>.jsonl`. Every line is one event:

```json
{"timestamp": "...", "event": "plan_created", "data": {...}}
```

Events include `task_received`, `context_collected`, `plan_created`, `workflow_cancelled`, `execution_started`, `execution_completed`, `verification_completed`, `retry_scheduled` and `workflow_completed`.

## Running the sample project's tests

```bash
cd sample_project
pytest -v
```

## Resetting the sample project

To rerun the exercise from scratch, restore `sample_project/calculator.py` so `divide` returns `a / b` without the zero check, and remove `test_divide_by_zero` from `sample_project/test_calculator.py`.

## Safety notes

- Human approval is required before the agent runs.
- Commands matching the blocklist are refused.
- `is_path_inside_repository` in `harness/context.py` checks that a path stays inside the target repository.
- The blocklist is a simple substring check, not a sandbox. Run the harness only on code you can afford to modify.
