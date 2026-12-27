# Headless Shell Execution Patterns (Reference)

> Read this reference only when you need concrete POSIX or Windows PowerShell background dispatch, prompt-file passing, or log/exit-code monitoring commands.

## 1. Safe Multi-Line Prompt Passing

Write each worker's full specification to a temp file outside the repo so shell quoting never breaks:
* **POSIX**: `/tmp/hco-w<id>.prompt`
* **Windows PowerShell**: `$env:TEMP\hco-w<id>.prompt`
* For `vibe`, pass directly via `--prompt-file <path>`; for `opencode`/`kilo`, read into a variable before invoking.

## 2. Background Dispatch with Isolated `.log` & `.exit`

### POSIX (bash / zsh)
```bash
(opencode run -m <provider/model> --auto --archived --format json "$(cat /tmp/hco-w1.prompt)" > /tmp/hco-w1.log 2>&1; echo $? > /tmp/hco-w1.exit) &
W1_PID=$!

# Check liveness + log heartbeat
ps -p "$W1_PID" >/dev/null 2>&1 && tail -n 10 /tmp/hco-w1.log || echo "exited: $(cat /tmp/hco-w1.exit 2>/dev/null)"
```

### Windows PowerShell (No External Console Windows)
Keep execution inside the agent's built-in terminal (never use `start`, `cmd /c start`, `wt`, or `Start-Process` without `-NoNewWindow`):
```powershell
$prompt = Get-Content -Raw "$env:TEMP\hco-w1.prompt"
$job = Start-Job -ScriptBlock {
  param($dir, $model, $p, $log, $exitFile)
  Set-Location $dir
  opencode run -m $model --auto --archived --format json $p *> $log
  $LASTEXITCODE | Out-File -Encoding ascii $exitFile
} -ArgumentList (Get-Location).Path, '<provider/model>', $prompt, "$env:TEMP\hco-w1.log", "$env:TEMP\hco-w1.exit"

# Check job state + log heartbeat
Get-Job -Id $job.Id | Select-Object State; Get-Item "$env:TEMP\hco-w1.log" -ErrorAction SilentlyContinue | Select-Object Length, LastWriteTime; Get-Content "$env:TEMP\hco-w1.log" -Tail 10 -ErrorAction SilentlyContinue
```

## 3. Cleanup After Verification

Remove all `hco-w*.prompt`, `hco-w*.log`, and `hco-w*.exit` files from `/tmp` or `$env:TEMP` once verification completes.
