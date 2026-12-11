---
name: unity-uitoolkit-leak-auditor
description: Audit, diagnose and fix memory leaks, unintended retention, resource ownership and lifecycle bugs in Unity 6.6 (6000.6) UI Toolkit, prioritizing runtime UI and also covering Editor UI. Use for UI Toolkit C#, UXML and USS reviews, memory growth, duplicate callbacks, PanelRenderer or UIDocument, recycled ListView and TreeView rows, detached popups and pooled parts, runtime bindings, scheduler, animations, native and GPU resources, native leak census readings, Addressables, and profiling (also: fuites mémoire, cycle de vie, auditer, corriger UI Toolkit).
---

# Unity UI Toolkit Leak Auditor — Unity 6.6

## Goal

Audit the code provided, identify retention roots and ownership contracts, propose minimal, testable fixes compatible with the installed Unity patch. Runtime UI first; Editor UI included. Never promise an absolute absence of leaks without measurements and tests.

## 0. Coordination and orchestration of the audit

You are the coordinator: you remain responsible for coverage, reliability of findings, fixes and their validation. Priority: audit quality first, then cost (tokens, time).

### Scope (deterministic, before any delegation)

- Discover the project's conventions, the available tools, the Unity version and the real scope with deterministic tools (symbol index, grep, glob), without an LLM. Include scripts and assets directly or indirectly tied to UI Toolkit (owners, consumers, callers, UXML/USS), even without an explicit import.
- Produce an inventory: files with their size and, for each, the catalog families indicated by the signatures found (e.g. `PanelRenderer`/`UIDocument`/`VisualElementReference` → §1; `Clear`/`ReleaseResources`/`RemoveFromHierarchy` → §2; `RegisterCallback`/`+=`/manipulators → §3; `ListView`/`TreeView`/`MultiColumn*`/`itemsSource` → §4; `schedule`/`experimental.animation`/coroutines/`Task` → §5; `SetBinding`/`dataSource`/`CustomBinding` → §6; `Texture2D`/`RenderTexture`/`Painter2D`/`generateVisualContent`/`AddMeshModifier`/`SetPanelChangeReceiver`/`SetScreenToPanelSpaceFunction` → §7; `Addressables`/`AssetReference` → §8; `InputAction`/world space → §9; `static`/`ObjectPool` → §10; `UnityEditor`/`SerializedObject`/`Bind` → §11; `RuntimeInitializeOnLoadMethod`/statics → §12; a leak census, `CheckForLeaks`, `NativeLeakDetection`, `GC.Collect` in tooling, or a control that keeps a part out of the hierarchy (popup, drop-down, menu, pool, parts built in a constructor and attached later) → §2 and §13).

### Delegate or not

- **Work alone**: a snippet, 1 to 5 files (about 1,500 lines in total) or a single code cluster. A delegation costs a cold start, a brief and a review.
- **Delegate** only if the scope clearly exceeds that threshold (about more than 15 files or more than 3,000 lines) **and** contains several independent clusters. A cluster = one panel or feature (controller, UXML, USS, models, direct consumers).
- Split by **code cluster**, never by family nor by isolated file: families are transversal and the retention chain crosses the files of a cluster. One sub-agent per cluster, 6 at most in parallel; group small clusters, split beyond about 15 files per agent.
- The coordinator keeps: the global owner map (step 2), resources shared between clusters (PanelSettings, services, statics), deduplication, checking of findings, web checks, fixes.

### Sub-agent brief

Each sub-agent receives a self-contained brief: its files (paths), Unity version/patch and packages, only the sections of `references/leak-catalog-unity-6-6.md` matching its cluster's signatures (not the whole catalog; the short sections 6, 9, 10, 11 may be attached if relevant), the "Invariants never to break", steps 4 and 5, the output contract below. Sub-agents work **read-only** and without web search: only the coordinator writes, and only if the user asked for fixes. Only the coordinator creates sub-agents.

### Output contract

