# Configuration Reference

DakshSCRA runtime defaults are defined in `config/tool.yaml`.

## Example Keys in Active Use

```yaml
state_management:
  enabled: false
  resume_mode: manual
  persist_after_seconds: 300
  persist_interval_seconds: 30
  default_state_file: runtime/scan_state.json
  cleanup_on_success: false

analysis:
  run_by_default: true
  include_frameworks: true
  report_theme: hacker_mode
```

## State Management

- `enabled`: Enables checkpoint persistence
- `resume_mode`: Controls resume behavior policy
- `persist_after_seconds`: Delay before first persistence
- `persist_interval_seconds`: Save interval after persistence starts
- `default_state_file`: Default checkpoint file path
- `cleanup_on_success`: Remove state file on successful completion

## Analysis Settings

- `run_by_default`: Analyzer stage runs automatically when true
- `include_frameworks`: Include framework-level analyzer outputs
- `report_theme`: `hacker_mode`, `professional_mode` or `both`

## Runtime Override Flags

Command line flags can override config defaults for a run.

Examples:

- `--analysis` and `--no-analysis`
- `--state-enable` and `--state-disable`

## Change Control Recommendation

- Keep `config/tool.yaml` under version control
- Update configuration through pull requests
- Validate output paths after changing analysis or state settings

For deeper operational guidance and release notes, see https://dakshlabs.com/#docs.
