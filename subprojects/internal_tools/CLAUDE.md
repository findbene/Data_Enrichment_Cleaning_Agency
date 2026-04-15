# CLAUDE.md — Internal Tools

## Agent Context

When building or modifying internal tooling for this agency, this context applies.

## Build Criteria

Only build a tool if it will be used on every project or at least 3 times per month. One-off tasks stay manual.

Current candidates for automation (priority order):
1. Project initialization (every project)
2. Encoding detection (every project)
3. Column mapping (every project)
4. Pipeline execution (every project)
5. API usage tracking (weekly)
6. Deletion scheduling (every project)

## Architecture Pattern

Each tool follows the same pattern:
- CLI interface via argparse
- Configuration via JSON config file (not hardcoded)
- Logging to `/projects/{client_id}/logs/` or `/tooling/logs/` for global tools
- Never writes to stdout except for human-readable status (never raw data)
- Returns exit code 0 on success, non-zero on error

## File Safety

All operations on client files:

```python
from pathlib import Path
import re

def validate_client_id(client_id: str) -> bool:
    return bool(re.match(r'^[a-zA-Z0-9_]+$', client_id))

def safe_project_path(client_id: str) -> Path:
    if not validate_client_id(client_id):
        raise ValueError(f"Invalid client_id: {client_id}")
    return Path("projects") / client_id
```

## Adding New Tools

1. Write the spec: input, output, side effects
2. Write tests with synthetic data
3. Implement
4. Test passes: `pytest tests/test_{tool_name}.py -v`
5. Add to this README
6. Add to pipeline_runner config if it's a pipeline step

## Dependencies

Keep dependency list minimal. Current approved dependencies:

```
pandas>=2.0
rapidfuzz>=3.0
pydantic>=2.0
requests>=2.31
openpyxl>=3.1
python-dotenv>=1.0
chardet>=5.0
pytest>=7.0
```

Do not add new dependencies without checking if an existing one can do the job.
