# Playbook: Optimize Ollama Cache and Performance

## Use when

Diagnosing or improving Ollama prefix-cache reuse, prefill throughput, KV-cache effectiveness, disk-cache behavior, accelerator placement, memory fit, or MTP generation throughput across one host or a fleet. Do not use this playbook for VS Code Chat inference-timeout tuning; use `how_to_optimize_vscode_and_ollama.md`.

## Load

`references/ollama_performance_optimizations.md` (sole authority for depth), the host's Ollama version, model digest and quantization, KV-cache configuration, MTP settings, runner lifecycle, and any existing telemetry. Preserve host-owned credentials and configuration.

## Required behavior

Distinguish theoretical reusable prefix from actual reused tokens; never convert a missing `prompt_eval_cached_count` to zero. Apply structural optimizations in reference order, run each optimization's verification test, and record pass/fail evidence. Record remaining blockers without claiming unsupported success.

## Procedure

1. Read the reference in full; it owns metric definitions, telemetry fields, fingerprinting rules, diagnostic classification, and the benchmark suite.
2. Identify the actual host, provider version, model, KV configuration, and workload before changing anything.
3. Apply the structural optimizations in reference order. Preserve host settings; never overwrite host-owned configuration.
4. Capture a matched baseline. Verify the backend and memory budget, test placement with the intended cache and drafting policy, then isolate paging, quantization and scheduling costs using the reference’s hardware experiments.
5. Search MTP last for each model, device, backend and context. Screen cold and resident behavior separately, repeat the leading two configurations, and compare both with the relevant control on representative production work. Verify the selected default through the ordinary endpoint.
6. Run each optimization's verification test and record the result. Do not report a pass without the referenced evidence.
7. Report the result, the exact remaining blocker, and whether the gap is a software defect, configuration mismatch, or normal memory pressure.