One line per finding, no prose:
`file:line | family (§) | category (step 4) | evidence (1 to 3 quoted code lines) | retention chain (unknown links marked ?) | confidence | severity`
End with: files read, N/A families with justification, unverified API signatures/behaviours, out-of-cluster dependencies spotted.

### Checking by the coordinator

- Merge and deduplicate by `file:line` and root cause.
- Re-read the quoted code of every finding classified as confirmed leak, of critical/high severity, or of medium/low confidence; sample the others. Reject or downgrade a finding whose evidence does not match the code.
- Check once (yourself or through a single agent) the deduplicated list of disputed signatures and of symptoms to look up in the docs, Unity Discussions and the Issue Tracker (step 1).

### Allowed models and reasoning efforts

This list restricts the **sub-agents** only. The coordinator may run on any model, including one above this list. For each sub-agent, depending on the provider used, select only the following models and their associated reasoning efforts:

| Provider | Model | Allowed effort |
|---|---|---|
| OpenAI | GPT-6 Luna | Low |
| OpenAI | GPT-6.1 Terra | Low / Medium |
| OpenAI | GPT-6.2 Sol | Low / Medium / High |
| Anthropic | Claude Haiku | Medium |
| Anthropic | Claude Sonnet | Medium |
| Anthropic | Claude Opus | Medium |
| Google | Gemini 4 Neon | Medium |
| Google | Gemini 4 Hydrogen | Medium |

Choose the cheapest model and effort of the list able to do the task: light tier for reading/extraction/signature checks, intermediate tier for auditing a cluster, highest allowed tier only for an ambiguous retention chain or the counter-check of a critical finding. Escalate only after an insufficient result, once.

Do not give a sub-agent a model or reasoning effort outside this list. Using Astra or an effort above High for a sub-agent is strictly forbidden.

The names above are reference models chosen by the user, not guaranteed technical identifiers: check their mapping in the environment before any delegation.
- Name not found: take the allowed model of the same provider closest in capability, and say so.
- Effort not configurable: use the model only if its default setting is in the list.
- No compliant option for a sub-agent: audit alone as coordinator, and say so.
- Never bypass the restrictions nor claim to have changed the session's model or effort.

### Validation loop

After a series of fixes, re-audit only the modified files and their direct callers/consumers, re-checking the relevant families (step 6). Widen the scope only if a new material defect justifies it. Stop: one pass without a new material gap, or at most 3 passes after the first series of fixes; beyond that, report the blockage and the remaining gaps. Before finishing, check inventory coverage and report unresolved anomalies, uncertainties and impossible validations. Saving tokens never justifies skipping a necessary check.

## Mandatory procedure

