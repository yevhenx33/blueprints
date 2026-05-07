# Phase-Based Orchestration With Crash Recovery

> A pattern for managing multi-step deployment/bootstrap sequences where each phase is independently re-runnable, failures are recoverable, and concurrent execution is physically prevented.

---

## Problem Statement

Complex deployment sequences (provision infrastructure → deploy contracts → seed data → start services → verify) fail in production. When they fail, the operator needs to:

1. Know which phase failed
2. Re-run from the failed phase without re-executing successful ones
3. Prevent concurrent runs that corrupt state
4. Verify the system is healthy after recovery

Shell scripts grow into unmaintainable walls of `set -e` and `trap` handlers. The Phase-Based pattern replaces this with a structured state machine.

---

## Architecture

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Preflight│───▶│ Teardown │───▶│ Genesis  │───▶│  Deploy  │───▶│  Verify  │
│          │    │          │    │          │    │          │    │          │
│ ─ Tools  │    │ ─ Stop   │    │ ─ Restore│    │ ─ Build  │    │ ─ Health │
│ ─ Env    │    │ ─ Clean  │    │ ─ Seed   │    │ ─ Wire   │    │ ─ Smoke  │
│ ─ Config │    │ ─ Volumes│    │ ─ Snap   │    │ ─ Config │    │ ─ E2E    │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
     │               │               │               │               │
     └───────────────┴───────────────┴───────────────┴───────────────┘
                                     │
                              ┌──────▼──────┐
                              │ State File  │   .sim/state.json
                              │ ─ phase     │   Persists across crashes
                              │ ─ artifacts │
                              │ ─ services  │
                              │ ─ error     │
                              └─────────────┘
```

---

## Core Components

### 1. Mutual Exclusion Lock

```python
import fcntl

def acquire_lock():
    lock_file = Path("/tmp/orchestrator.lock")
    lock = lock_file.open("w")
    try:
        fcntl.flock(lock.fileno(), fcntl.LOCK_EX | fcntl.LOCK_NB)
    except BlockingIOError:
        fatal(f"Another run is active (lock: {lock_file})")
    return lock  # Keep reference alive for duration
```

**Why:** File locks prevent concurrent orchestration runs. `LOCK_NB` (non-blocking) fails immediately if locked rather than waiting — you want to know instantly, not queue.

### 2. Persistent State Machine

```python
STATE_DIR = Path(".orchestrator")
STATE_FILE = STATE_DIR / "state.json"

def state_template():
    return {
        "phase": "unknown",
        "fresh": False,
        "started_at": now_iso(),
        "updated_at": now_iso(),
        "artifacts": {},
        "services": {},
        "error": "",
    }

def write_state(**updates):
    STATE_DIR.mkdir(parents=True, exist_ok=True)
    state = read_state()
    state.update(updates)
    state["updated_at"] = now_iso()
    # Atomic write via rename
    tmp = STATE_FILE.with_suffix(".json.tmp")
    tmp.write_text(json.dumps(state, indent=2) + "\n")
    tmp.replace(STATE_FILE)
```

**Atomic write:** Write to `.tmp` then `rename()`. If the process crashes mid-write, the original state file is untouched.

### 3. Phase Functions

Each phase is an independent function that:
- Reads only what it needs from state/filesystem
- Writes its results to the state file
- Can be re-run safely (idempotent)

```python
def preflight(opts):
    """Verify tools, environment, and configuration."""
    header("Preflight")
    ensure_commands(["docker", "python3", "curl"])
    if not ENV_FILE.exists():
        fatal(f"{ENV_FILE} not found")
    if opts.needs_genesis and not opts.env.get("RPC_URL"):
        fatal("RPC_URL is required for genesis generation")
    ok("Required tools and environment available")
    write_state(phase="preflight", fresh=opts.fresh, error="")

def teardown(*, fresh):
    """Stop all services and optionally clean volumes."""
    header("Teardown")
    compose("down", check=False)
    if fresh:
        run(["docker", "volume", "rm", ...], check=False)
        create_volumes()
    ok("Stack stopped; unrelated services untouched")
    write_state(phase="teardown")

def genesis(opts):
    """Restore genesis from snapshot or generate fresh."""
    header("Genesis")
    if not GENESIS_FILE.exists():
        snapshots = sorted(SNAPSHOT_DIR.glob("*.tar.gz"), reverse=True)
        if not snapshots:
            fatal("No genesis and no snapshots; run with --fresh")
        snapshot = snapshots[0]
        verify_checksum(snapshot)
        extract(snapshot)
        ok(f"Genesis restored from {snapshot.name}")
    else:
        ok(f"Reusing existing genesis ({GENESIS_FILE.stat().st_size / 1e6:.1f} MB)")
    write_state(phase="genesis")

def deploy(opts):
    """Deploy protocol components."""
    header("Deploy")
    run(["python3", "deploy_script.py"], env=deploy_env(opts), timeout=900)
    ok("Deployment completed")
    write_state(phase="deploy")

def verify():
    """Health checks and smoke tests."""
    header("Verify")
    wait_http("http://localhost:8080/healthz", timeout_seconds=60)
    wait_container("database", health="healthy", timeout_seconds=90)
    ok("System healthy")
    write_state(phase="verify", runtime="healthy")
