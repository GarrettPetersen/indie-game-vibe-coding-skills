# Architecture checkpoints

Use these checkpoints before content makes a foundational choice expensive.

## Renderer choice

Record the maximum representative scene, not an average screenshot:

- visible interactive/animated objects and frames per object;
- transparent, masked, lit, shadowed, or refracted layers;
- terrain/world extent and camera zoom range;
- text labels and UI compositing;
- render-target and post-processing needs; and
- lowest intended browser/device.

Build one stress scene containing the expected interaction of systems. A
benchmark of isolated sprites will not reveal overdraw, sorting, masks, text,
or upload stalls. Record CPU preparation, GPU/draw submission, asset decoding,
and worst-frame time separately.

Prefer DOM/CSS or SVG when accessibility, rich text, document flow, or a modest
board-like interface is central. Prefer Canvas for genuinely modest custom 2D
workloads and fast iteration. Prefer a GPU path when batching, masks, lighting,
huge layers, or high object counts are core rather than hypothetical. If using an engine, verify its web export,
loading, input, localization, save, and desktop-wrapper behavior with a real
build before committing.

## Domain boundary

The simulation should be runnable without a renderer. Favor pure operations
for eligibility, scoring, state transitions, migrations, and deterministic
selection. Rendering may consume snapshots and maintain rebuildable caches; it
must not become the authority for game facts.

Define canonical IDs for every durable entity at creation. Search every
producer and consumer when introducing an entity type: runtime state, saves,
quests, events, UI selection, telemetry, generated indexes, tests, and content
tools. Reject duplicate IDs and unresolved references at construction or load.

## Worker memory

Offloading work can reduce frame time while increasing memory pressure. Set a
budget for the worker and its host on representative low-memory hardware.
Account for live state, queued requests and responses, and simultaneous copies
during serialization, result application, reset, and worker replacement.

- **Send the data the job reads.** Keep rendering geometry, inactive domains,
  and player history out of a simulation worker unless the simulation uses
  them. A route simulation might need endpoint IDs and distances while the
  renderer holds the geometry. Initialize stable indexes once per worker
  lifecycle. Return changed domains or records when full snapshots become
  expensive. Apply deltas only to their matching revision. Transfer large
  buffers when the receiver can take exclusive ownership.
- **Bound what can grow.** Give caches, history windows, queued requests, and
  in-flight messages explicit limits and lifetimes. Release obsolete snapshots
  on reset or cancellation. Apply backpressure when the worker falls behind
  and coalesce only work that newer requests supersede. Keep durable history
  with its authoritative owner and preserve any history the simulation needs.
- **Contain worker failure.** Preserve the last committed state and invalidate
  the failed worker's pending jobs. If the game can safely continue, degrade
  the affected subsystem locally. Retry only bounded, repeatable work from a
  known state. Smaller chunks help when the failing allocation is temporary
  work per chunk. Shrink retained state or the message itself if it cannot fit.
  Apply results at validated commit points so an interrupted job cannot
  duplicate transactions or persist a partial mutation. Discard stale results
  from a replaced worker. A host-process exit may prevent recovery or
  telemetry altogether.
- **Exercise realistic peaks.** Use a large or long-running save, a backed-up
  queue, and repeated resets or replacements. Measure steady-state and peak
  memory where available, along with payload sizes and outstanding job counts.
  Avoid copying or stringifying whole messages for production diagnostics.
  Verify that optimized runs produce the same authoritative results and that
  an injected worker failure preserves the last valid save. Report bounded
  failure context such as job type, payload size estimate, and queue depth.

## Platform boundary

Define narrow services for storage, achievements, activity, window lifecycle,
store APIs, and file export. Provide browser and desktop implementations behind
the same contract. Keep unsupported features explicit rather than returning a
plausible fake success.

## Asset boundary

Keep authored sources separate from generated outputs. Give build tools a
deterministic input manifest and validate output dimensions, IDs, required
variants, and provenance. A generated file checked into source control should
still be reproducible.

## Review triggers

Revisit architecture when measured evidence crosses a recorded threshold:

- representative worst-frame time misses the device budget;
- loading or memory exceeds the deployment target;
- a platform adapter leaks into domain modules repeatedly;
- save migrations cannot express a content change cleanly; or
- localization/input requirements require duplicated presentation paths.

Do not schedule a rewrite merely because a different technology is fashionable.
