# LemGendary Ecosystem: Master API Reference Manual

## Category 00 | LemGendary AI Documentation Hub

**Version**: `v16.9.231-STABLE` · **Last audited**: 2026-11-29

---

## Table of Contents

- [1. Executive Overview](#1-executive-overview)
- [2. Environment Manager REST API](#2-environment-manager-rest-api)
  - [2.1 Server Configuration & Startup](#21-server-configuration--startup)
  - [2.2 Interactive OpenAPI Documentation](#22-interactive-openapi-documentation)
  - [2.3 Health & System Discovery Endpoints](#23-health--system-discovery-endpoints)
  - [2.4 Projects & Ecosystem Audit Endpoints](#24-projects--ecosystem-audit-endpoints)
  - [2.5 Orchestration & Lifecycle Action Endpoints](#25-orchestration--lifecycle-action-endpoints)
  - [2.6 WebSocket Real-Time Telemetry](#26-websocket-real-time-telemetry)
  - [2.7 Desktop GUI Aggregation & Multi-Sidecar Ecosystem Endpoints](#27-desktop-gui-aggregation--multi-sidecar-ecosystem-endpoints)
- [3. Desktop GUI Tauri IPC API Contracts](#3-desktop-gui-tauri-ipc-api-contracts)
- [4. Training Suite Sidecar Daemon & Python Engine](#4-training-suite-sidecar-daemon--python-engine)
  - [4.1 Server Architecture & Startup](#41-server-architecture--startup)
  - [4.2 Security & Authentication](#42-security--authentication)
  - [4.3 Endpoint Reference Matrix](#43-endpoint-reference-matrix)
  - [4.4 WebSocket Real-Time Telemetry & Log Streaming](#44-websocket-real-time-telemetry--log-streaming)
  - [4.5 SQLite WAL Job Persistence & Crash Recovery](#45-sqlite-wal-job-persistence--crash-recovery)
  - [4.6 Desktop GUI Dashboard Aggregation Endpoints](#46-desktop-gui-dashboard-aggregation-endpoints)
  - [4.7 Python In-Process Engine & Governance API](#47-python-in-process-engine--governance-api)
- [5. Datasets Compilation & Stream Pipeline API](#5-datasets-compilation--stream-pipeline-api)
  - [5.1 Server Architecture & Discovery](#51-server-architecture--discovery)
  - [5.2 Security & Authentication](#52-security--authentication)
  - [5.3 Endpoint Reference Matrix](#53-endpoint-reference-matrix)
  - [5.4 WebSocket Real-Time Log Streaming](#54-websocket-real-time-log-streaming)
  - [5.5 SQLite Job Persistence & Restart Recovery](#55-sqlite-job-persistence--restart-recovery)
  - [5.6 Desktop GUI Aggregated Endpoints & Presets (Phase 8)](#56-desktop-gui-aggregated-endpoints--presets-phase-8)
  - [5.7 Three Architectural Ingestion & Modernization Pipelines](#57-three-architectural-ingestion--modernization-pipelines)
  - [5.8 Python In-Process Engine & Streaming Pipeline APIs](#58-python-in-process-engine--streaming-pipeline-apis)
- [6. Error Handling, Status Codes & Resilience](#6-error-handling-status-codes--resilience)
- [7. Registry & Configuration Studio Endpoints](#7-registry--configuration-studio-endpoints)
- [8. AI Helper Sidecar API (Port 8300)](#8-ai-helper-sidecar-api-port-8300)
- [Companion Documentation](#companion-documentation)

---

## 1. Executive Overview

The LemGendary Ecosystem exposes clean, typed, deterministic API surfaces for
machine-to-machine integration,
desktop UI orchestration, and automated pipeline execution.
Central to the ecosystem is the authoritative FastAPI daemon running in
`lemgendary-env-manager`, providing both
high-throughput HTTP REST endpoints and bidirectional WebSocket streams.

All REST endpoints follow standard HTTP semantics, return strict JSON payloads
conforming to Pydantic models,
and maintain zero extraneous metadata.

The four local sidecars are Environment Manager (`127.0.0.1:8000`), Dataset
Compiler (`127.0.0.1:8150`), Model Training Suite (`127.0.0.1:8200`), and
lemgendary-ai-helper (`127.0.0.1:8300`, exposing `GET /api/ping` and `GET
/api/health` for
local ONNX GenAI INT8 assistant readiness).

---

## 2. Environment Manager REST API

The Environment Manager server runs locally or inside CI environments to expose
hardware discovery, ecosystem audits,
package synchronization, and multi-gate validations over HTTP.

### 2.1 Server Configuration & Startup

The server is launched via the `lem-env` command or PowerShell management
console:

```bash
# Default binding: http://127.0.0.1:8000
lem-env serve --host 127.0.0.1 --port 8000
```

- **Host Interface**: Default Value: `127.0.0.1`; CLI Flag: `--host`;
  Description: Network IP address to bind HTTP and WebSocket listener
- **TCP Port**: Default Value: `8000`; CLI Flag: `--port`; Description: Local
  listening port for incoming requests

Both defaults come from `ecosystem/ecosystem.json` (`identity.bind_host` and
the port of the `env-manager` service); see `GET /api/ecosystem` in
Section 2.7.

The server's lifecycle is managed via FastAPI's `@asynccontextmanager` lifespan
handler. A background asyncio task drains the WebSocket event queue for the
lifetime of the server and is cancelled cleanly on shutdown.

---

### 2.2 Interactive OpenAPI Documentation

When the server is active, auto-generated interactive OpenAPI specifications are
served at:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc UI: `http://127.0.0.1:8000/redoc`
- Raw OpenAPI JSON: `http://127.0.0.1:8000/openapi.json`

---

### 2.3 Health & System Discovery Endpoints

#### `GET /api/health`

Returns the complete ecosystem health audit. This is the largest response body
in the API, containing bootstrap status, hardware profile, project environments,
version drift entries, manifest coverage, single-manifest inventory, and npm
status.

Query parameters:

- **`include_safety`**: Type: Boolean; Default: `false`; Description: When true,
  runs per-project pip safety dry-runs to classify each outdated package as
  safe-↑ or blocked-⊘. Adds 15–40 seconds of latency per Python project.

Response structure (top-level keys):

```json
{
  "bootstrap": { "python_valid": true, "python_version": "3.12.10" },
  "hardware": { "os_name": "Windows", "primary_backend": "cuda" },
  "projects": [
    {
      "name": "lemgendary-datasets",
      "venv_exists": true,
      "total_required": 36,
      "total_installed": 105,
      "missing_packages": [],
      "is_healthy": true
    }
  ],
  "version_drift": [
    {
      "package_name": "numpy",
      "versions": {
        "lemgendary-datasets": "2.5.3",
        "lemgendary-training-suite": "2.5.3"
      },
      "pins": {
        "lemgendary-datasets": {
          "pin_type": "range",
          "specifier": ">=2.2.6,<2.6"
        }
      },
      "upgrades": {
        "lemgendary-datasets": {
          "current": "2.5.3",
          "latest": null,
          "safe": false
        }
      },
      "has_drift": false,
      "has_pin_mismatch": false,
      "projects_declared": 2
    }
  ],
  "manifest_coverage": [
    {
      "project_name": "lemgendary-datasets",
      "declared_count": 36,
      "installed_count": 105,
      "missing": [],
      "extra": ["setuptools"],
      "platform_skipped": []
    }
  ],
  "single_manifest_packages": [
    {
      "package_name": "mediapipe",
      "project": "lemgendary-datasets",
      "installed_version": "1.0.1",
      "pin_type": "exact",
      "specifier": "==1.0.1"
    }
  ],
  "npm_packages": [],
  "npm_drift": [],
  "overall_healthy": true
}
```

#### `GET /api/drift`

Compact alternative to `/api/health` that returns only the drift-related data.
Useful for GUI dashboards that only need the matrix view.

Query parameters:

- **`include_safety`**: Type: Boolean; Default: `false`; Description: Same
  semantics as `/api/health?include_safety`.

Response structure:

```json
{
  "python": [],
  "coverage": [],
  "single_manifest": [],
  "npm": [],
  "include_safety": false
}
```

`python` entries are drift rows (packages declared in two or more manifests).
`coverage` entries reconcile each manifest's declared set against its installed
set. `single_manifest` lists packages declared in exactly one manifest. `npm`
entries track version drift across npm workspaces.

#### `GET /api/hardware`

Returns the parsed hardware and accelerator profile: OS, CPU topology, RAM, GPU
devices, primary backend, recommended PyTorch index, and MetaTrader 5 info.

Example response:

```json
{
  "os_name": "Windows",
  "os_release": "11",
  "architecture": "AMD64",
  "cpu_count_logical": 16,
  "cpu_count_physical": 8,
  "total_ram_mb": 32768,
  "primary_backend": "cuda",
  "recommended_torch_index": "https://download.pytorch.org/whl/cu121",
  "accelerators": [
    {
      "name": "NVIDIA GeForce GTX 1650",
      "backend": "cuda",
      "total_memory_mb": 4096,
      "index": 0,
      "driver_version": "552.22"
    }
  ],
  "metatrader5": {
    "installed": true,
    "version": "5.0.0.6182",
    "install_path": "%ProgramFiles%\\MetaTrader 5"
  }
}
```

The `metatrader5.version` field is populated from `terminal64.exe`'s
`FileVersion` metadata via PowerShell's `VersionInfo` property. This is
authoritative even when winget has no record of the MT5 installation.

#### `GET /api/projects`

Enumerates all discovered ecosystem repositories with their virtual environment
status, installed package count, and health indicators.

```json
[
  {
    "name": "lemgendary-env-manager",
    "project_dir": "./lemgendary-env-manager",
    "venv_dir": "./lemgendary-env-manager\\.venv",
    "python_path": "./lemgendary-env-manager\\.venv\\Scripts\\python.exe",
    "is_valid": true,
    "python_version": "Python 3.12.10",
    "installed_packages_count": 45,
    "is_node_project": false,
    "node_modules_present": false
  }
]
```

#### `GET /api/npm`

Returns Node.js workspace status and the npm package dependency matrix for every
workspace containing `package.json`.

---

### 2.4 Projects & Ecosystem Audit Endpoints

#### `GET /api/pipeline/status`

Returns the execution state of the background pipeline orchestrator together
with the last 50 telemetry events.

```json
{
  "is_running": false,
  "last_status": "success",
  "last_run_timestamp": "2026-09-15T00:15:00Z",
  "recent_events": []
}
```

#### `GET /api/manifests`

Lists every centralized requirements manifest with its raw contents.

```json
{
  "manifests": {
    "requirements-datasets.txt": "torch==2.15.0\ntorchvision==0.29.2",
    "requirements-training.txt": "torch==2.15.0\ntorchvision==0.29.2\ntorchaudio==2.11.1",
    "requirements-env-manager.txt": "typer==0.27.2\nrich==15.0.0"
  }
}
```

---

### 2.5 Orchestration & Lifecycle Action Endpoints

#### `POST /api/pipeline/run`

Triggers the Smart Clean Install Pipeline asynchronously. Telemetry events
stream across WebSocket connections.

Request body:

```json
{
  "target_project": null
}
```

Response:

```json
{
  "status": "accepted",
  "message": "Pipeline initiated."
}
```

If a pipeline is already running, returns:

```json
{
  "status": "error",
  "message": "Pipeline is already running."
}
```

#### `POST /api/update`

Triggers safe bottom-up package upgrades across all projects and auto-syncs
manifests.

Request body:

```json
{
  "project": null,
  "dry_run": false
}
```

When `dry_run=true`, returns the plan without applying:

```json
{
  "status": "dry_run",
  "plan": {
    "total_outdated": 34,
    "total_safe": 24,
    "total_blocked": 10,
    "cuda_detected": true,
    "cuda_index_url": "https://download.pytorch.org/whl/cu121",
    "projects": []
  }
}
```

When `dry_run=false`, applies the plan and returns the collected events:

```json
{
  "status": "success",
  "events": [
    {
      "project": "lemgendary-datasets",
      "package": "pandas-ta-classic",
      "old_version": "0.6.52",
      "new_version": "0.8.32",
      "status": "upgraded",
      "message": "Upgraded 0.6.52 -> 0.8.32."
    }
  ]
}
```

Event status values:

- `upgraded`: package was successfully upgraded.
- `blocked`: upgrade blocked by reverse dependency; `message` contains the
  reason.
- `verified`: environment verified as healthy without a version change
  (`pip check`, `torch-cuda-verify`, or torch-family no-op).
- `failed`: batch or rollback failure.
- `skipped`: nothing to do.

#### `POST /api/validate`

Executes the multi-gate validation suite across all projects or a single
project.

The validation pipeline encompasses all quality gates from
`env_manager/validation/registry.py`:

- **Syntax & Compilation**: Python bytecode (`py_compile`), TypeScript types
  (`tsc --noEmit`), JSON RFC 8259 validation, and YAML schema checking
  (`yamllint`).
- **Code & Content Hygiene**: Zero-emoji enforcement across all text files and
  markup, forbidden suppression scanning (`@ts-*`, `eslint-disable`,
  `warnings.filterwarnings`, empty exceptions), absolute path elimination, and
  ecosystem SSOT verification.
- **Linters**: ESLint, Pylint, and `markdownlint` ($\le 80$ characters).
- **Web & Documentation Hub Compliance (`lemgendary-docs`)**:
  - `html-validate` & W3C HTML5 zero-error conformance.
  - WCAG 2.2 Level AA & AAA compliance via `pa11y` and AST validation: valid
    `<html lang>`, descriptive unique `<title>`, keyboard skip links, semantic
    `<main>` and `<nav>` landmarks, and enhanced focus appearance.
  - SEO metadata: `<meta name="description">`, `<link rel="canonical">`,
    and Open Graph properties on all publications.
  - LaTeX mathematical integrity: syntax validation, bracket balance, MathJax v3
    configuration, and zero plain HTML entity substitutions.
  - Table of Contents integrity: complete H1–H4 coverage and fully resolving
    anchor links between `.md` and `.html` companions.
  - Asset integrity: zero broken local paths across all 141 diagram and
    image assets.
  - Manifest synchronization: bijective agreement across `documents.json`,
    `canonical_capabilities.json`, and `canonical_capabilities.yaml`.

> [!IMPORTANT]
> **Pre-Commit & Validation Failure Guarantee**: Any validation execution and
> subsequent Git commit will fail and be rejected if any affected project
> does not have its changelog updated under a release section in `README.md`,
> or if any staged line exceeds the length limit (maximum 80 characters for
> Markdown, 100 characters for Python).

Request body:

```json
{
  "project": null
}
```

Response:

```json
{
  "status": "success",
  "all_passed": true,
  "projects": {
    "lemgendary-datasets": {
      "project_name": "lemgendary-datasets",
      "compiled_files_count": 24,
      "compile_errors": [],
      "emoji_violations": [],
      "yaml_errors": [],
      "json_errors": [],
      "lint_errors": [],
      "html_errors": [],
      "wcag_violations": [],
      "domain_errors": [],
      "passed": true
    }
  }
}
```

#### `POST /api/clean`

Purges temporary build residues, bytecode caches (`__pycache__`, `*.pyc`), and
staging artifacts across all projects or a specified project.

Request body:

```json
{
  "project": null
}
```

Response:

```json
{
  "status": "success",
  "cleaned_count": 142,
  "reclaimed_bytes": 52428800,
  "reclaimed_mb": 50.0
}
```

#### `POST /api/hooks/install`

Installs or repairs standardized pre-commit hooks across all ecosystem projects
or a specified target project. The hooks execute the instant line length guard
followed by `lem-env validate` to prevent invalid commits. Any commit will fail
and be blocked if any project lacks an updated `README.md` changelog or violates
line length limits.

Request body:

```json
{
  "project": null
}
```

Response:

```json
{
  "status": "success",
  "all_ok": true,
  "results": [
    {
      "project": "lemgendary-datasets",
      "success": true,
      "message": "Pre-commit hook installed successfully."
    },
    {
      "project": "lemgendary-training-suite",
      "success": true,
      "message": "Pre-commit hook installed successfully."
    }
  ]
}
```

#### `POST /api/manifests/sync`

One-way copy of centralized manifests to project directories. Returns
per-project sync status.

```json
{
  "status": "success",
  "results": {
    "lemgendary-training-suite": {
      "success": true,
      "message": "Synchronized sanitized requirements-training.txt to ./lemgendary-training-suite\\requirements.txt."
    },
    "lemgendary-datasets": {
      "success": true,
      "message": "Synchronized sanitized requirements-datasets.txt to ./lemgendary-datasets\\requirements.txt."
    }
  }
}
```

#### `GET /api/manifests/registry`

Enumerates all manageable ecosystem manifests across all repositories, including
file existence, size in bytes, and resolved disk paths.

Response:

```json
{
  "manifests": [
    {
      "name": "unified_data.yaml",
      "project": "lemgendary-datasets",
      "format": "yaml",
      "description": "Authoritative dataset and source repository registry.",
      "exists": true,
      "size_bytes": 10240,
      "path": "./lemgendary-datasets\\unified_data.yaml"
    },
    {
      "name": "unified_models_v2.yaml",
      "project": "lemgendary-training-suite",
      "format": "yaml",
      "description": "Neural architecture registry and training hyperparameters.",
      "exists": true,
      "size_bytes": 16384,
      "path": "./lemgendary-training-suite\\unified_models_v2.yaml"
    }
  ]
}
```

#### `GET /api/manifests/read`

Retrieves the raw text content, format, and resolved path of a designated
registered manifest.

Query Parameters:

- `name` (string, required): Registered manifest name (e.g.,
  `unified_models_v2.yaml`, `runtime_env.yaml`, `config.yaml`).

Response:

```json
{
  "name": "unified_models_v2.yaml",
  "format": "yaml",
  "path": "./lemgendary-training-suite\\unified_models_v2.yaml",
  "content": "version: '2.0.0'\nmodels:\n  ..."
}
```

#### `POST /api/manifests/validate`

Performs strict syntax and structure validation on arbitrary manifest content
prior to disk persistence. Supports YAML, JSON, and text formats.

Request body:

```json
{
  "name": "unified_models_v2.yaml",
  "content": "version: '2.0.0'\n..."
}
```

Response:

```json
{
  "valid": true,
  "error": null
}
```

#### `POST /api/manifests/save`

Safely writes updated manifest content to disk with automatic pre-validation and
generation of a `.bak` backup file before atomic replacement.

Request body:

```json
{
  "name": "unified_models_v2.yaml",
  "content": "version: '2.0.0'\n..."
}
```

Response:

```json
{
  "status": "success",
  "name": "unified_models_v2.yaml",
  "bytes_written": 16420
}
```

#### `GET /api/secrets`

Retrieves all stored ecosystem secrets from `.secrets.yaml` (the Single Source
of Truth). Values are masked before transmission.

Response:

```json
{
  "status": "success",
  "secrets": [
    {
      "id": "kaggle-primary",
      "service": "kaggle",
      "label": "Kaggle API Token",
      "username": "lemtreursi",
      "secret_value": "9f8e7d...",
      "server": null,
      "is_default": true
    }
  ]
}
```

#### `POST /api/secrets`

Atomically writes the ecosystem secrets registry to `.secrets.yaml` as the
Single Source of Truth and synchronizes the active Kaggle credentials to the
user's `~/.kaggle/kaggle.json` CLI configuration.

Request body:

```json
{
  "secrets": [
    {
      "id": "kaggle-primary",
      "service": "kaggle",
      "label": "Kaggle API Token",
      "username": "lemtreursi",
      "secret_value": "9f8e7d...",
      "server": null,
      "is_default": true
    }
  ]
}
```

Response:

```json
{
  "status": "success",
  "count": 1,
  "message": "Secrets securely persisted and propagated across repositories."
}
```

#### `GET /api/docs/status`

Reports availability of the local offline documentation hub mounted at
`/documentation-hub` and provides the canonical GitHub Pages URL.

Response:

```json
{
  "offline_available": true,
  "local_url": "http://127.0.0.1:8000/documentation-hub/index.html",
  "online_url": "https://lemgenda.github.io/ai-training-whitepapers/index.html"
}
```

#### `POST /api/clean` - Purge Caches

Purges orphaned bytecode caches and temporary build artifacts.

Request body:

```json
{
  "project": null
}
```

Response:

```json
{
  "status": "success",
  "cleaned_count": 42,
  "reclaimed_bytes": 1258291,
  "reclaimed_mb": 1.2
}
```

#### `POST /api/docs/audit` - Documentation Audit Execution

Executes the documentation audit across `lemgendary-docs` verifying manifest
pairing, line length governance, heading parity, and media links.

Request body:

```json
{
  "root": "lemgendary-docs"
}
```

Response:

```json
{
  "status": "success",
  "passed": true,
  "findings_count": 0,
  "findings": []
}
```

#### `POST /api/charts/generate` - SOTA Target Chart Generation

Batch generates or rebuilds training curve charts with SOTA thresholds.

Request body:

```json
{
  "model": "nima_aesthetic_efficientnet",
  "output_dir": "lemgendary-docs/assets"
}
```

Response:

```json
{
  "status": "success",
  "generated_charts": [
    "lemgendary-docs/assets/nima_aesthetic_efficientnet_training.png"
  ]
}
```

#### `POST /api/capture/screenshot` - Window Screenshot Dispatch

Captures full-fidelity application screenshots using Win32 render flags.

Request body:

```json
{
  "window_title": "LemGendary AI Studio GUI",
  "output_path": "lemgendary-docs/assets/gui/gui_shell.png"
}
```

Response:

```json
{
  "status": "success",
  "output_path": "lemgendary-docs/assets/gui/gui_shell.png"
}
```

#### `POST /api/capture/video` - Window Video Recording Dispatch

Records interaction sessions for bug diagnostics.

Request body:

```json
{
  "window_title": "LemGendary AI Studio GUI",
  "output_path": "lemgendary-docs/assets/gui/session.mp4",
  "duration_seconds": 10
}
```

Response:

```json
{
  "status": "success",
  "output_path": "lemgendary-docs/assets/gui/session.mp4"
}
```

---

### 2.6 WebSocket Real-Time Telemetry

Real-time logging, telemetry, and pipeline progression are streamed to connected
clients over a persistent WebSocket connection:

```bash
ws://127.0.0.1:8000/ws/log
ws://127.0.0.1:8000/ws/logs
```

Both paths are aliases for the same handler. On connect, the client receives the
last 20 buffered events, then continues to receive new events as they are
emitted by the pipeline.

Telemetry Event Schema (`PipelineEvent`):

```json
{
  "timestamp": "2026-09-15T00:15:02.123456Z",
  "step_number": 3,
  "total_steps": 7,
  "step_name": "Virtual Environments",
  "status": "info",
  "message": "Creating fresh virtual environment for lemgendary-datasets...",
  "data": {
    "project": "lemgendary-datasets",
    "venv_path": "./lemgendary-datasets\\.venv"
  }
}
```

Event Status Values:

- `info`: Informational milestone during pipeline processing.
- `success`: Step completed cleanly without warnings.
- `warning`: Step completed with non-fatal advisory notice.
- `error`: Fatal error encountered in step execution.

`step_number`, `total_steps` and `step_name` come from `pipeline_steps` in
`ecosystem/ecosystem.json`.

Thread-safe dispatch is guaranteed via `asyncio.run_coroutine_threadsafe()`,
which allows the background pipeline thread to broadcast events on the server's
running event loop without blocking.

---

### 2.7 Desktop GUI Aggregation & Multi-Sidecar Ecosystem Endpoints

The Environment Manager provides specialized endpoints for high-velocity
hydration in `lemgendary-ai-studio-gui`:

#### `GET /api/gui/state` (Environment Manager)

Returns a consolidated snapshot containing service identity, hardware profile
(`probe_hardware()`), discovered projects summary (`discover_projects()`), and
pipeline execution status (`orchestrator.is_running`) in a single non-blocking
payload.

Example response:

```json
{
  "service": {
    "name": "lemgendary-env-manager",
    "version": "16.9.60",
    "port": 8000,
    "status": "online"
  },
  "hardware": {
    "os_name": "Windows",
    "primary_backend": "cuda"
  },
  "projects": [],
  "pipeline": {
    "is_running": false,
    "last_status": "success",
    "last_run_timestamp": "2026-09-17T20:00:00Z"
  }
}
```

#### `GET /api/ecosystem`

Returns the ecosystem registry `ecosystem/ecosystem.json` as a typed
`Ecosystem` response (since v16.9.49): `schema_version`, `identity`
(`docs_url`, `kaggle_owner`, `bind_host`), `services[]` (id, aliases,
project, port, health, liveness and WebSocket paths, app import, log
folder), `projects[]` (folder, display name, kind, managed, validated,
upgrade order, git hook, manifests, legacy folders) and `pipeline_steps[]`
(number, id, name, short and long description). Other clients read the
ports, project folders, pipeline step names and Kaggle owner from this
response or from the file instead of hard-coding them.

#### `GET /api/gui/ecosystem`

Monitors health and connectivity across local ecosystem sidecars by actively
probing the health path of every service in `ecosystem.json`
(`http://127.0.0.1:8150/api/health` and
`http://127.0.0.1:8200/api/health`) with a non-blocking timeout. Powers the
desktop GUI top-bar status indicator and service mesh dashboard tiles:

```json
{
  "env_manager": {
    "service": "lemgendary-env-manager",
    "port": 8000,
    "status": "online",
    "reachable": true
  },
  "dataset_compiler": {
    "service": "lemgendary-datasets",
    "port": 8150,
    "status": "online",
    "reachable": true,
    "data": {
      "status": "ok",
      "service": "LemGendary Dataset Compiler API"
    }
  },
  "training_suite": {
    "service": "lemgendary-training-suite",
    "port": 8200,
    "status": "online",
    "reachable": true,
    "data": {
      "status": "ok",
      "service": "lemgendary-training-suite"
    }
  }
}
```

#### `POST /api/services/{service_id}/start`

Spawns the background daemon process for the designated sidecar service
(`dataset-compiler`, `training-suite`, or `env-manager`). Automatically resolves
the target virtual environment Python executable, executing completely headless
without creating console or terminal windows (`pythonw.exe` and
`CREATE_NO_WINDOW` on Windows; `start_new_session=True` on Linux/macOS).
Redirects standard streams (`stdin=subprocess.DEVNULL`, `stdout`/`stderr` to
diagnostic log files) and polls the service health endpoint with an extended
20-second timeout to accommodate PyTorch and CUDA runtime initialization.
Includes `is_port_in_use()` collision protection to prevent duplicate process
spawning.

Path Parameters:

- `service_id` (string, required): Canonical identifier or recognized alias
  (`dataset-compiler`, `training-suite`, `env-manager`).

Example response:

```json
{
  "status": "started",
  "message": "LemGendary Dataset Compiler Suite started successfully on port 8150.",
  "port": 8150,
  "pid": 26024
}
```

#### `POST /api/services/{service_id}/stop`

Gracefully terminates the specified sidecar daemon process by reading its
recorded PID file or querying the active socket connection on the assigned port.

Example response:

```json
{
  "status": "stopped",
  "message": "LemGendary Dataset Compiler Suite on port 8150 stopped.",
  "port": 8150
}
```

#### `POST /api/services/start-all`

Orchestrates sequential startup across all offline ecosystem sidecars
(`dataset-compiler` and `training-suite`).

Example response:

```json
{
  "results": {
    "dataset-compiler": {
      "status": "already_running",
      "message":
"LemGendary Dataset Compiler Suite is already online and healthy on port 8150.",
      "port": 8150
    },
    "training-suite": {
      "status": "started",
      "message": "LemGendary Model Training Suite started successfully on port 8200.",
      "port": 8200,
      "pid": 18612
    }
  }
}
```

#### `POST /api/services/stop-all`

Terminates all running sidecars across the ecosystem. By default, it targets
all non-self services (`dataset-compiler` and `training-suite`), leaving the
Environment Manager online to continue serving API calls; passing query
parameter `include_self=true` terminates the entire mesh including the
Environment Manager daemon itself.

Query parameters:

- `include_self` (boolean, optional, default: `false`): When `true`, stops the
  Environment Manager service in addition to all other sidecars.

Example response:

```json
{
  "results": {
    "dataset-compiler": {
      "status": "stopped",
      "message": "LemGendary Dataset Compiler Suite on port 8150 stopped.",
      "port": 8150
    },
    "training-suite": {
      "status": "stopped",
      "message": "LemGendary Model Training Suite on port 8200 stopped.",
      "port": 8200
    }
  }
}
```

---

## 3. Desktop GUI Tauri IPC API Contracts

The desktop frontend `lemgendary-ai-studio-gui` communicates with the native
Rust backend via Tauri v2 IPC invocations.

- **`run_system_probe`**: Arguments: None; Return Type: `SystemProbeResult`;
  Purpose: Triggers hardware discovery from native desktop thread
- **`get_ecosystem_status`**: Arguments: None; Return Type: `EcosystemReport`;
  Purpose: Queries active environment manager daemon for health metrics
- **`spawn_service`**: Arguments: `service_id: String`; Return Type:
  `ServiceOperationResult`; Purpose: Spawns a background sidecar process
- **`spawn_all_services`**: Arguments: None; Return Type: `()`; Purpose: Spawns
  all registered background sidecars
- **`stop_service`**: Arguments: `service_id: String`; Return Type:
  `ServiceOperationResult`; Purpose: Terminates a specific sidecar by port
- **`stop_all_services`**: Arguments: None; Return Type:
  `HashMap<String, ServiceOperationResult>`; Purpose: Terminates all listening
  sidecar processes on ports 8000, 8150, and 8200
- **`trigger_clean_install`**: Arguments: `project: Option<String>`; Return
  Type: `PipelineLaunchResult`; Purpose: Starts environment provisioning
  pipeline
- **`execute_validation`**: Arguments: `project: Option<String>`; Return Type:
  `ValidationResult`; Purpose: Runs multi-gate verification suite
- **`connect_telemetry_stream`**: Arguments: None; Return Type:
  `WebSocketHandle`; Purpose: Subscribes frontend to `/ws/log` channel

---

## 4. Training Suite Sidecar Daemon & Python Engine

The `lemgendary-training-suite` repository provides both a background FastAPI
sidecar service on `127.0.0.1:8200` and high-performance Python engine classes
for in-process training, SOTA validation, and WebGPU optimization.

### 4.1 Server Architecture & Startup

The sidecar service daemon coordinates background training pipelines,
asynchronous job execution, real-time log streaming, and model compilation. It
is launched via the `lemtrain` CLI:

```bash
# Launch server daemon as a background service on port 8200
python cli.py server start --daemon --host 127.0.0.1 --port 8200

# Inspect server status, port, and PID
python cli.py server status

# Export OpenAPI 3.1 schema specification
python cli.py server openapi --output openapi.json

# Gracefully terminate daemon
python cli.py server stop
```

| Parameter | Default | Description |
| :--- | :--- | :--- |
| Bind Host | `127.0.0.1` | Local loopback interface |
| Bind Port | `8200` | Dedicated training suite sidecar port |
| Interactive Docs | `/docs` | OpenAPI Swagger UI |
| Schema Spec | `/openapi.json` | OpenAPI 3.1.0 JSON specification |

### 4.2 Security & Authentication

Operational endpoints under `/api` requiring modification or system access
enforce token authentication:

- Provide the token via HTTP header `X-LemTrain-Token: <token>` or
  `Authorization: Bearer <token>`.
- Token resolution: checked from the `LEMTRAIN_API_TOKEN` environment variable,
  or read from `.lemtrain_server/token`.
- Unauthenticated requests to protected endpoints return `401 Unauthorized`.
  Diagnostic endpoints (`/api/health`, `/docs`, `/openapi.json`, `/redoc`) and
  WebSocket streams (`/api/ws/*`) are open for non-blocking monitoring.

### 4.3 Endpoint Reference Matrix

- **`GET`**: Endpoint: `/api/health`; Auth: None; Description: Basic liveness,
  uptime, accelerator device, and version v16.9.16-STABLE (illustrative example
  payload)
- **`GET`**: Endpoint: `/api/config`; Auth: Required; Description: Active
  configuration parameters and loaded training configurations
- **`GET`**: Endpoint: `/api/presets`; Auth: Required; Description: Canonical
  training presets list and hyperparameter definitions
- **`GET`**: Endpoint: `/api/presets/{name}`; Auth: Required; Description:
  Detailed hyperparameter parameters for a specific preset
- **`GET`**: Endpoint: `/api/jobs`; Auth: Required; Description: List background
  jobs with pagination and status filtering
- **`POST`**: Endpoint: `/api/jobs`; Auth: Required; Description: Submit
  asynchronous background job (train, eval, export, audit, sync)
- **`GET`**: Endpoint: `/api/jobs/{id}`; Auth: Required; Description: Query job
  state, progress metrics, exit code, and timestamps
- **`GET`**: Endpoint: `/api/jobs/{id}/logs`; Auth: Required; Description:
  Retrieve execution log text slice or tail lines for a job
- **`POST`**: Endpoint: `/api/jobs/{id}/cancel`; Auth: Required; Description:
  Gracefully cancel a running background job
- **`GET`**: Endpoint: `/api/models`; Auth: Required; Description: Enumerate
  registered neural architectures and target domains
- **`GET`**: Endpoint: `/api/models/{name}`; Auth: Required; Description:
  Retrieve model specifications and default hyperparameters
- **`GET`**: Endpoint: `/api/models/{name}/audit`; Auth: Required; Description:
  Detailed model audit: parameter counts, layer topology, memory
- **`POST`**: Endpoint: `/api/training/train`; Auth: Required; Description:
  In-process training initiation with hardware discovery (`clean` and
  `override_frozen` select the resume behaviour)
- **`POST`**: Endpoint: `/api/training/evaluate`; Auth: Required; Description:
  In-process checkpoint evaluation under torch.no_grad()
- **`POST`**: Endpoint: `/api/training/export`; Auth: Required; Description:
  In-process multi-format model compilation and export
- **`POST`**: Endpoint: `/api/models/{model_key}/docs/generate`; Auth:
  Required; Description: Regenerate model card README and Kaggle
  model-metadata.json
- **`POST`**: Endpoint: `/api/models/{model_key}/export/stage`; Auth:
  Required; Description: Stage exported model binaries into canonical isolated
  Kaggle variation subdirectories
- **`GET`**: Endpoint: `/api/models/{model_key}/variations/validate`;
  Auth: Required; Description: Validate strict binary isolation across all
  Kaggle variation directories
- **`POST`**: Endpoint: `/api/models/{model_key}/verify`; Auth: Required;
  Description: Execute complete multi-pillar verification contract on model
- **`POST`**: Endpoint: `/api/models/{model_key}/soup`; Auth: Required;
  Description: Blend specialized vault checkpoints using Pareto Model Soup
- **`GET`**: Endpoint: `/api/training/kaggle/status`; Auth: Required;
  Description: Real authenticated Kaggle call: `authenticated`, `username`,
  `token_configured`, `auth_method`, `http_status`, `error`
- **`GET`**: Endpoint: `/api/training/kaggle/kernels`; Auth: Required;
  Description: Recent kernels of the configured account with their status
- **`GET`**: Endpoint: `/api/training/kaggle/accelerators`; Auth: Required;
  Description: Ecosystem accelerators (`id`, `label`, `kind`,
  `machine_shape`) and the `default` id
- **`POST`**: Endpoint: `/api/training/kaggle/train`; Auth: Required;
  Description: Push the model's kernel bundle and watch the session
  (accelerator, clone refs, session window, override, auto-resume)
- **`POST`**: Endpoint: `/api/training/kaggle/monitor`; Auth: Required;
  Description: Attach a watch job to a running kernel
- **`POST`**: Endpoint: `/api/training/kaggle/pull`; Auth: Required;
  Description: Pull Hub variations and merge them into the model folder
- **`POST`**: Endpoint: `/api/training/kaggle/push`; Auth: Required;
  Description: Enqueue staging and pushing all 4 variations of one model
- **`POST`**: Endpoint: `/api/training/kaggle/push-model`; Auth: Required;
  Description: Publish validated isolated model variation(s) to Kaggle Models
  Hub
- **`POST`**: Endpoint: `/api/training/kaggle/push-all`; Auth: Required;
  Description: Enqueue fleet synchronization staging and pushing all registered
  models to Kaggle Models Hub
- **`POST`**: Endpoint: `/api/training/llm/train`; Auth: Required; Description:
  Enqueue background QLoRA instruction tuning job for assistant LLM
- **`POST`**: Endpoint: `/api/training/llm/export`; Auth: Required; Description:
  Enqueue background tri-format export job for an LLM (adapter, merged
  safetensors, GGUF/ONNX)
- **`POST`**: Endpoint: `/api/training/unit-test-all`; Auth: Required;
  Description: Queue 1-epoch diagnostic smoke test across all 23 registered
  models
- **`POST`**: Endpoint: `/api/training/unit-test-run`; Auth: Required;
  Description: Execute in-process unit test suite across tests/unit matching
  pattern
- **`GET`**: Endpoint: `/api/notebooks/models`; Auth: Required; Description:
  Enumerate registered architectures available for notebook generation
- **`POST`**: Endpoint: `/api/notebooks/generate`; Auth: Required; Description:
  Generate Jupyter training, inference, or usage notebooks for a model
- **`POST`**: Endpoint: `/api/notebooks/refresh-all`; Auth: Required;
  Description: Batch regenerate and synchronize notebooks across all registered
  models
- **`POST`**: Endpoint: `/api/notebooks/generate-all`; Auth: Required;
  Description: Alias for refresh-all; batch regenerate all notebooks
- **`GET`**: Endpoint: `/api/datasets`; Auth: Required; Description: Discover
  available compiled datasets and dataset manifolds
- **`GET`**: Endpoint: `/api/env/telemetry`; Auth: Required; Description: System
  hardware telemetry: CPU, RAM, GPU, VRAM headroom, disk
- **`GET`**: Endpoint: `/api/gui/state`; Auth: Required; Description:
  Consolidated GUI snapshot: daemon, hardware, active jobs, models
- **`GET`**: Endpoint: `/api/gui/models/with-stats`; Auth: Required;
  Description: Model cards hydrated with checkpoint and export disk stats
- **`POST`**: Endpoint: `/api/gui/quick-train`; Auth: Required; Description:
  High-velocity one-click preset training dispatch

#### Diagnostic & Unit Test Fleet Endpoints

##### `POST /api/training/unit-test-all`

Submits an asynchronous background job executing a 1-epoch diagnostic smoke test
across all 22 registered neural architectures via `tools/train_all.py`.

Request body:

```json
{
  "epochs": 1
}
```

Response:

```json
{
  "job_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "status": "pending",
  "message": "Enqueued 1-epoch diagnostic run for all models."
}
```

##### `POST /api/training/unit-test-run`

Executes in-process unit tests in `tests/unit` matching the specified file glob
pattern (default: `test_*.py`) using Python's standard `unittest` test discovery
engine, returning structured telemetry.

Request body:

```json
{
  "pattern": "test_*.py"
}
```

Response:

```json
{
  "status": "success",
  "tests_run": 164,
  "failures_count": 0,
  "errors_count": 0,
  "failures": [],
  "errors": []
}
```

#### Notebook Synthesis Endpoints

##### `GET /api/notebooks/models`

Returns the list of model architecture keys available for notebook synthesis.

Response:

```json
[
  "codeformer",
  "ffanet_indoor",
  "ffanet_outdoor",
  "film_restorer",
  "forex_predictor",
  "mirnet_exposure"
]
```

##### `POST /api/notebooks/generate`

Generates execution or usage guide notebooks for a specific model architecture
and platform.

Request body:

```json
{
  "model_key": "forex_predictor",
  "platform": "all",
  "kinds": ["training"],
  "output_dir": null
}
```

Response:

```json
{
  "success": true,
  "model_key": "forex_predictor",
  "platform": "all",
  "generated": {
    "kaggle_training": "./LemGendaryModels\\forex_predictor\\forex_predictor_training.ipynb",
    "colab_training": "./LemGendaryModels\\forex_predictor\\forex_predictor_colab_training.ipynb"
  }
}
```

##### `POST /api/notebooks/refresh-all`

Batch regenerates and synchronizes notebooks across all 22 registered models.

Request body:

```json
{
  "platform": "all",
  "kinds": null,
  "output_dir": null
}
```

Response:

```json
{
  "success": true,
  "platform": "all",
  "total_models": 22,
  "total_files": 110,
  "results": { ... }
}
```

#### Kaggle Models Hub & Variation Isolation Endpoints

##### `POST /api/models/{model_key}/docs/generate`

Regenerates the model card (`README.md`) with live SOTA targets and Kaggle
Models manifest (`model-metadata.json`) directly into
`LemGendaryModels/<model_key>/`.

Response:

```json
{
  "status": "success",
  "model_key": "yolov8n",
  "readme_path": "./LemGendaryModels\\yolov8n\\README.md",
  "metadata_path": "./LemGendaryModels\\yolov8n\\model-metadata.json",
  "message": "Documentation and Kaggle metadata regenerated for yolov8n"
}
```

##### `POST /api/models/{model_key}/export/stage`

Stages exported model binaries into canonical isolated Kaggle variation
subdirectories (`dist/kaggle/pytorch/`, `dist/kaggle/onnx_fp32/`,
`dist/kaggle/onnx_fp16/`).

Response:

```json
{
  "status": "success",
  "model_key": "yolov8n",
  "staged_files": {
    "pytorch": "./LemGendaryModels\\yolov8n\\dist\\kaggle\\pytorch\\yolov8n.pt",
    "onnx_fp32": "./LemGendaryModels\\yolov8n\\dist\\kaggle\\onnx_fp32\\yolov8n_FP32.onnx",
    "onnx_fp16": "./LemGendaryModels\\yolov8n\\dist\\kaggle\\onnx_fp16\\yolov8n.onnx"
  },
  "is_valid": true,
  "errors": [],
  "message": "Staged variations for yolov8n"
}
```

##### `GET /api/models/{model_key}/variations/validate`

Validates strict binary isolation across all Kaggle variation directories for
the specified model key, verifying zero cross-contamination.

Response:

```json
{
  "model_key": "yolov8n",
  "is_valid": true,
  "variations": {
    "pytorch": { "variation": "pytorch", "is_valid": true, "errors": [] },
    "onnx_fp32": { "variation": "onnx_fp32", "is_valid": true, "errors": [] },
    "onnx_fp16": { "variation": "onnx_fp16", "is_valid": true, "errors": [] }
  },
  "summary": "Validation Report for yolov8n: 3 valid, 0 invalid"
}
```

##### `POST /api/models/{model_key}/verify`

Executes the comprehensive 5-pillar verification contract (loadability, forward
determinism, metric thresholds, export equivalence, and schema conformance)
returning a machine-readable report:

Parameters:

- `checkpoint` (optional query string): Path to specific checkpoint file.

Response:

```json
{
  "model_key": "nafnet_denoising",
  "family": "vision",
  "overall_passed": true,
  "checkpoint_path": "checkpoints/nafnet_denoising/best.pth",
  "stages": {
    "loadability": {
      "stage": "loadability",
      "passed": true,
      "details": { "file_size_bytes": 1672, "model_class": "NAFNet" },
      "error": null
    },
    "determinism": {
      "stage": "determinism",
      "passed": true,
      "details": { "max_abs_diff": 0.0, "trials_run": 2 },
      "error": null
    },
    "metric_thresholds": {
      "stage": "metric_thresholds",
      "passed": true,
      "details": {},
      "error": null
    },
    "export_equivalence": {
      "stage": "export_equivalence",
      "passed": true,
      "details": { "fp32_onnx_diff": 1.07e-06 },
      "error": null
    },
    "schema_conformance": {
      "stage": "schema_conformance",
      "passed": true,
      "details": { "metrics_csv_type": "history_format" },
      "error": null
    }
  },
  "errors": [],
  "timestamp": "2026-11-20T05:00:00Z"
}
```

##### `POST /api/models/{model_key}/soup`

Blends specialized vault checkpoints (`vault_psnr.pth`, `vault_lpips.pth`,
`vault_plcc.pth`, `vault_srcc.pth`, etc.) using linear Pareto Model Soup weight
averaging into `checkpoints/{model_key}/best_soup.pth`.

Request parameters:

- `model_key`: URL path parameter identifying target architecture (e.g.
  `codeformer`, `mirnet_exposure`).

Response payload:

```json
{
  "model_key": "codeformer",
  "success": true,
  "soup_checkpoint": "./LemGendaryModels\\codeformer\\checkpoints\\best_soup.pth"
}
```

##### `GET /api/training/kaggle/status`

Makes one cheap authenticated Kaggle call (`kernels_list(mine=True,
page_size=1)`) with the resolved credential and reports the real outcome
(training v16.9.170):

```json
{
  "authenticated": true,
  "username": "lemtreursi",
  "token_configured": true,
  "auth_method": "access_token",
  "http_status": 200,
  "error": null
}
```

`auth_method` is `access_token` (a `KGAT_` token) or `legacy_api_key`. A
refused token gives `authenticated: false` with the HTTP status and reason.

##### `GET /api/training/kaggle/accelerators`

Lists the Kaggle accelerators of the ecosystem file without retired machine
shapes; `id` is what `POST /api/training/kaggle/train` takes:

```json
{
  "default": "gpu-t4x2",
  "accelerators": [
    { "id": "cpu", "label": "CPU", "kind": "cpu", "machine_shape": null },
    { "id": "gpu-t4x2", "label": "GPU T4 x2", "kind": "gpu",
      "machine_shape": "NvidiaTeslaT4" },
    { "id": "tpu-v5e8", "label": "TPU v5e-8", "kind": "tpu",
      "machine_shape": "TpuV5E8" }
  ]
}
```

##### `POST /api/training/kaggle/train`

Builds the model's kernel bundle, pushes it and watches the session as a
`kaggle_train` job. Every field except `model` is optional:

```json
{
  "model": "upn_v2",
  "accelerator": "gpu-t4x2",
  "git_ref": "fix/review-remediation",
  "env_manager_ref": null,
  "limit_hours": 0.75,
  "margin_minutes": 5,
  "override_frozen": false,
  "auto_pull": true,
  "poll_interval": 30,
  "auto_resume": true,
  "max_resumes": 3
}
```

- **`accelerator`**: An id from `GET /api/training/kaggle/accelerators`
  (default: the ecosystem default); an unknown or retired id is 422. It
  replaces the old `gpu` field.
- **`git_ref`**, **`env_manager_ref`**: Clone refs of the suite and the
  env-manager (default `main`; the env-manager follows `git_ref`). An invalid
  ref is 422 before a job is created.
- **`limit_hours`** (> 0), **`margin_minutes`** (>= 0): Session window for
  this kernel (default `kaggle_session` of `config.yaml`).
- **`override_frozen`**: Passes `--override-frozen` to the kernel's trainer,
  also in the auto-resume sessions.
- **`auto_pull`**: Pulls `pytorch/default` whenever the Hub has a newer
  version and merges the kernel output when the session completes.
- **`poll_interval`**: First status poll in seconds (minimum 5); the watch
  backs off to 300 s while the status is unchanged.
- **`auto_resume`**, **`max_resumes`** (>= 0): Push a new kernel version
  after a deadline stop, at most `max_resumes` times (defaults
  `kaggle_session.auto_resume` and `max_resumes`); the job records the
  effective values.

The response is `{ "job_id", "status": "pending", "message", "model" }`. A job
whose kernel left `resume_refusal.json` fails with the `FrozenSettingsChanged`
text as its `error_message`; a cancelled kernel ends the job as `cancelled`.

##### `POST /api/training/kaggle/monitor`

Attaches a `kaggle_monitor` job to a running kernel: `{ "kernel_slug":
"owner/kernel-slug", "model": null, "auto_pull": false, "poll_interval": 30
}`.

##### `POST /api/training/kaggle/pull`

Enqueues a `kaggle_pull` job: `{ "model": "yolov8n", "variation": "all",
"force_download": false, "username": null }`. `variation` is a
`VariationKey` or `all`. Files are downloaded into a temporary folder and
merged into `LemGendaryModels/<model>`: a checkpoint replaces its local copy
only when its stored epoch is newer, and `force_download` overwrites only the
pulled files.

##### `POST /api/training/kaggle/push-model`

Publishes validated isolated model variation(s) to Kaggle Models Hub using the
Kaggle API.

Request body:

```json
{
  "model": "yolov8n",
  "variation": "all",
  "version_notes": null,
  "dry_run": false
}
```

`variation` is a `VariationKey` (`pytorch/default`, `pytorch/fp32`,
`onnx/fp16`, `onnx/fp32`) or `all`; the old names (`pytorch`, `onnx_fp16`)
answer 422. Without `version_notes` every upload gets the standard notes
(epoch, up to six measured values, suite version). The route answers HTTP
200 also on failure; check `success`.

Response (one entry per variation; `skipped: true` means the staged files
equal the last upload, so no new Hub version was created):

```json
{
  "model_key": "yolov8n",
  "success": true,
  "variations": {
    "pytorch/default": {
      "variation": "pytorch/default",
      "handle": "lemtreursi/yolov8n/pytorch/default",
      "success": true,
      "files": ["checkpoints/latest.pth", "README.md", "metrics.csv"],
      "error": null,
      "dry_run": false,
      "skipped": false
    }
  },
  "is_valid_isolation": true,
  "metadata_sync": null,
  "errors": []
}
```

##### `POST /api/training/kaggle/push-all`

Enqueues an asynchronous background job to stage, validate binary isolation, and
publish all registered neural models, checkpoints, and variations to Kaggle
Models Hub.

Request body:

```json
{
  "variation": "all",
  "version_notes": "Production SOTA Release: All Models",
  "dry_run": false
}
```

Response:

```json
{
  "job_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "status": "pending",
  "message":
   "Kaggle fleet push enqueued for all models (variation: all, dry_run: false)",
  "variation": "all",
  "dry_run": false
}
```

#### LLM Instruction Tuning Endpoints

##### `POST /api/training/llm/train`

Enqueues a background QLoRA instruction fine-tuning job for the Causal LLM
assistant (`AIHelperLemGend`).

Request body:

```json
{
  "model": "ai_helper_lemgend",
  "epochs": 3,
  "batch_size": 2,
  "lr": 0.0002,
  "env": "local"
}
```

The request has no `max_seq_length` field (removed in training v16.9.75; an
unknown field is ignored, and no training service parameter ever read it).

Response:

```json
{
  "job_id": "7f8b9c1d-2e3a-4b5c-6d7e-8f9a0b1c2d3e",
  "status": "pending",
  "message": "LLM instruction tuning job enqueued for ai_helper_lemgend",
  "config": {
    "model": "ai_helper_lemgend",
    "epochs": 3,
    "batch_size": 2,
    "lr": 0.0002,
    "env": "local"
  }
}
```

### 4.4 WebSocket Real-Time Telemetry & Log Streaming

Persistent WebSocket streams provide low-latency log and telemetry feeds for
connected user interfaces:

- `ws://127.0.0.1:8200/api/ws/jobs/{id}/logs` — Streams real-time line-buffered
  log output for an active background job.
- `ws://127.0.0.1:8200/api/ws/logs` — Global server execution and orchestration
  log stream.

### 4.5 SQLite WAL Job Persistence & Crash Recovery

All asynchronous jobs are persisted in `.lemtrain_server/jobs.db` using SQLite
Write-Ahead Logging (WAL) mode:

- Immediate ACID recording of job metadata, parameters, start time, and state
  transitions (`queued`, `running`, `completed`, `failed`, `cancelled`).
- Crash recovery: when the sidecar daemon restarts, any jobs found in `running`
  or `queued` state from an ungraceful host shutdown are automatically
  transitioned to `failed` with diagnostic recovery logs.

### 4.6 Desktop GUI Dashboard Aggregation Endpoints

To eliminate waterfall roundtrips from `lemgendary-ai-studio-gui`, specialized
aggregation endpoints hydrate desktop views in a single HTTP transaction:

- `GET /api/gui/state`: Returns system health, GPU hardware metrics, active job
  count, recent jobs, and model catalog in one payload.
- `GET /api/gui/models/with-stats`: Enriches each registered model with
  discovered `.pth` checkpoints, file sizes, timestamps, resolution ladder
  status, 100% data fraction completion, and multi-metric SOTA target
  evaluation.

#### Schema: `GET /api/gui/models/with-stats` Response Model

```json
[
  {
    "model_key": "nafnet_debluring",
    "display_name": "NAFNet Deblurring (GoPro)",
    "architecture": "NAFNet (Nonlinear Activation Free)",
    "task_type": "restoration",
    "parameters_m": 17.1,
    "spatial_ladder": [256, 384, 512],
    "ladder_type": "spatial",
    "is_forex": false,
    "ladder_passed": true,
    "max_res_completed": 512,
    "target_res": 512,
    "data_fraction_completed": 1.0,
    "data_fraction_passed": true,
    "epochs_completed": 79,
    "best_metric": 33.91,
    "metric_name": "PSNR (dB)",
    "sota_target": 33.9,
    "sota_targets_total": 4,
    "sota_targets_met": 4,
    "sota_all_met": true,
    "sota_details": [
      {
        "key": "psnr",
        "label": "PSNR (dB)",
        "target": 33.9,
        "achieved": 33.9157,
        "lower_is_better": false,
        "passed": true
      },
      {
        "key": "ssim",
        "label": "SSIM",
        "target": 0.97,
        "achieved": 0.9753,
        "lower_is_better": false,
        "passed": true
      },
      {
        "key": "lpips",
        "label": "LPIPS",
        "target": 0.04,
        "achieved": 0.0381,
        "lower_is_better": true,
        "passed": true
      },
      {
        "key": "fid",
        "label": "FID",
        "target": 6.0,
        "achieved": 1.0532,
        "lower_is_better": true,
        "passed": true
      }
    ],
    "sota_reached": true,
    "training_status": "fully_trained",
    "pytorch_ready": true,
    "onnx_fp32_ready": true,
    "onnx_fp16_ready": false
  }
]
```

##### Field Definitions

- `training_status` (`"fully_trained" | "partially_trained" | "weights_ready"
  | "initializing" | "unknown"`) and `is_fully_trained` (boolean): required on
  every entry (`ModelWithStats` response model, training v16.9.94).
  - `"fully_trained"` and `is_fully_trained: true` if and only if all 4 pillars
    hold: at least 20 epochs, `sota_reached`, `ladder_passed` and
    `data_fraction_passed` (the fraction counts only at the resolution step it
    was trained at).
  - `"partially_trained"` if `epochs_completed > 0` but a pillar is unfulfilled;
    `"weights_ready"` if no epoch is logged but a checkpoint exists; otherwise
    `"initializing"`.
  - `"unknown"` (with `is_fully_trained: false`) when the stats of a model
    cannot be computed; the reason is in `stats_error` and the rest of the
    list is still returned.
- `ladder_type` (`"spatial" | "timeframe"`): Declares whether the ladder
  represents spatial pixel dimensions or temporal MetaTrader 5 candle
  resolutions (`[1, 5, 15, 60, 240, 1440]`).
- `sota_details`: Exhaustive list of target metrics evaluated against their
  directional thresholds.
- `data_fraction_completed`: Floating-point fraction of training data manifold
  completed ($0.0$ to $1.0$).
- `data_fraction_passed`: True if $\ge 0.99$ ($100\%$ dataset variety).
- `parameters_m`, `best_metric`, `sota_target`: measured or registered values
  only, else `null` (since training v16.9.122). `parameters_m` comes from
  `unified_models_v2.yaml` and is `null` for a model without a count;
  `best_metric` is `null` until a value is measured; `best_metric` and
  `sota_target` may also be strings.
- `pytorch_ready`, `onnx_fp32_ready`, `onnx_fp16_ready` (boolean, training
  v16.9.147): per-format readiness of the release binaries. Each flag is true
  when `<Stem>.pt`, `<Stem>_FP32.onnx` or `<Stem>.onnx` exists in the model
  hub folder, its `checkpoints/` folder or the variation's `dist/kaggle`
  folder; the stem comes from `resolve_model_stem`. `STAGED_FOLDERS` in
  `training/cloud/variations.py` is the one list of these folders. The
  AI Studio GUI variation badges read the three flags.

- `sota_targets_provisional` (boolean, training v16.9.208): true when the
  registry marks the model's `sota_targets` as provisional (no cited source,
  for example RetinaFace `box_iou`, `ap50`, `ap50_95`, `landmark_nme`).

- `POST /api/gui/quick-train`: Accepts
  `{ "model_key": "yolov8n", "preset": "quick-sota", "epochs": 300,
  "batch_size": 16, "learning_rate": 0.01, "ladder_stage": 640,
  "enable_sawtooth": true, "clean": false, "override_frozen": false }` and
  queues a training pipeline instantly with validated parameters.
  `override_frozen` resumes although a frozen run setting changed (logged and
  recorded); without it such a resume fails with the `FrozenSettingsChanged`
  message. Supports Ultralytics native trainer delegation for
  YOLOv8n and automatic fallback resolving `task_type: forex` for financial
  models.

### 4.7 Python In-Process Engine & Governance API

The training suite provides foundational Python engine classes and functions
for standalone execution and notebook integration. Run them from the
`lemgendary-training-suite` project root with its `.venv` interpreter:

```python
from pathlib import Path

from converters.dispatch import detect_annotations
from converters.matlab import parse_matlab
from services.compiler_service import run_compile
from services.migration_service import MigrationService
from tools.stream_zip_to_container import (
    ZipStreamOptions,
    stream_zip_to_webdataset,
)

# 1. Direct streaming of multi-gigabyte zip archive to WebDataset shards
options = ZipStreamOptions(
    shard_size_samples=5000,
    transcode_webp=True,
    max_workers=12,
    delete_zip=True,
    legacy_dir=None,
)
success = stream_zip_to_webdataset(
    Path("LemGendaryDatasets/lemgendizedmirnetexposure.zip"),
    Path("LemGendaryDatasets/LemGendizedMirNetExposure"),
    options,
)

# 2. Retroactive directory-to-container migration
exit_code = MigrationService.migrate_containers(
    Path("LemGendaryDatasets/LemGendizedFilmRestorer"),
    "webdataset",
    accept_space_loss=True,
    purge_source=True,
)

# 3. Regular manifold compilation pipeline (CLI options as keywords)
exit_code = run_compile(
    model="mirnet_exposure",
    preset="quality-vision",
    also_format="webdataset",
    workers=8,
)

# 4. Ingest and parse custom annotation formats (including MATLAB)
fmt, ann_path = detect_annotations("raw-sets/custom_dataset")
if fmt == "matlab" and ann_path:
    mat_data, primary_key = parse_matlab(ann_path)
```

---

## 5. Datasets Compilation & Stream Pipeline API

The `lemgendary-datasets` repository provides a high-throughput sidecar API
service running on `127.0.0.1:8150` (`api/`). It provides REST endpoints for
hardware inspection, configuration validation, dataset and raw-source querying,
and background execution of compilation and degradation tasks, with
bidirectional WebSocket streaming for live logs and global telemetry.

### 5.1 Server Architecture & Discovery

```bash
# Launch server daemon
python cli.py server start --background --host 127.0.0.1 --port 8150

# Probe status and hardware sensors
python cli.py server status

# Terminate server daemon
python cli.py server stop
```

- **Bind Host**: Default: `127.0.0.1`; Description: Local loopback interface
- **Bind Port**: Default: `8150`; Description: Dedicated compiler service port
  (distinct from `lem-env` on 8000)
- **Interactive Docs**: Default: `/docs`; Description: OpenAPI Swagger UI
- **Schema Spec**: Default: `/openapi.json`; Description: OpenAPI 3.1.0 JSON
  specification

### 5.2 Security & Authentication

All operational endpoints under `/api` requiring modification privileges enforce
token authentication:

- Provide the token via HTTP header `X-API-Key: <token>` or
  `Authorization: Bearer <token>`.
- Master token resolution: checked from `LEMGENDARY_API_TOKEN` environment
  variable, or automatically loaded/generated in `.lgd_server/token`.
- Unauthenticated requests to protected endpoints return `401 Unauthorized`;
  invalid tokens return `403 Forbidden`. Diagnostic endpoints (`/api/health`,
  `/api/datasets`, `/api/sources`, `/api/gates`) and WebSocket streams are open.

### 5.3 Endpoint Reference Matrix

- **`GET`**: Endpoint: `/api/health`; Auth: None; Description: Basic liveness
  check, uptime, version, and active job count
- **`GET`**: Endpoint: `/api/health/full`; Auth: None; Description: Detailed
  telemetry: CPU cores, RAM, PyTorch CUDA detection, GPU model
- **`GET`**: Endpoint: `/api/config`; Auth: Required; Description: Retrieves
  parsed `unified_data.yaml` structure
- **`POST`**: Endpoint: `/api/config/validate`; Auth: None (GUI origins with
  `X-LemGendary-Client: ai-studio-gui`, since v16.9.89); Description:
  Validates configuration against Pydantic schema and returns only a
  summary
- **`GET`**: Endpoint: `/api/jobs`; Auth: Required; Description: List historical
  and active jobs with pagination (`limit`, `offset`, `state`, `job_type`)
- **`GET`**: Endpoint: `/api/jobs/{id}`; Auth: Required; Description: Fetch
  state, timestamps, exit code, and error details for a single job
- **`GET`**: Endpoint: `/api/jobs/{id}/logs`; Auth: Required; Description:
  Retrieve buffered execution log text or tail lines
- **`POST`**: Endpoint: `/api/jobs/compile`; Auth: Required; Description: Queue
  a manifold compilation task
- **`POST`**: Endpoint: `/api/jobs/degrade`; Auth: Required; Description: Queue
  a synthetic degradation derivation task
- **`POST`**: Endpoint: `/api/jobs/{id}/cancel`; Auth: Required; Description:
  Terminate an active job subprocess
- **`GET`**: Endpoint: `/api/datasets`; Auth: None; Description: Catalog
  compiled manifolds with size, sample counts, and container formats
- **`GET`**: Endpoint: `/api/datasets/{name}`; Auth: None; Description: Retrieve
  `dataset_info.yaml` and class lists for a specific manifold
- **`GET`**: Endpoint: `/api/sources`; Auth: None; Description: Catalog local
  `raw-sets` and configured upstream datasets
- **`GET`**: Endpoint: `/api/kaggle/status`; Auth: None; Description:
  Presence of Kaggle credentials (no network check): `authenticated` and
  `auth_methods` with `environment_variables`, `secrets_vault`,
  `user_access_token` (`~/.kaggle/access_token`) and `user_kaggle_json`
- **`GET`**: Endpoint: `/api/kaggle/registry-datasets`; Auth: None; Description:
  Enumerate 20 canonical Kaggle-bound production manifolds with local status
- **`POST`**: Endpoint: `/api/kaggle/download`; Auth: None; Description: Ingest
  dataset from Kaggle via URL or repo slug with auto-extraction
- **`POST`**: Endpoint: `/api/kaggle/upload`; Auth: None; Description: Package
  and upload local compiled manifold to Kaggle repository
- **`POST`**: Endpoint: `/api/kaggle/sync`; Auth: Required; Description: Queue a
  Kaggle push/pull metadata synchronization job
- **`POST`**: Endpoint: `/api/kaggle/update-metadata`; Auth: Required;
  Description: Pushes dataset metadata JSON to Kaggle (supports all_datasets:
  true)
- **`GET`**: Endpoint: `/api/modernize/queue`; Auth: None; Description: Scans
  all manifolds and queues those requiring WebP modernization
- **`POST`**: Endpoint: `/api/modernize/run`; Auth: Required; Description:
  Dispatches batch modernization and parallel WebP transcoding
- **`POST`**: Endpoint: `/api/modernize/reduce`; Auth: Required; Description:
  Dispatches spatial or sample scale reduction (downsample) job
- **`POST`**: Endpoint: `/api/llm/compile`; Auth: Required; Description: Queue
  or execute compilation of an LLM instruction manifold from
  `unified_data.yaml` (refreshes JSONL shards, `README.md`, and
  `dataset-metadata.json` without creating stray image directories)
- **`POST`**: Endpoint: `/api/llm/validate`; Auth: None; Description: Validate
  an LLM dataset JSONL file or inline records with `QualityValidator` (including
  `enforce_copilot_structure=True` for 3-part replies, `1,536`/`420` token
  ceilings, epistemic tags, and zero-emoji compliance)
- **`POST`**: Endpoint: `/api/llm/test-suite`; Auth: None; Description: Execute
  in-process dataset compiler unit tests matching pattern
- **`POST`**: Endpoint: `/api/modernize/regenerate-manifolds`; Auth: Required;
  Description: Batch regenerates master manifolds.json and dataset-metadata.json
- **`GET`**: Endpoint: `/api/gates/hardlinks`; Auth: None; Description: Audit
  NTFS/POSIX hardlink fractions and evaluate container safety
- **`GET`**: Endpoint: `/api/gui/state`; Auth: None; Description: Unified
  snapshot: uptime, active jobs, storage capacity, hardware profile, presets
- **`GET`**: Endpoint: `/api/gui/datasets/with-stats`; Auth: None; Description:
  Detailed manifold catalog: file distribution by format
  (WebP/JPEG/PNG/Parquet), storage bytes, hardlink metrics
- **`GET`**: Endpoint: `/api/gui/jobs/active`; Auth: None; Description:
  Real-time execution telemetry for active compiler background tasks
- **`GET`**: Endpoint: `/api/gui/presets`; Auth: None; Description: Canonical
  compiler preset parameter definitions and descriptions
- **`POST`**: Endpoint: `/api/gui/quick-compile`; Auth: None; Description:
  Fast-dispatch compilation using a predefined compiler preset profile
- **`POST`**: Endpoint: `/api/gui/custom-compile`; Auth: None; Description:
  Synthesize custom dataset manifold from multi-source URLs (Kaggle, HF, GD, GH)
- **`GET`**: Endpoint: `/api/env/status`; Auth: Required; Description:
  Passthrough delegating to `lem-env audit --fast`
- **`POST`**: Endpoint: `/api/env/validate`; Auth: Required; Description:
  Passthrough delegating to `lem-env validate --project lemgendary-datasets`

### 5.4 WebSocket Real-Time Log Streaming

Clients connect to real-time log channels to monitor long-running compiler and
degradation tasks without polling:

```text
ws://127.0.0.1:8150/api/ws/jobs/{job_id}/logs
```

On connection, the server automatically replays any existing backlog text
buffered on disk, then streams incremental stdout/stderr chunks in real time as
emitted by the subprocess.

Message Payload Format:

```json
{
  "job_id": "735bfe51-007d-4405-adf0-53ff34985668",
  "type": "log",
  "chunk": "[DEGRADE] Processing sample 1500/50000 (3.0%)...\n"
}
```

When execution concludes, a terminal chunk
`[PROCESS_TERMINATED] Job <id> COMPLETED (Exit Code: 0)` is emitted before
socket closing.

### 5.5 SQLite Job Persistence & Restart Recovery

All job states, parameters, created/started/completed timestamps, exit codes,
and log paths are recorded in `.lgd_server/jobs.db` via SQLite.
If the API server or host reboots while jobs are in `running` or `pending`
state, an automated recovery pass on boot transitions orphaned jobs to
`interrupted`, preventing zombie job tracking and providing clean diagnostic
records.

### 5.6 Desktop GUI Aggregated Endpoints & Presets (Phase 8)

The Dataset Compiler API exposes specialized endpoints tailored for
`lemgendary-ai-studio-gui` desktop integration and Cross-Project Automation
(CPA):

#### `GET /api/gui/state` (Dataset Compiler)

Aggregates system uptime, active jobs count, discovered manifold count, storage
metrics, hardware sensors, and available compiler presets into a single rapid
hydration payload.

#### `GET /api/gui/datasets/with-stats`

Returns comprehensive manifold storage and format statistics, including file
distribution counts across formats (`webp`, `jpg`, `png`, `parquet`), total byte
footprint, physical NTFS hardlink deduplication ratios, and exact per-source
sample tallies (`sources[]`) resolved directly from `index.json` or JSONL
provenance lineages.

#### `GET /api/gui/jobs/active`

Streams execution progress telemetry for currently running compilation and
degradation tasks, including percentage complete, current sample index, elapsed
duration, and processing frames-per-second (`fps`).

#### `GET /api/gui/presets`

Catalogs canonical compiler preset profiles (`quality-vision`,
`restoration-hardlinked`, `detection-variable`, `cloud-archival`) loaded from
`presets.yaml`. Each entry documents target image formats, quality floors, NIMA
vetting thresholds, YOLO auto-labeling flags, and container targets.

#### `POST /api/gui/quick-compile`

Fast-dispatch compilation endpoint accepting a preset profile name, target model
key, and optional worker/storage overrides. Executed without blocking for local
desktop GUI integration. Body: `{ "model", "preset": "quality-vision",
"max_gb": null, "workers": null, "shard_ext": null }`; `shard_ext` is the
WebDataset shard extension without dot (`data` or `tar`; unset, the compiler
default `data` applies).

#### `POST /api/gui/custom-compile`

Custom multi-source compilation endpoint accepting a user-defined manifold name,
target domain task (`restoration`, `detection`, `segmentation`, `quality`,
`vision`), storage preset, container architecture (`webdataset`, `parquet`,
`mds`, `litdata`), shard size, loose file cleanup toggle, and an array of
heterogeneous source repository links:

- Kaggle (`kaggle://` or URL)
- Hugging Face (`hf://` or URL)
- Google Drive (`gd://` or URL)
- GitHub (`gh://` or URL)

Normalizes all links to standard URI schemes, updates `unified_data.yaml`
dynamically, and launches background compilation.

#### `GET /api/kaggle/registry-datasets`

Returns an array of all 20 canonical Kaggle-bound production manifolds from
`unified_data.yaml`. Each entry includes manifold key, human-readable title,
repository slug, container format, sample count, and a boolean flag
`is_local_present` indicating local on-disk existence.

#### `POST /api/kaggle/download`

Initiates an asynchronous download job from Kaggle for a registry manifold or
custom repository reference. Accepts
`{ "kaggle_ref": "owner/dataset", "target_folder": "LemGendizedDataset",
"force": false }`. Unpacks and organizes shards directly into the dataset root.

#### `POST /api/kaggle/upload`

Packages and uploads a local compiled manifold to Kaggle. Accepts
`{ "manifold": "LemGendizedUpnV2", "kaggle_ref": "owner/slug" }`. Automatically
discovers dataset directory, generates manifests, and streams to Kaggle via the
API manager.

#### `POST /api/kaggle/update-metadata`

Updates dataset metadata on Kaggle. Supports single-manifold updates by
specifying `dataset_name`, or bulk updates across all canonical manifolds by
setting `all_datasets: true`.

Request body:

```json
{
  "dataset_name": "LemGendizedUpnV2",
  "title": null,
  "description": null,
  "all_datasets": false
}
```

#### `GET /api/modernize/queue`

Scans all manifolds across `LemGendaryDatasets/` and returns the queue of
datasets requiring WebP modernization and transcode. Each item details sample
counts, format breakdowns (`webp`, `jpg`, `png`), and whether modernization is
required.

Response:

```json
{
  "queue": [
    {
      "name": "LemGendizedMirNetExposure",
      "total_samples": 45000,
      "format_counts": { "png": 45000, "webp": 0 },
      "needs_modernization": true
    }
  ],
  "total": 1
}
```

#### `POST /api/modernize/run`

Submits an asynchronous background job to batch modernizes and transcodes
manifolds to WebP.

Request body:

```json
{
  "max_workers": 8,
  "push_kaggle": false,
  "dry_run": false,
  "force": false
}
```

Response:

```json
{
  "job_id": "c4d29e3a-7f61-432d-8629-843e4b7b25a1",
  "status": "pending",
  "message": "Enqueued batch modernization job."
}
```

#### `POST /api/modernize/reduce`

Submits a scale reduction (spatial/sample downsampling) job for a specified
manifold.

Request body:

```json
{
  "manifold": "LemGendizedClassificationMaster",
  "scale_factor": 0.25
}
```

Response:

```json
{
  "job_id": "a1b2c3d4-e5f6-4789-0123-456789abcdef",
  "status": "pending",
  "message": "Enqueued scale reduction job for LemGendizedClassificationMaster."
}
```

#### `POST /api/modernize/regenerate-manifolds`

Regenerates master `manifolds.json` and synchronized `dataset-metadata.json`
across all manifolds on disk.

Response:

```json
{
  "status": "success",
  "count": 21,
  "message": "Regenerated metadata for 21 manifolds."
}
```

### 5.7 Three Architectural Ingestion & Modernization Pipelines

The dataset compilation engine supports three canonical processing pathways:

1. **Regular Ingestion & Manifold Compilation Pipeline**:
   - Ingests raw source folders from `raw-sets/`.
   - Executes image integrity verification, aspect ratio checks, NIMA perceptual
     quality gating, YOLO auto-labeling, and Lanczos-3 spatial downsampling.
   - Emits standardized directories with zero-intermediate WebP transcoding
     (`quality=92` images, `quality=95` targets), or simultaneous streaming
     containers via `--also-format` (`webdataset`, `mds`, `litdata`).
   - Generates authoritative `dataset_info.yaml`, `dataset-metadata.json`, and
     `index.json`.

2. **Legacy Archive Modernization Pipeline
   (`tools/stream_zip_to_container.py`)**:
   - Directly indexes and reads legacy multi-gigabyte `.zip` archives containing
     millions of small images.
   - Streams raw byte streams in memory through a 12-thread worker pool for
     parallel WebP transcoding, eliminating NTFS MFT locking, 8.3 short-name
     collision overhead, and antivirus filter driver lag.
   - Dual-pass sequential tar streaming writes input images sequentially, then
     appends paired targets in POSIX append mode (`"a"`).
   - Validates shard byte counts and unlinks source `.zip` archives
     (`--delete-zip`) and purges legacy uncompressed directories
     (`--delete-legacy-dir`), reclaiming hundreds of gigabytes of disk space.

3. **Retroactive Manifold Migration Pipeline (`format migrate` /
   `migrate_manifold_format.py`)**:
   - Discovers existing modernized dataset folders containing loose `.webp`
     files and an `index.json` catalog.
   - Serializes loose samples into continuous ~500 MB WebDataset `.tar` shards
     or MosaicML `.mds` chunks.
   - When invoked with `--purge-source`, unlinks the loose directory trees upon
     verified shard writing, eliminating filesystem cluster allocation overhead
     while keeping sample contents bit-exact.

### 5.8 Python In-Process Engine & Streaming Pipeline APIs

The dataset compiler exposes programmatic Python service classes and streaming
utilities for automated workflows and sidecar runners. Run them from the
`lemgendary-datasets` project root with its `.venv` interpreter:

```python
from pathlib import Path
from services.compiler_service import CompilerService
from services.migration_service import MigrationService
from tools.stream_zip_to_container import ZipToContainerStreamer

# 1. Direct streaming of multi-gigabyte zip archive to WebDataset shards
streamer = ZipToContainerStreamer(
    zip_path=Path("LemGendaryDatasets/lemgendizedmirnetexposure.zip"),
    target_dir=Path("LemGendaryDatasets/LemGendizedMirNetExposure"),
    shard_size=5000,
    transcode_webp=True,
    workers=12,
    delete_zip_on_success=True,
    legacy_dir_to_delete=None,
)
success = streamer.stream()

# 2. Retroactive directory-to-container migration
migrator = MigrationService()
exit_code = migrator.migrate_containers(
    manifold_dir="LemGendaryDatasets/LemGendizedFilmRestorer",
    target_format="webdataset",
    accept_space_loss=True,
    purge_source=True,
)

# 3. Regular manifold compilation pipeline
compiler = CompilerService()
exit_code = compiler.compile(
    model_name="mirnet_exposure",
    preset="quality-vision",
    also_format="webdataset",
    workers=8,
)

# 4. Ingest and parse custom annotation formats (including MATLAB)
from converters.dispatch import detect_annotations
from converters.matlab import parse_matlab

fmt, ann_path = detect_annotations("raw-sets/custom_dataset")
if fmt == "matlab" and ann_path:
    mat_data, primary_key = parse_matlab(ann_path)
```

---

## 6. Error Handling, Status Codes & Resilience

All ecosystem APIs implement strict error resilience:

- **`200 OK`**: Code String: `SUCCESS`; Description: Request processed
  successfully
- **`400 Bad Request`**: Code String: `VALIDATION_ERROR`; Description: Request
  body or query parameters failed schema validation
- **`404 Not Found`**: Code String: `PROJECT_NOT_FOUND`; Description: Specified
  target repository does not exist in workspace
- **`409 Conflict`**: Code String: `PIPELINE_ACTIVE`; Description: An install or
  update pipeline is currently executing
- **`500 Server Error`**: Code String: `INTERNAL_FAILURE`; Description:
  Unhandled internal exception occurred during toolchain execution

Error Response Format:

```json
{
  "detail": "Project 'unknown-suite' was not found in ecosystem registry",
  "error_code": "PROJECT_NOT_FOUND",
  "timestamp": "2026-09-15T00:00:00Z"
}
```

Additional resilience features:

- **Automatic cache recovery**: `run_pip_with_recovery` detects corruption
  signatures in pip's output (`access violation`, hash mismatch, truncated
  download) and purges the HTTP cache before retrying once with
  `--no-cache-dir`.
- **Reverse-dependency safety**: No upgrade is applied if it would violate an
  installed package's requirement. The blocked reason is returned in the event
  stream.
- **Snapshot rollback**: Every package batch is snapshotted via `pip freeze`
  before apply. If `pip check` fails afterward, the batch is rolled back
  automatically.
- **Graceful WebSocket shutdown**: The event drain task is cancelled cleanly by
  the FastAPI lifespan handler on server shutdown, so no
  `Task was destroyed but it is pending!` warnings appear in the log.

---

## 7. Registry & Configuration Studio Endpoints

The 7th sidebar workspace (`Registry & Config Studio`) is backed by dedicated
GUI-facing REST routes across all three sidecars (current OpenAPI operation
counts: Environment Manager `33`, Dataset Compiler `48`, Training Suite `54`):

- **Environment Manager (Port 8000)**:
  - `GET /api/manifests/registry`, `GET /api/manifests/read`,
    `POST /api/manifests/validate`, `POST /api/manifests/save`: Strictly
    restricted to the five YAML configuration files (`unified_data.yaml`,
    `datasets-presets.yaml`, `unified_models_v2.yaml`, `config.yaml`,
    `presets.yaml`). Requests for `requirements-*.txt`, `package.json`, or
    `runtime_env.yaml` return `404 Not Found`.
  - `POST /api/manifests/restore-backup`: Atomically restores the `.bak`
    snapshot for any of the five permitted YAML files.
- **Dataset Compiler Suite (Port 8150)**:
  - `GET /api/gui/registry/schema`: Returns `unified_data` / `presets` schemas,
    task taxonomy, formats, and new-dataset templates.
  - `GET /api/gui/registry/datasets`, `POST
    /api/gui/registry/datasets/validate`,
    `POST /api/gui/registry/datasets`, `PUT /api/gui/registry/datasets/{key}`,
    `DELETE /api/gui/registry/datasets/{key}`: Comment-preserving CRUD over
    `unified_data.yaml` with `.bak` backups and `409 Conflict` guards when
    referenced by a model or active job (never touches `LemGendaryDatasets/`).
  - `POST /api/gui/registry/probe-sources`: Non-destructive reachability probe
    for `kaggle://`, `hf://`, `gh://`, `gdrive://`, `http(s)://`, `local`, and
    `mt5_terminal` references.
  - `GET/POST/PUT/DELETE /api/gui/registry/presets` and
    `PUT /api/gui/registry/presets/default`: Preset CRUD with `409 Conflict`
    protection on `default_preset`.
- **Model Training Suite (Port 8200)**:
  - `GET /api/gui/registry/schema`: Returns model/config/presets schemas,
    factory architecture `kwargs` (including dataclass fields), and Kaggle
    accelerators.
  - `GET /api/gui/registry/models`, `POST /api/gui/registry/models/validate`,
    `POST /api/gui/registry/models`, `PUT /api/gui/registry/models/{key}`,
    `DELETE /api/gui/registry/models/{key}`: Comment-preserving CRUD over
    `unified_models_v2.yaml` with 7-point dataset-model compatibility checks and
    zero-VRAM `torch.device("meta")` dry-run parameter counting (never touches
    `LemGendaryModels/`).
  - `GET/POST/PUT /api/gui/registry/suite-config`: Comment-preserving scalar
    validation and patching for `config.yaml`.
  - `GET/POST/PUT/DELETE /api/gui/registry/presets`: Training preset CRUD with
    `409 Conflict` guard against deleting the last remaining preset.

---

## 8. AI Helper Sidecar API (Port 8300)

The **LemGendary AI Helper** sidecar (`lemgendary-ai-helper/server.py`, FastAPI
`v0.3.0`) runs on `http://127.0.0.1:8300` and serves local `onnxruntime-genai`
inference augmented with documentation RAG over `lemgendary-docs/MD-Papers/`.

- **`GET /api/ping`**: Lightweight liveness probe returning `{"status": "ok"}`.
- **`GET /api/health`**: Returns sidecar health and model availability:
  `{"status": "ok", "service": "ailemgend", "model_ready": true|false,
  "model_source": "env"|"workspace"|"local"|"appdata"|"missing"}`.
- **`POST /api/chat`**: Accepts `ChatRequest` (`message`: `1..16000` chars,
  `history`: list of `{role: "system"|"user"|"assistant", content: str}`) and
  returns `ChatResponse` (`{"reply": str, "model": "ai_helper_lemgend",
  "status": "ok"}`).
  Returns `400` for empty prompts, `503` when no ONNX GenAI model bundle is
  available, and `500` on inference runtime errors.
- **Model Resolution & Auto-Pull (`resolve_model_dir` /
  `ensure_model_available`)**:
  Resolves `genai_config.json` in priority order: (1) `AILEMGEND_MODEL_DIR`
  env override, (2) `LemGendaryModels/ai_helper_lemgend/dist/kaggle/onnx_genai`
  (`workspace`), (3) `lemgendary-ai-helper/ai_lemgend_model/` (`local`), and
  (4) OS app-data cache (`appdata`). When missing from all locations, the
  startup `lifespan` hook automatically pulls
  `lemtreursi/ai-helper-lemgend/onnx/genai` via `kagglehub.model_download()`
  into `lemgendary-ai-helper/ai_lemgend_model/`.

---

## Companion Documentation

- [Technical Whitepaper (Markdown)](PAPER_ENV_MANAGER.md)
- [Technical Whitepaper (HTML)](../papers/env_manager.html)
- [Master CLI Operations Manual (Markdown)](MANUAL_CLI.md)
- [Master CLI Operations Manual (HTML)](../papers/cli-manual.html)
