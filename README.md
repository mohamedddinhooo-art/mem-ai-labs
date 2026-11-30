<div align="center">

# ⚡ Mem AI Labs: AI Image Generation & Local Model Workspace for Windows

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://mohamedddinhooo-art.github.io/mem-ai-labs/)

[![setup](https://img.shields.io/badge/Setup-847-f97316?style=flat&labelColor=0d1117)]() [![system](https://img.shields.io/badge/System-Win_11-fb923c?style=flat&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-5.1%2B-ea580c?style=flat&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/Tests-Success-2ea44f?style=flat&labelColor=0d1117)]() [![release](https://img.shields.io/badge/Release-Stable-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

Mem AI Labs is a Windows desktop workspace that unifies AI image generation, photo upscaling, copywriting, and conversational chat behind a single job queue, with each workflow able to bind independently to local checkpoints or cloud model backends. The application ships as a self-contained executable alongside a headless helper binary and a machine-wide model manifest, enabling scriptable batch runs and reproducible deployments across managed desktops. Configuration is file-based and version-pinnable, allowing administrators to enforce backend bindings, checkpoint hashes, and policy overrides at the system level. Structured JSON job logs, per-workspace session persistence, and command-line flag overrides give power users full visibility and control over every generation pipeline.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Unified Workspace** — routes image generation, upscaling, copywriting, and chat jobs through a single queue with per-workflow backend binding.
- **Local or Cloud Backends** — runs checkpoints on-device or forwards prompts to remote APIs, selectable per workflow.
- **Batch Upscaling** — processes folders of photos through a chosen upscale model with configurable scale factor.
- **Copy Generation** — drafts captions and long-form copy from the same prompt history used for image jobs.
- **Session Memory** — persists chat context and generation history per workspace across restarts.
- **Scripted Runs** — exposes a headless helper for batch jobs and CI integration.
- **Model Manifest Sync** — pulls and pins checkpoint versions from a configured registry.
- **Job Logging** — writes structured JSON logs per job for audit and debugging.
- **Accessible Licensing** — available at no cost for individual and team use.
- **Workflow Enhancements** — optional modifiers and advanced controls for fine-tuning prompts and output.

## How it works

Mem AI Labs operates as a single desktop process that unifies four independent workflows behind a shared job queue and a common asset store. Every action, whether an image generation request, a photo upscale, a copywriting task, or a chat turn, is treated as a job with its own backend binding, resource profile, and log entry.

**Job routing and backend binding.** The workspace maintains a routing table that maps each workflow to a backend. Image generation and upscaling can run against an on-device checkpoint or a remote endpoint, while chat and copywriting can run against a local GGUF model or a cloud model. Because bindings are per-workflow, a single session can run a local diffusion checkpoint alongside a cloud language model without contention. The router evaluates the active binding, checks the required resources, and dispatches the job to the appropriate executor.

**On-device execution.** For local workloads, the application loads the selected checkpoint from the managed model directory and runs inference through a dedicated GPU pipeline. Upscale jobs use a separate executor with its own model slot, so switching between generation and upscaling does not force a full model reload. VRAM allocation is sequenced by the scheduler: the router defers a job if the requested model exceeds available headroom, and it releases the previous model slot before loading a new one.

**Remote execution.** Cloud-bound jobs are serialized and forwarded through a connector layer that handles authentication, retries, and response normalization. Responses are returned to the same asset store as local jobs, so downstream steps such as copying an output path or reusing a prompt do not depend on where the job ran. Failed remote jobs surface a distinct exit state and are logged with the connector's diagnostic message.

**The asset pipeline.** Every completed job produces an asset record containing the output file, the originating prompt, the backend used, model version, timing, and a structured log entry. Assets are indexed per workspace, which means generation history, chat context, and upscale batches remain grouped by project. The prompt history is shared across image and copy workflows, so a prompt used for a generation can be reused directly for copy or chat without retyping.

**Session persistence.** Workspace state, including prompt history, chat context, and backend bindings, is written to disk as jobs complete. On restart, the application restores the last active workspace and its assets. Switching workspaces loads a separate session, keeping context isolated between projects unless a session file is deliberately carried over.

**Headless operation.** The bundled headless helper exposes the same job queue without the interface, accepting a workflow mode, backend override, prompt or input path, and output destination. Scripted runs write the same asset records and structured logs as interactive sessions, which allows batch upscaling and scheduled generation to be audited alongside manual work. Exit codes distinguish successful completion, argument or configuration errors, backend reachability failures, and output write failures.

**Configuration surface.** Behavior is driven by a layered configuration: user settings define backend bindings, defaults, and logging verbosity, while a machine-wide manifest can pin model versions and policy overrides for managed deployments. The machine-wide manifest takes precedence over user overrides, and the application refuses jobs whose model version does not match the pinned manifest.

## Compatibility

Mem AI Labs targets Windows 21H2 (x64) and Windows 23H2 (x64) as the supported operating systems, with validation performed against the 64-bit editions only. The table below summarizes the tested baseline and the recommended configuration for production use.

| Component | Minimum | Recommended |
|-|-|-|
| OS | Windows 21H2 (x64) | Windows 23H2 (x64) |
| CPU | 4 cores with AVX2 | 8 cores with AVX-512 |
| RAM | 8 GB | 32 GB |
| GPU or display | 4 GB VRAM for local generation, or integrated graphics | 12 GB VRAM with CUDA 12.x |
| Storage | 20 GB available | 100 GB available on SSD |
| Model backend | Cloud connector only | Local checkpoint plus cloud model |

**Backend compatibility.** Each workflow binds independently to a local or cloud backend, so mixed configurations are supported. Image generation and upscaling run on-device against a local checkpoint, while chat and copywriting can target either a local GGUF model placed in the models directory or a cloud connector. When local chat and local image generation share one GPU, they compete for VRAM; assigning chat to the cloud backend preserves GPU headroom for image jobs.

**Hardware acceleration.** Local generation and upscaling benefit from a CUDA 12.x-capable GPU. On machines without a discrete GPU, the application remains fully functional when every workflow is bound to a cloud backend, with VRAM use staying under 100 MB.

**Configuration compatibility.** Settings resolve in a defined precedence order: user settings under the application data directory, then the machine-wide manifest and policy overrides under the program data directory. The machine-wide manifest takes priority for pinned model versions, and jobs referencing a mismatched checkpoint are rejected rather than silently substituted. This makes the application suitable for managed desktop deployments where backend bindings and model versions must remain consistent across machines.

**Model format compatibility.** Local image workflows consume standard Stable Diffusion checkpoints, and upscaling consumes ESRGAN-family models. Local chat requires a GGUF model file in the models directory. Model names referenced here are trademarks of their respective owners and are cited for compatibility identification only.

**Command-line helper.** The bundled headless helper accepts the same backend and configuration overrides as the desktop interface, so scripted and interactive runs produce identical output. Exit codes distinguish invalid arguments, unreachable backends, and output write failures, allowing automation to branch on failure type without parsing logs.

**Known constraints.** ARM-based Windows devices are not supported. Network shares mapped without write permission are incompatible with output directories. Cloud connectors require outbound access to the provider endpoints and must match the configured update channel's API version.

## FAQ

### Can I pin a specific checkpoint version across a fleet of machines?

Yes. Distribute a `manifest.json` to `%PROGRAMDATA%\MemAILabs\` containing the pinned checkpoint hashes. Mem AI Labs prioritizes the machine-wide manifest over per-user overrides and declines to execute jobs when version hashes diverge, keeping output reproducible across managed desktops.

### Does the local chat backend share VRAM with image generation?

Not by default. Local chat and local image generation contend for the same GPU resources; assign `backend.chat` to `cloud` to preserve VRAM for image jobs, or sequence chat before image work in scripted runs. Administrators can also cap concurrent GPU jobs in `settings.json`.

### How does session memory behave when switching workspaces?

Each workspace maintains an isolated session file under `%APPDATA%\MemAILabs\workspaces\`. Switching workspaces loads the corresponding session state, so prompt history and chat context remain scoped to the active workspace unless a session file is copied manually between workspace directories.

### What happens if a cloud connector becomes unreachable mid-job?

The job exits with code `2` and the structured log records the failed backend endpoint. Queued jobs remain in the job log for inspection. Switch the affected workflow's backend binding to `local` or retry once connectivity is restored; partial outputs are written to the configured output directory only after completion.

### Can Mem AI Labs run fully offline?

Yes, provided the required local checkpoints and a GGUF chat model are present in `%LOCALAPPDATA%\MemAILabs\models\`. Image generation, upscaling, and chat all route to on-device backends when `backend.image` and `backend.chat` are set to `local`. Cloud connectors are optional and activate only when configured.

### How are model updates handled in a managed deployment?

The machine-wide manifest at `%PROGRAMDATA%\MemAILabs\manifest.json` governs checkpoint resolution. Update that manifest to introduce new model versions, and workstations will resolve against it on next launch. Set `update.channel` to `stable` on production fleets to avoid beta-registry drift.

### Does the application collect telemetry by default?

No. `telemetry.enabled` defaults to `false`. When enabled, Mem AI Labs transmits only anonymous job counts. All other data, including prompts, generated assets, and session history, stays on the local machine unless an operator explicitly configures cloud backends.

## Disclaimer

Mem AI Labs is provided on an "as is" and "as available" basis, without warranties of any kind, whether express, implied, or statutory, including but not limited to warranties of merchantability, fitness for a particular purpose, title, and non-infringement. Use of the application and any assets it generates is at your sole discretion and risk.

Output produced by Mem AI Labs is probabilistic. Generated images, edited photos, upscaled results, and written copy may contain inaccuracies, artifacts, or unintended resemblance to existing works. You are responsible for reviewing all output before publication or distribution and for ensuring it meets the quality and accuracy standards of your intended use.

You are solely responsible for the prompts, source images, and other inputs you supply, and for confirming that you hold the necessary rights to use, modify, and redistribute them. Likewise, you are responsible for how generated output is used downstream, including compliance with applicable laws, platform policies, and third-party terms governing any model backend you connect.

Local and cloud backends are governed by their own licenses and terms. Model checkpoints, upscale models, and remote API connectors may impose additional restrictions on commercial use, redistribution, or content. Review those terms before deploying Mem AI Labs in a commercial or managed environment.

Telemetry is disabled by default. When enabled, it transmits anonymous job counts only and never prompt content or generated assets. Administrators deploying across managed desktops should review the configuration paths and policy overrides documented in the Compatibility and FAQ sections before rollout.

The publisher of Mem AI Labs is not liable for any direct, indirect, incidental, special, consequential, or punitive damages arising from the use of or inability to use the application, including loss of data, loss of revenue, or business interruption, even if advised of the possibility of such damages. Feature availability, backend compatibility, and model support may change between releases.

## License

Mem AI Labs is distributed under the MIT License, a permissive open-source license that grants unrestricted access to the application's source code for personal, academic, and commercial use. Under the terms of this license, you may use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to the inclusion of the original copyright notice and this permission notice in all copies or substantial portions of the software.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

For organizations deploying Mem AI Labs across managed desktops, the MIT License permits internal redistribution and integration into proprietary workflows without requiring disclosure of your own code. Attribution is satisfied by retaining the bundled license file in the installation directory.