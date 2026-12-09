# BlueGecko Performance Architecture

BlueGecko is an engine-level effort to make Gecko more memory- and energy-efficient while preserving web compatibility, security boundaries, and responsiveness.

## Engineering rules

1. Measure before optimizing. Every implementation change must identify a workload, a baseline, and a repeatable comparison.
2. Optimize causes, not symptoms. Do not impose arbitrary memory caps, disable web features, or hide resource use by moving it elsewhere.
3. Preserve correctness and isolation. Process-model changes must retain site isolation, sandboxing, origin boundaries, and crash containment unless a separately reviewed design proves an equally strong guarantee.
4. Keep changes small. Each change should have a narrow scope, focused tests, and a clear rollback path.
5. Prefer upstreamable changes. Keep BlueGecko-specific behavior isolated where practical and document intentional divergence from Mozilla.

## Measurement dimensions

Track these separately; do not collapse them into a single score:

- Memory: private working set, proportional set size where available, peak memory, per-process memory, allocation rate, and memory retained after navigation or tab closure.
- CPU and energy: CPU time, wakeups, timer activity, background task activity, and platform energy measurements where available.
- Responsiveness: startup, navigation, input latency, animation smoothness, and recovery after memory pressure.
- Correctness: Gecko test suites, web-platform tests, browser-chrome tests, security tests, and representative real-world site compatibility.

## Initial investigation order

1. Establish reproducible desktop workloads and record the current unmodified baseline.
2. Map process roles, process selection, process lifetime, and cross-process communication.
3. Map major memory owners and retention paths across DOM, JavaScript, layout, graphics, networking, and caches.
4. Map background work and wakeup sources for foreground, background, and idle tabs.
5. Select one measured bottleneck and implement one narrowly scoped change.

## First implementation gate

Do not change process counts, process isolation policy, allocator behavior, cache limits, or tab-discard policy based on assumptions alone. First produce measurements and a subsystem-level design that explains expected benefits, trade-offs, failure modes, and tests.

## Benchmark record template

For each experiment, record:

- Revision and build configuration
- Operating system, hardware, and power mode
- Exact workload and steps
- Warm-up and repetition count
- Memory measurements per process
- CPU time and wakeups
- Responsiveness and correctness results
- Before/after comparison, variance, and known limitations

## Initial subsystem inspection: cycle collector

The first source-level inspection is focused on `xpcom/base/nsCycleCollector.cpp`.

### Structures observed

- The main-thread nursery purple buffer is a process-global fixed array of 2,048 entries. Each entry stores three pointers; on a 64-bit build this is approximately 48 KiB of process-lifetime storage.
- The cycle-collector graph uses edge blocks containing 16,384 pointer-sized entries. A block is allocated when the graph builder needs more capacity; on a 64-bit build the pointer array alone is approximately 128 KiB per block.
- The graph's dynamically allocated storage is included in the `explicit/cycle-collector/graph` memory report.
- The regular purple-buffer storage is included in `explicit/cycle-collector/purple-buffer`. The separate process-global nursery array is not included in the `mPurpleBuf` size calculation, so that reporter alone does not account for the full purple-buffer-related footprint.

### Existing observability

- `nsCycleCollector::CollectReports` exposes collector-object, graph, and purple-buffer memory reports.
- Cycle-collector profiler markers and Glean telemetry already record collection slices, pause durations, total collection time, and forget-skippable timing.
- `MOZ_CCTIMER` enables cycle-collector timing output.

### Next measurement, not a tuning change

Record the three explicit cycle-collector reports during repeatable workloads: idle startup, one active content-heavy tab, several tabs with repeated navigation, and after closing those tabs and allowing collection to finish. Correlate the reports with cycle-collector profiler markers and process memory. Specifically determine whether graph allocations return to zero while idle, how the dynamic purple buffer grows and compacts, and whether the fixed nursery array's roughly 48 KiB baseline is material relative to the process footprint.

Do not change the nursery capacity or edge-block size until those measurements show a real trade-off worth addressing. Any later change must retain cycle-collector correctness and be covered by focused tests.