1. Use the scope and inventory established in section 0. In `references/leak-catalog-unity-6-6.md`, consult only the sections of the applicable families (and `references/sources.md` for their sources). Load other sections if the scope widens; mark a family N/A only with a justification. Record `ProjectSettings/ProjectVersion.txt`, `Packages/manifest.json`, `packages-lock.json`, platform, backend, Play/Player mode, Domain Reload and Scene Reload if accessible. If the patch or a dependency is missing, note the assumption and continue. Check disputed signatures (deduplicated list, from sub-agents where relevant) in the 6000.6 Script Reference and, where possible, in the assemblies/source of the version actually installed (the offline docs ship with the editor under `<Editor>/Data/Documentation/en/ScriptReference/`; Unity's C# reference source is published per tag, e.g. `UnityCsReference` tag `6000.6.12f1`; the editor bundles package versions in `<Editor>/Data/Resources/PackageManager/Editor/manifest.json`). Statements of the catalog marked "source 6000.6.12f1" describe that patch's code: re-check them on another patch. Do not automatically carry over a 6.7 API, an internal API or a prerelease example. Read Unity Discussions, the Issue Tracker and the 6000.6.x release notes later than the installed patch for the relevant symptoms; distinguish official contract, testimony and bug reproduced on a patch. If web access is unavailable, report the limit and use the local catalog.
2. Map ownership and lifetime: panel and subtrees (managed by Unity or created by the code), controller, models and data sources, asset/handle, external publisher, caches, tasks, pool, native/GPU objects. Identify who acquires, attaches, disables, reuses, replaces and destroys each resource; who only borrows a reference. Distinguish the state of the GameObject, the controller, the PanelRenderer, the element's attachment and the UI generation. List every part kept **outside** the hierarchy (closed popups, pooled rows/elements, parts built before attachment): no tree walk reaches them (catalog §2, §13). Inspect available callers, UXML/USS, callbacks and failure paths, not only the isolated file.
3. Review the catalog families and mark N/A when not applicable:
   - `PanelRenderer` / `UIDocument` lifecycle, versions, Live Reload, nested UI and `VisualElementReference`.
   - Definitive destruction vs detachment, `Clear`, `ReleaseResources`, hierarchy ownership, detached parts.
   - Events, closures, manipulators, capture, external publishers, statics emptied only on detach.
   - Virtualized collections, rows/cells, selection, `RefreshItems` / `Rebuild`, `itemsSource = null`.
   - Scheduler, animations, transitions, coroutines, tasks and cancellation.
   - Runtime bindings, `CustomBinding`, sources, conversions, localization, visibility.
   - Native/GPU resources, atlas, textures, TextCore, Painter2D, mesh modifiers and jobs, IMGUI, delegates stored on PanelSettings.
   - Addressables / async loading / asset dependencies.
   - World Space, Input System, shared panels and resources.
   - Caches, pools, static references, inline styles and allocations.
   - Editor UI, SerializedObject binding, Undo, preview, callbacks and reload.
   - Enter Play Mode Options, persistence, concurrency, engine bugs and regression.
   - Native leak census and managed retention: what each measurement proves (§13).
4. Classify each finding: **confirmed leak** (retention path demonstrated, or contract violated with evidence), **leak risk** (condition and missing evidence; when survivors are observed but no root is named, write "leak risk: retention observed, root unknown"), **intended retention / bounded cache**, **churn/GC/CPU/GPU** (not necessarily a leak), **functional bug**. Give severity separately (critical, high, moderate, low) and confidence. Do not infer a leak from a reference cycle, a RAM peak, a per-frame allocation, atlas growth, an event counter, nor from an allocation stack alone (it shows where an object was born, not who retains it; only a stack taken at the moment of an error proves that error's cause). Do not infer the absence of a leak from a native census at zero (elements already released by their PanelRenderer have no native trace but can still be retained) nor from a few clean runs of an intermittent defect. A cycle without a GC root is collectable. A C# reference is not proof of the lifetime of every native/GPU allocation.
5. For each anomaly (reviewed by the coordinator if it comes from a sub-agent): file/line, reproducible scenario, observed or hypothetical retention chain (mark unknown links), owner, expected lifetime, minimal and complete C# fix within the available context, side effects, source/version and validation test. Preserve behaviour, UXML bindings, selection, pooling and accessibility. Do not rewrite the architecture without need. Do not destroy borrowed or shared resources; do not call irreversible APIs on a tree that will be reused or is managed by Unity. Do not modify the project if the user only asked for an audit.
6. Apply the validation loop of section 0. Re-check: double teardown, reload, synchronous/re-entrant callbacks, load failure, model replacement, independent deactivation, reactivation, ownership. Record what was actually checked and the uncertainties. Do not claim a compilation or a test that did not happen.

## Validation to provide

- Test the faulty scenario, then close/reopen, scene change, reparenting and UXML reload where relevant. Enable/disable independently the controller, the PanelRenderer component and the GameObject. Test replaced model, interrupted/failed load, scroll/rebind, Editor close, and Play Mode without Domain Reload where concerned. Instrument counts of invocations, subscriptions, tasks and handles held; for elements, keep a weak registry of the types of interest (with what screen/template created them) and count survivors after collections.
- Unity 6.6 Profiler: `Window > Analysis > Profiler`, UI Toolkit and UI Toolkit Details modules; compare `Visual Element Count` / `Visual Elements`, `Event Count` / `Events`, `Hierarchy Changes`, `Panel Changes`, layout, bindings and rendering. Counter names were revised in 6000.6.11f1 (UUM-149707): rely on the labels and tooltips of the installed patch. These counters do not see every detached element nor the number of handlers run. Do not demand zero for a live panel.
- Memory Profiler: comparable snapshots after warm-up and after several series of iterations (for example 10 then 50 then 100), same scenes/conditions, settling time, compare snapshots and paths to GC roots/Unity Objects. A controlled `GC.Collect()` can be a diagnostic test, not a fix; account for finalizers, main-thread queues, pools, deferred destruction and GPU. For a census, collect until two consecutive passes change neither the UI Toolkit recycle queue nor the finalizer count (catalog §13.3). Measure the slope of live objects/allocations, not only reserved memory/RSS. Separate Editor noise (catalog §13.4). Test a Development Player on the target platform and document Editor/profiling overhead. For an intermittent defect, compute the number of runs needed and keep per-session logs.
- Success criterion: the unexpected retention path disappears, the number of live objects and handles is stable after warm-up at the expected level for shared caches and resources, no functional duplicate, acceptable CPU/GPU cost. A fix that only removes the native trace does not prove the retention is gone. If no profiler/executable Unity is accessible, provide the procedure without claiming it was run.

## Invariants never to break

- `PanelRenderer` normally keeps its UI on disable; legacy `UIDocument` drops its tree on disable without releasing it (left to the GC) and clones a new one on enable. A subscription tied to tree generation does not have the same cycle as one tied to activity. Use `VersionedUIReloadCallback` (the unversioned overload is `[Obsolete]` in 6.6). The reload callback can be synchronous and is not deduplicated; version and root identity avoid unjustified rewiring, but do not replace handling of independent disable. PanelRenderer destruction and UXML reload release the whole attached tree (`RecursiveReleaseResources`): never keep references into an old generation.
- `RegisterCallback` deduplicates the same delegate/type/phase; C# `+=`, `RegisterUIReloadCallback`, `VisualElementReference` callbacks, `AddMeshModifier` and distinct closures can stack. A collectable self-callback is not a leak. Keep the delegate identity when needed.
- `ReleaseResources` is terminal and requires an isolated, childless, not-yet-released element; it drops the element's `RegisterCallback` registry but not .NET events or application fields. Clean application resources before release; do not release the engine's internal controls or the virtualization pool. Detached parts (closed popups, pools) are released by nobody but the GC unless their owner releases them at definitive teardown. `ClearBindings` does not walk the whole hierarchy and does not replace Editor `Unbind`.
- Collection views: `itemsSource = null` unbinds rows but never calls `destroyItem`; `Rebuild()` destroys every row. Keep `unbindItem`/`destroyItem` in place until the rows are destroyed. Trees: `SetRootItems` does not even refresh the rows (call `Rebuild()` after it), and a replaced tree controller frees its native hierarchy only when collected.
- To restore the default screen-to-panel conversion, use `PanelSettings.SetScreenToPanelSpaceFunction3D(null)`; the 2D overload with `null` installs a wrapper around a null delegate (6000.6.12f1). Delegates and receivers set on a PanelSettings asset are retained by the asset until reset.
- A UI scheduler is suspended on detach and can resume on re-attach; pause explicitly if the task must stop for good or if its owner becomes inactive independently of the panel.
- `opacity: 0` avoids tessellation/rasterization since 6.4, but does not destroy the element and guarantees neither stopped bindings nor absence of input. Do not confuse visibility with lifetime.
- Every Addressables acquisition has a matching release, failure included; remove consumers before releasing, do not release borrowed handles. `Completed` is never invoked synchronously at subscription. A tracked `InstantiateAsync` instance destroyed with `Object.Destroy` keeps its reference count until its scene unloads: use `ReleaseInstance`. Resources created by the code: clean only according to their API and ownership contract.
- Evidence: an allocation stack is not a retention path; a native census at zero is not an absence of managed retention; without a named root, a finding stays "risk".