```

### 4. Checksummed Snapshots

```python
def save_snapshot():
    snapshot = SNAPSHOT_DIR / f"genesis-{timestamp()}.tar.gz"
    with tarfile.open(snapshot, "w:gz") as tar:
        tar.add(GENESIS_FILE, arcname="genesis.json")
        tar.add(CONFIG_SNAPSHOT, arcname="config-snapshot.json")

    sha = hashlib.sha256(snapshot.read_bytes()).hexdigest()
    snapshot.with_suffix(".tar.gz.sha256").write_text(f"{sha}  {snapshot.name}\n")

def verify_checksum(snapshot):
    checksum_file = snapshot.with_suffix(snapshot.suffix + ".sha256")
    if checksum_file.exists():
        expected = checksum_file.read_text().split()[0]
        actual = hashlib.sha256(snapshot.read_bytes()).hexdigest()
        if expected != actual:
            fatal(f"Checksum failed for {snapshot.name}")
        ok(f"Checksum verified: {snapshot.name}")
```

### 5. Transient Failure Classification

```python
RETRY_MARKERS = (
    "temporary internal error",
    "please retry",
    "nonce too low",
    "replacement transaction underpriced",
    "connection refused",
)

def retryable_output(output):
    lower = output.lower()
    return any(marker in lower for marker in RETRY_MARKERS)

def run(cmd, *, retries=0, retry_predicate=None, **kwargs):
    for attempt in range(1, retries + 2):
        proc = subprocess.run(cmd, capture_output=True, text=True, **kwargs)
        if proc.returncode == 0:
            return proc
        output = (proc.stdout or "") + "\n" + (proc.stderr or "")
        if attempt <= retries and (retry_predicate or retryable_output)(output):
            sleep = min(2 ** (attempt - 1), 8)  # Exponential backoff, capped
            info(f"Transient failure ({attempt}/{retries+1}), retry in {sleep}s")
            time.sleep(sleep)
            continue
        fatal(f"Command failed: {' '.join(cmd)}\n{output[-1200:]}")
```

### 6. Container Health Polling

```python
def wait_container(service, *, state="running", health="healthy", timeout=90):
    for i in range(1, timeout + 1):
        status = inspect_container(service)
        if status["state"] == state and (health is None or status["health"] == health):
            ok(f"{service} ready")
            return
        if i % 15 == 0:
            info(f"Waiting for {service} (state={status['state']})")
        time.sleep(1)
    # Dump logs before failing
    compose("logs", service, "--tail", "40", check=False)
    fatal(f"{service} did not become ready")
```

### 7. Oracle/Dependency Validation

```python
def validate_upstream_oracle(base_url, max_age_seconds):
    """Verify upstream data source is fresh enough for deployment."""
    payload = http_json(f"{base_url}/api/v1/oracle/rate")
    rate = float(payload.get("rate", 0))
    if rate < 0:
        fatal(f"Oracle returned negative rate: {rate}")
    age = payload.get("age_seconds")
    if age is not None and int(age) > max_age_seconds:
        fatal(f"Oracle sample stale (age={age}s > {max_age_seconds}s)")
    ok(f"Oracle accepted (rate={rate}, age={age}s)")
```

---

## CLI Interface

```python
def main():
    parser = argparse.ArgumentParser()
    sub = parser.add_subparsers(dest="command")

    restart = sub.add_parser("restart", help="Full restart sequence")
    restart.add_argument("--fresh", action="store_true")
    restart.add_argument("--no-build", action="store_true")
    restart.add_argument("--skip-e2e", action="store_true")

    sub.add_parser("status", help="Show current state")
    sub.add_parser("teardown", help="Stop all services")

    args = parser.parse_args()
    opts = build_options(args)

    lock = acquire_lock()
    try:
        if args.command == "restart":
            preflight(opts)
            teardown(fresh=opts.fresh)
            genesis(opts)
            deploy(opts)
            verify()
        elif args.command == "status":
            print(json.dumps(read_state(), indent=2))
        elif args.command == "teardown":
            teardown(fresh=False)
    except OrchestratorError as e:
        write_state(error=str(e))
        fatal(str(e))
```

---

## Invariants

1. **Lock before any state mutation.** No concurrent runs, ever.
2. **State file updated after every phase.** Crash recovery knows where to resume.
3. **Atomic file writes.** Write to `.tmp`, rename to target. Never corrupt the state file.
4. **Phases are independently re-runnable.** Each phase reads its inputs from filesystem/DB, not from in-memory state of a previous phase.
5. **Snapshots are checksummed.** SHA256 verification prevents corrupted restore.
6. **Transient failures are classified by output, not by exit code.** RPC errors, nonce conflicts, and connection resets are retried; logic errors fail fast.
7. **Container logs are dumped before failure.** The operator sees the last 40 lines of the failing service's logs in the error output.

---

## When To Use

✅ **Good fit:**
- Multi-service deployment orchestration (Docker Compose, k8s)
- Blockchain contract deployment with state dependencies
- CI/CD pipelines with expensive intermediate artifacts (genesis snapshots)
- Development environments that need repeatable reset-and-deploy cycles

❌ **Over-engineered for:**
- Single-command deployments (`docker compose up`)
- Stateless applications without genesis/migration steps
- Systems with existing mature orchestration (Terraform, Ansible)
