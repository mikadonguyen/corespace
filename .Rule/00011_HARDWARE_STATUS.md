# Hardware Inventory and Resource Status Rule

Record the hardware visible to the project so agents can judge compatibility, capacity, and resource limits from evidence rather than assumptions.

## When to Record

- When initializing a project or its execution environment, record the hardware baseline and a current resource snapshot in `.Project/00001_STATUS.md`.
- At the start of work in an established project, refresh the current resource snapshot.
- Refresh the baseline only when the underlying hardware or exposed virtual hardware changes. Preserve the previous baseline and date in a linked Log or Report.
- Refresh resource measurements before and after resource-intensive builds, training, or data processing when the information affects the task.

## Hardware Baseline

Record what is actually exposed to the project, including:

- CPU: manufacturer/model, architecture, core/thread count, and any visible quota or limit.
- RAM: installed or exposed capacity and any container/VM limit.
- Disk: device or volume, type when known, total capacity, workspace filesystem, and capacity available to the project.
- GPU: each visible model, memory, driver/runtime version, and any assigned quota or partition.
- Network: available interfaces or connection type, link speed/bandwidth when measurable, and relevant egress or isolation limits.
- Other project-relevant devices: for example NPU, accelerator, external storage, or specialized hardware.

Identify whether each value describes physical hardware, a virtual machine, a container, or a quota. Do not present a virtualized limit as the host's physical specification.

## Current Resource Snapshot

For each measurement, record the timestamp, value, unit, scope, and evidence source:

- CPU utilization or load and available quota.
- RAM used and available.
- Disk usage and free space on the filesystem containing the project and build outputs.
- GPU utilization and memory use for each visible GPU, when available.
- Network connectivity and utilization or available bandwidth, when measurable.
- Status of any additional device used by the project.

Use the operating system or project environment's available inspection tools. Record the command or source where practical. If a value cannot be observed, write `unknown` with the reason; never estimate or infer it.

## Privacy and Change History

- Do not record credentials, tokens, private keys, or secret network configuration.
- Do not record IP or MAC addresses unless explicitly required by the project and approved for documentation.
- Preserve dated baseline changes and link them to the corresponding Log or Report.
- Project-specific hardware fields may be added to `.Project/00001_STATUS.md` without changing this common schema.
