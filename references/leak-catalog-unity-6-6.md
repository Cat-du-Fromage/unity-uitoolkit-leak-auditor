# UI Toolkit audit catalog — Unity 6.6 (6000.6)

Documentation revision: 11 December 2026. Target: 6000.6.x, Runtime UI first. This catalog is a diagnostic guide, not an exhaustive list of every Unity bug. The examples are proposed patterns, not official excerpts nor compiled tests. Check package versions (Addressables, Input System, Localization, Memory Profiler) independently of the engine version. [D…] links are documentation references; [F…] forum discussions; [I…] tickets; [S…] reference source. See `sources.md`.

Statements marked "source 6000.6.12f1" were read in Unity's C# reference source (`UnityCsReference`, tag `6000.6.12f1`, file and line given). They describe the code of that patch, not a documented contract: re-check them on another patch before relying on them for a fix.

## 1. Runtime lifecycle: PanelRenderer and UIDocument

### 1.1 PanelRenderer

Introduced in 6.5, `PanelRenderer : Renderer, IPanelComponent` is the successor of `UIDocument`. Access to its tree goes through `RegisterUIReloadCallback` (no public `rootVisualElement` property on PanelRenderer; public members in 6.6: `panelSettings`, `visualTreeAsset`, `parentUI`, `position`, `pivot`, `pivotReferenceSize`, `worldSpaceSize`, `worldSpaceSizeMode`, `FindPanelRenderer`, `RegisterUIReloadCallback`, `UnregisterUIReloadCallback`). In 6.6, use the delegate `VersionedUIReloadCallback(PanelRenderer panelRenderer, VisualElement rootElement, int version)`: the `UIReloadCallback` overloads (no version) carry `[Obsolete]` in 6.6 (source 6000.6.12f1 `PanelRenderer.bindings.cs` l.124, 157, 198) and are announced as removed in 6.7 — report their use as migration debt. The callback is invoked immediately on registration if the root exists **and is attached to a panel** (`rootVisualElement.panel != null`, l.183-192), then on each reload; registration is a `+=` without deduplication: registering the same delegate twice = two invocations per reload. The version changes only on an actual reload (Clear + re-clone of the UXML) and stays the same across repeated disable/enable. Remove the same delegate with `UnregisterUIReloadCallback`. [D1–D3, F1, S1]

- Disabling the PanelRenderer normally removes its UI from the active hierarchy without destroying the tree; re-enabling reuses that tree. Destroying the component already releases its descendants' resources: `OnPanelRendererCleanup` unloads the `VisualElementReference`s, then `ReleaseRootVisualElement` does `root.Clear(RecursiveReleaseResources)` + `root.ReleaseResources()` (source 6000.6.12f1, `PanelRenderer.bindings.cs` l.475-488, 731-739). A UXML change (new reference or reimported content) likewise releases the old root before cloning a new one (l.559-574): any reference kept on the old tree then points to `resourcesReleased` elements, and modifying them throws `InvalidOperationException`. Consequence for the audit: only elements **outside** the attached tree (closed popups, detached parts, pools, never-attached elements) escape this release (see §13). Do not clear the engine's root on disable, nor manually release its internal controls.
- Separate UI generation, controller activity and panel attachment. A `MonoBehaviour.OnDisable` does not fire just because the neighbouring Renderer is disabled. Conversely, disabling the controller alone does not detach the UI. If an interaction must only be allowed when both are active, handle both conditions. An `AttachToPanelEvent` is not a destruction notification; a reparenting within the same panel may not cause a panel change. Do not assume the order between reload, attach and detach.
- A reload callback can report the same generation. Test root identity and version; invalidate the guard when the wiring is removed. If wiring is kept while disabled, check that its handlers do not trigger an action forbidden for an inactive controller. On a real replacement, remove subscriptions to the old tree if it is still usable; do not modify an element that is already `resourcesReleased`. The forum (6.5) reported double invocations and accumulation of code-created content; the 6000.6.0 release notes declare them fixed (UUM-139973 double call when entering Play Mode, UUM-139975 accumulation solved by the version, UUM-146174 callback not fired when the GameObject is reactivated). Keep the version/identity guard: it is the documented contract, not just a workaround.
- Before 6000.6.0, the callback could receive a detached root (`root.panel`/`root.parent` null, UUM-142211, fixed in 6000.6.0). On a final 6.6 patch, do not treat this as a presumed cause; if the code depends on the panel, revalidate it or defer to `AttachToPanelEvent`. Other lifecycle fixes in 6000.6.0: UUM-146244 (InvalidOperationException if the PanelSettings was destroyed first), UUM-147875 (PanelRenderer not reinserted after a disable in Awake), UUM-136718 (fake-null when the GameObject is deleted), UUM-141111 (rendering despite a disabled parent GameObject). Disabling the last PanelRenderer/UIDocument of a PanelSettings may dispose the associated panel: do not cache an `IPanel`/`panel.visualTree` beyond the generation, re-read it in the callback. [F1, F9]
- If C# elements are added in the callback, do not stack them on every notification. Only remove elements the controller owns. Do not keep a `VisualElement` or a `VisualElementReference` resolved against an old generation; revalidate references after reload. For `VisualElementReference` / `VisualElementReference<T>` (source 6000.6.12f1, `Referencing/VisualElementReference.cs`, `Referencing/VisualElementReferenceProvider.cs`) [D17, S1]:
  - `RegisterReferenceResolvedCallback(Action<VisualElement>)` (or `Action<T>` on the generic type) invokes the callback immediately if the reference is already resolved; `RegisterReferenceUnloadedCallback` never invokes it on registration. Both do a `+=` without deduplication (l.141-153): registering the same delegate twice = two invocations; do not re-register on every reload.
  - The "unloaded" callback receives the previous value, which can be `null`: `SetReference` calls it on every path or renderer change, even when nothing was resolved (l.79-100, 180-184), and so does `Dispose`. A teardown handler must tolerate `null`.
  - The `PanelRenderer` keeps the reference only through a **weak** `GCHandle` (provider, l.66): it does not retain it. It is the reference that strongly retains the resolved element (`m_LoadedValue`) and the registered delegates (hence their targets); its owner (often a MonoBehaviour field) is the root to examine. When the PanelRenderer is destroyed or the UXML reloads, `UnloadReferences` invokes the "unloaded" callbacks **before** the recursive release of the old tree (`PanelRenderer.bindings.cs` l.475-488, 564-574).
  - `IDisposable` is implemented **explicitly** (l.29, 236-249): call `((IDisposable)reference).Dispose()` or use `using`. `Dispose()` removes the reference from the provider, invokes the "unloaded" callbacks, then forgets the resolved value; it does **not** clear the callback lists (unregister them yourself, before or after depending on whether you want that last "unloaded" call). The finalizer calls `Dispose(false)`, which does nothing: the dead weak entry is only pruned at the provider's next resolve/unload (l.134-171). Unity's own comment says so: not disposing does not leak, disposing avoids a dead entry. Only dispose a reference you own, not a borrowed or still-needed one.
  - Unregistering the last callback also removes the reference from the provider (l.155-164): it will not be resolved again until a callback is registered again.
  - A non-serialized `VisualElementReference` field in a MonoBehaviour can keep a stale reference between Play Mode sessions (behaviour described as "by design", tied to serialization): mark it `[NonSerialized]` or reset it explicitly. [F9] For nested UI, check the actual owner of the panel and do not clean another component's content.
- `sortingOrder` is inherited from `Renderer` (int), versus float for UIDocument. `PanelRenderer.FindPanelRenderer(VisualElement)` (returns the closest PanelRenderer containing the element, or null) is documented in the 6000.6 Script Reference and present in the 6000.6.12f1 source (`PanelRenderer.bindings.cs` l.400-409), although the forum summary lists it under 6.7; do not carry over other 6.7 additions.

**Example: subscription tied to controller activity, rewired on each enable, existing UXML source.** The button can only act if the controller, the Renderer and the attachment are all active. External events tied to the view's real activity must additionally be handled on attach/detach (section 3); this example creates none. For an all-C# UI, create an owned sub-root and reuse or remove it explicitly.

```csharp
using UnityEngine;
using UnityEngine.UIElements;

[RequireComponent(typeof(PanelRenderer))]
public sealed class HudController : MonoBehaviour
{
    private PanelRenderer rendererUI;
    private VisualElement root;
    private Button button;
    private int version;
    private bool wired;
    private bool registered;

    private void OnEnable()
    {
        rendererUI = GetComponent<PanelRenderer>();
        if (registered) return;
        registered = true; // before the possibly synchronous callback
        rendererUI.RegisterUIReloadCallback(OnReload);
    }

    private void OnDisable() => Teardown();
    private void OnDestroy() => Teardown();

    private void OnReload(PanelRenderer renderer, VisualElement newRoot, int newVersion)
    {
        if (!registered || !isActiveAndEnabled) return;
        if (wired && ReferenceEquals(root, newRoot) && version == newVersion) return;
        Unwire();
        if (newRoot == null || newRoot.resourcesReleased) return;
        root = newRoot;
        version = newVersion;
        button = root.Q<Button>("play-button");
        if (button != null) button.clicked += OnPlay;
        wired = true;
    }

    private void Unwire()
    {
        if (button != null && !button.resourcesReleased) button.clicked -= OnPlay;
        button = null;
        root = null;
        wired = false;
    }

    private void Teardown()
    {
        if (registered)
        {
            registered = false;
            if (rendererUI != null) rendererUI.UnregisterUIReloadCallback(OnReload);
        }
        Unwire();
        rendererUI = null;
    }

    private void OnPlay()
    {
        if (!isActiveAndEnabled || rendererUI == null || !rendererUI.enabled ||
            root == null || root.panel == null) return;
        // Business action.
    }
}
```

Both placements are official in 6.6: the `RegisterUIReloadCallback` example and the migration manual use OnEnable/OnDisable (as above); the `PanelRenderer` page example and staff on the forum use Awake/OnDestroy. Alternative: register in Awake, unregister in OnDestroy, manage the wiring per generation (version guard). It suits a controller that stays the owner of the wiring even while disabled; external subscriptions and actions must still respect activity. Do not mix the two approaches. [D1, D2, F1]

### 1.2 Legacy UIDocument

The 6.6 manual describes it as obsolete, kept for existing projects. In source 6000.6.12f1 the class carries **no** `[Obsolete]` attribute (`GameObjects/UIDocument.cs` l.102-105: `[AddComponentMenu("UI Toolkit/Legacy/UI Document (UI Toolkit)"), ExecuteAlways, DisallowMultipleComponent]`, `[DefaultExecutionOrder(-100)]` so its `OnEnable` runs before user scripts' by default); only the nested `WorldSpaceSizeMode` member is obsolete as an error (l.309). Do not infer a compiler warning. Do not force a migration to fix an isolated leak. [D3, S1]

Lifecycle (source 6000.6.12f1, `UIDocument.cs`), and how it differs from PanelRenderer:

| Event | UIDocument | Audit consequence |
|---|---|---|
| `OnEnable` (l.468-499) | if no root: `RecreateUI()` clones the UXML into a **new** root and attaches it (l.821-911); otherwise re-attaches the existing root | each disable/enable cycle builds a new tree: controllers must rewire every time and drop references to the old one |
| `OnDisable` (l.1007-1024) | detaches the root from the panel (`PanelSettings.DetachPanelComponent` or the parent document), unregisters the Live Reload tracker, sets `rootVisualElement = null` | the old tree is **not** released (`Clear(RecursiveReleaseResources)`/`ReleaseResources` are never called): it is left to the GC, and its native style data and layout nodes come back only at finalization (§2). Any reference kept by user code (fields, closures, statics, external events) keeps the whole old tree alive. The panel itself may be disposed when the last component of its PanelSettings detaches (§1.1) |
| `OnDestroy` | none: destruction goes through `OnDisable` only | no explicit release on destruction either, unlike PanelRenderer (`PanelRenderer.bindings.cs` l.475-488) |
| `visualTreeAsset` / `sourceAsset` change, Live Reload (l.264, 1125-1142) | `RecreateUI()`: detach and drop the old root, clone a new one; on Live Reload, other enabled MonoBehaviours of the GameObject are disabled then re-enabled around it (l.1144-1173) | user `OnDisable`/`OnEnable` run on Live Reload: they must be idempotent and must release what they took on the old tree |
| What stays on the PanelSettings | the attached-component list entry while attached; the Live Reload tracker while enabled | nothing of the document is left on the asset after `OnDisable` |

Use `rootVisualElement` after initialization (the default execution order makes it available in user `OnEnable`), remove callbacks and stale fields on disable, and rewire to the new tree. If the UIDocument itself changes state independently of the controller, the controller must observe/look up the new generation. For a large UI that is toggled often, the old trees accumulate as garbage until collected: measure, and consider releasing subtrees the controller added and owns at definitive teardown (§2; do not release the document's root or its cloned UXML), or migrating to PanelRenderer, which keeps the tree on disable.

## 2. Detachment and explicit release

`Clear()` removes the direct children of `contentContainer`. `Clear(VisualElementClearOptions.Recursive)` recursively undoes descendant links; `RecursiveReleaseResources` also releases their reusable resources. These APIs exist since 6.5. `ReleaseResources()` is terminal: the element must be out of the hierarchy, childless and not already released, otherwise `InvalidOperationException` (three checks; a second call throws too). `resourcesReleased` detects that state. In the absence of explicit release, the GC/finalizer and main-thread queues normally release reusable resources. Returning to the internal pool does not mean RAM is returned to the OS immediately. [D4, F2]

What the code does (source 6000.6.12f1) [S1]:

| Path | Where | Effect |
|---|---|---|
| finalizer `~VisualElement()` | `VisualElement.cs` l.1970-1993 | if `!resourcesReleased`: queues the layout node (`LayoutManager.EnqueueNodeForRecycling`) and calls `ReleaseNativeResources(fromFinalizer: true)`; increments the internal counter `VisualElement.s_FinalizerCount` |
| `ReleaseResources()` | `VisualElement.cs` l.2023-2058 | checks above, then flag `Released`, node queued, class list returned, **callback registry disposed** (every `RegisterCallback` of the element is gone; .NET events and application fields remain), native resources released |
| `Clear(VisualElementClearOptions)` | `VisualElementHierarchy.cs` l.343-353 | acts on `contentContainer`; if that is not the element itself, only the content is cleared |
| `hierarchy.Clear(options)` | `VisualElementHierarchy.cs` l.813-910 | ignores `contentContainer`: removes the **physical** children; with `Recursive`, gathers the whole physical descendance (internal parts of composite controls included) and cuts parent links; with `RecursiveReleaseResources`, releases every descendant without checks. `DetachFromPanelEvent`s are sent during the operation (re-entrancy possible) |
| `LayoutManager.FreeNode` | `Layout/LayoutManager.cs` l.426-441 | where the node's computed style data is given back (`computedStyle.Release()`) |
| `Collect()` / `TryRecycleNodes()` | `LayoutManager.cs` l.400-412, 443-447 | drains the queue (`ConcurrentQueue`) at most 100 nodes per call; one node is also recycled each time a node is created (l.378-398) |

Who drains the recycle queue (source 6000.6.12f1; every caller of `Collect`, `TryRecycleNodes`, `FreeNode`, `EnqueueNodeForRecycling` in `Modules/UIElements` and `Modules/UIElementsEditor` was followed):

| Step | Where | What the source shows |
|---|---|---|
| enqueue | `VisualElement.cs` l.1980 (finalizer) and l.2044 (`ReleaseResourcesNoChecks`) → `LayoutManager.EnqueueNodeForRecycling` l.414-424 | the queue is a `ConcurrentQueue<UnmanagedDataHandle>` (l.215): enqueuing from the GC finalizer thread is thread-safe; the method is commented as safe even after the manager has shut down |
| drain, Player and Play Mode | `UIElementsRuntimeUtility.UpdatePanels` l.322-332 → `LayoutManager.SharedManager.Collect()` | called **before** the "no player panel" early-out (l.347-349): it runs even when no runtime panel exists, as long as `UpdatePanels` itself is called. `UpdatePanels` is installed as the native update callback in `UIElementsRuntimeUtility`'s static constructor (l.27-34, `UIElementsRuntimeUtilityNative.SetUpdateCallback`) and invoked by the native side through `UIElementsRuntimeUtilityNative.UpdatePanels`, `[RequiredByNativeCode]` (`Native/UIElementsUtility.bindings.cs` l.19-23) |
| drain, Editor | `UIElementsUtility.UpdateSchedulers` l.248-255 → `Collect()`, called by `RetainedMode.UpdateSchedulers`, `[RequiredByNativeCode]` (`Modules/UIElementsEditor/RetainedMode.cs` l.63-67) | Editor loop, independent of panels |
| drain, on allocation | `LayoutManager.CreateNodeInternal` → `TryRecycleSingleNode` l.378-398 | one queued node freed per node created, on whichever thread creates the node |
| final release | `LayoutManager.Shutdown` → `Dispose` l.180-191, 310-333 | at domain unload, every node still allocated has its style data released |

`FreeNode` itself takes no lock. On the thread of the drain:
- **Documented by Unity:** the Script Reference of `PlayerLoop.PreLateUpdate.UIElementsUpdatePanels` says it is the "Native Player loop system that updates runtime UI Toolkit panels", and `LowLevel.PlayerLoop` defines the Player loop as the updates that "run on every iteration of a Unity runtime application's main execution loop". The struct is declared in `Runtime/Export/PlayerLoop/PlayerLoop.bindings.cs` l.204-238 (inside `PreLateUpdate`, before `ScriptRunBehaviourLateUpdate`, l.225 and 235).
- **Missing link:** the reference source does not show that this player-loop system is what calls `UIElementsRuntimeUtilityNative.UpdatePanels` (the call is in native code); the name and description match, nothing more. The Editor entry (`RetainedMode.UpdateSchedulers`) has no documented player-loop or `EditorApplication` counterpart that was found.
- **Construction:** every `VisualElement` constructor calls a native binding, `UIElementsRuntimeUtilityNative.VisualElementCreation()` (`FocusController.cs` l.33-38, the `Focusable` base constructor; declared in `Native/UIElementsUtility.bindings.cs` l.59), which is not marked `IsThreadSafe` (unlike `UIRendererUtility.DebugIsMainThread`, `[NativeMethod(IsThreadSafe = true)]`, `Native/Renderer/UIRendererUtility.bindings.cs` l.168). Unity's bindings normally reject such calls off the main thread with a "can only be called from the main thread" exception; that check lives in generated native code, not in this source, so "elements are created on the main thread only, and so is the one-node recycle at creation" is **deduced from the binding convention**, not shown. No Unity manual page or staff statement on UI Toolkit threading was found (searches on docs, Discussions and the issue tracker); community answers say "treat UI objects as not thread-safe" (reported). If no native update runs (for example, the runtime callback is only installed once `UIElementsRuntimeUtility` has been initialized), the queue is drained only by node creation and at domain unload.

Consequences: detaching (`RemoveFromHierarchy`, a panel destroyed without release) gives nothing back; an element never attached, or detached without explicit release, gives back its style data and its node only at its finalization **and then** at the next draining of the queue. Style blocks are shared copy-on-write (`Style/StyleDataRef.cs` l.110-117): an element owns a block of its own only if it wrote an inline or computed style that differs from the shared block.

- `RemoveFromHierarchy()` is enough if the subtree is meant for the GC and is no longer retained; parent/child cycles are not a leak in themselves. A retained leaf can keep a large part of the connected graph. Demonstrate the actual path; do not assume the whole panel or all GPU objects are retained.
- For a toast, a page or an owned subtree abandoned for good: invalidate async operations and external subscriptions, clean models/bindings, tasks, captures and owned resources, then remove and optionally release the resources. Clean while the elements are still usable. `ClearBindings()` targets one element, not its whole descendance. `Clear()` goes through `contentContainer` and must not be used to blindly dismantle the internal children of a composite control or a ListView.
- **Detached parts**: a control that keeps a part outside the hierarchy (a closed popup or drop-down list, a menu panel, pooled elements, children built but not yet attached) is reached by no tree walk: neither by the PanelRenderer's release, nor by an application cleanup of callbacks/proxies that follows the attached hierarchy. Inventory these controls and require, at **definitive** teardown only, an explicit release: application callbacks/proxies first, then `part.hierarchy.Clear(VisualElementClearOptions.RecursiveReleaseResources)` and `part.ReleaseResources()`, guarded by `resourcesReleased`. Never on a simple detach of a part that will be reopened. If the teardown runs after the panel's release (the order of `OnDestroy` calls is not guaranteed), a walk no longer finds these parts because the panel has cut the links: keep a registry of the controls concerned (a weak list if the registry is static). After this release, any later `Open()` of the control must be a no-op or rebuild the part.
- Application references, .NET events and handles are not necessarily cleaned by the engine release. Do not present `ReleaseResources` as a universal `Dispose`. Never call it on a borrowed or recyclable element, or one owned by Unity (panel root, virtualization controls, etc.).

```csharp
// Contract: dedicated parent created by our code, children exclusively owned,
// no active loan/pool; application cleanup already done.
static void ReleaseOwnedPlainContainer(VisualElement container)
{
    if (container == null || container.resourcesReleased) return;
    // For a plain container whose contentContainer == itself.
    // For a composite control, let its owner manage its structure.
    container.RemoveFromHierarchy();
    container.Clear(VisualElementClearOptions.RecursiveReleaseResources);
    container.ReleaseResources();
}
```

For a composite tree: prefer detachment and GC if explicit release cannot be done without breaking the invariants. A root to be kept can release only its owned descendants. Handle callbacks fired during detachment (re-entrancy) before the terminal call.

## 3. Events, callbacks, closures, manipulators

### 3.1 Publishers and attach/detach

A model, singleton, service, static field, ScriptableObject, InputAction or event bus can retain a handler whose target is the controller/element. Conditional example: `GameEvents.ScoreChanged -> delegate.Target -> controller -> button -> parent -> subtree`. Demonstrate that the publisher is still alive while the controller should no longer be. An ordinary `VisualElement` has no `MonoBehaviour.OnDestroy`; attach/detach tie subscriptions to presence in a panel, not to a definitive destruction. [D5, F3]

```csharp
// PlayerModel is an application type; example of a model change.
public class HealthBarElement : VisualElement
{
    private PlayerModel model;
    private PlayerModel subscribedModel;
    private bool attached;

    public HealthBarElement()
    {
        RegisterCallback<AttachToPanelEvent>(OnAttach);
        RegisterCallback<DetachFromPanelEvent>(OnDetach);
    }

    public void SetModel(PlayerModel next)
    {
        Unsubscribe();
        model = next;
        Subscribe();
    }

    private void OnAttach(AttachToPanelEvent evt)
    {
        if (!ReferenceEquals(evt.target, this)) return;
        attached = true;
        Subscribe();
    }

    private void OnDetach(DetachFromPanelEvent evt)
    {
        if (!ReferenceEquals(evt.target, this)) return;
        attached = false;
        Unsubscribe();
    }

    private void Subscribe()
    {
        if (!attached || model == null || subscribedModel != null) return;
        subscribedModel = model;
        subscribedModel.OnHealthChanged += OnHealthChanged;
        // Refresh state from the model if needed.
    }

    private void Unsubscribe()
    {
        var old = subscribedModel;
        subscribedModel = null;
        if (old != null) old.OnHealthChanged -= OnHealthChanged;
    }

    private void OnHealthChanged(float value) { /* update on the main thread */ }
}
```

The owner calls `SetModel(null)` at the end of use, or when returning to a pool if the model is no longer needed. The standard .NET events of the example are not re-entrant on add/remove; if custom accessors call code, handle re-entrancy and failures. If callbacks arrive from a worker, go back to the main thread and check the generation. For inheritance, `base` only concerns custom overrides actually defined. Do not register a new detach handler on every attach.

Statics that are emptied only on detach are a classic retention root: a per-panel dictionary (`Dictionary<IPanel, …>` of tickers or animation schedulers), a hover/mouse-over tracker, a registration on a `visualTree` kept by a PanelSettings asset. If the detach is never notified (element released or abandoned while detached, panel disposed, Play exit without domain reload), the entry survives. Check that each such static is also cleared at reset, panel disposal or Play exit, not only on detach.

### 3.2 Self-callbacks and deduplication

- `RegisterCallbackOnce` and `CallbackOptions.Once` unregister automatically after the first execution: prefer them for a one-shot over a handler that removes itself. `CallbackOptions.Removable` allows `UnregisterAllRemovableCallbacks()`; only call it if all "removable" callbacks of the element belong to the same owner, and never from a callback currently executing on that element (`InvalidOperationException`). `CallbackOptions.IncludeDisabled` runs the callback on a disabled target: check that it does not act during an inactive state.
- `RegisterCallback<TEvent>(handler, phase)`: the same handler/type/phase is registered only once. Two distinct lambdas/different captures or two phases can be different registrations. `button.clicked +=`, .NET events and `generateVisualContent +=` are separate cases; audit them by their own contract.
- A lambda is not impossible to unsubscribe: store the delegate instance and reuse it for removal. Prefer a named method, a static handler, `RegisterCallback<TEvent,TArgs>` or `userData` as needed; clean arguments and `userData` at the right cycle. Do not capture the index of a recyclable row.
- A collectable self-callback is valid. A long-lived view retaining an old controller or a stale model is a risk. Multiple calls can also come from propagation or several events, and do not by themselves prove a leak.
- For custom controls, `HandleEventBubbleUp` / `HandleEventTrickleDown` and `[EventInterest]` can suit internal behaviours. Keep base calls and event semantics; do not systematically replace all handlers nor promise zero allocation. Check obsolete APIs against the patch.

### 3.3 Pooled events

Use `using` for events you acquire yourself via `GetPooled()`. Do not dispose events received from the engine, nor keep their reference for a deferred callback. Copy the data you need. A missed Dispose compromises the return to the pool; it is not automatically a permanent leak.

```csharp
using var evt = CustomEvent.GetPooled(); // CustomEvent: application type
// Initialize the event data.
evt.target = targetElement;
targetElement.SendEvent(evt);
```

### 3.4 Manipulators, pointers and focus

Symmetry `RegisterCallbacksOnTarget` / `UnregisterCallbacksFromTarget`, same target, type and phase. Call `RemoveManipulator` if the manipulator's owner stops using it; a detach does not necessarily remove the manipulator. If service listening is tied to attachment, re-subscribe on re-attach, and also remove on target change. Handle end of drag on pointer up/cancel/capture lost/detach; release a capture still held if needed; `PointerCaptureOutEvent` signals precisely a capture loss: clean the state without recursively re-taking/releasing. Test focus, input and modal panels after teardown. Focus state can be held by a panel that outlives the screen (for example the panel of a PanelSettings asset in the Editor): check what is focused at teardown.

## 4. Virtualized collections

`ListView`, `TreeView`, `MultiColumnListView`, `MultiColumnTreeView` recycle elements; indices change. `makeItem` / `destroyItem` have the lifetime of the visual instance; `bindItem` / `unbindItem` that of the business association; equivalents `Column.makeCell`, `bindCell`, `unbindCell`, `destroyCell` (fields `Func<VisualElement>` / `Action<VisualElement,int>` / `Action<VisualElement>`), and for the header `makeHeader`/`bindHeader`/`unbindHeader`/`destroyHeader`. 6000.6 signatures: `ListView.makeItem : Func<VisualElement>`, `bindItem`/`unbindItem : Action<VisualElement,int>`, `destroyItem : Action<VisualElement>`; same types on `TreeView`. [D6]

Obsolete members (source 6000.6.12f1 `Controls/BaseVerticalCollectionView.cs`, `[Obsolete]` as a warning) and replacements [S1]:

| Obsolete | Replacement | Note |
|---|---|---|
| `BaseVerticalCollectionView.makeItem` / `bindItem` / `unbindItem` / `destroyItem` (l.297-334) | `ListView.*` / `TreeView.*` | getter **and** setter throw `UnityException` at run time: code that compiles with CS0618 crashes |
| events `onItemsChosen`, `onSelectionChange`, `onSelectedIndicesChange` (l.116-177) | `itemsChosen`, `selectionChanged`, `selectedIndicesChanged` | unsubscribe the event actually used |
| `Refresh()` (l.1250) | `Rebuild()` | |
| `itemHeight` (l.654), `resolvedItemHeight` (l.438) | `fixedItemHeight` | |
| `ScrollToId()` (l.1399) | `ScrollToItemById()` | |

Public events of the view to audit (unsubscribe those you subscribed, on the same instance): `itemsChosen`, `selectionChanged`, `selectedIndicesChanged`, `itemIndexChanged`, `itemsSourceChanged`, `canStartDrag`, `setupDragAndDrop`, `dragAndDropUpdate`, `handleDrop` (the last four are `Func`s: a single useful subscriber); `BaseListView` adds `itemsAdded`, `itemsRemoved` and the callbacks `onAdd`, `onRemove`, `overridingAddButtonBehavior`, `makeHeader`, `makeFooter`, `makeNoneElement`; `MultiColumnListView`/`MultiColumnTreeView` add `columnSortingChanged`, `headerContextMenuPopulateEvent`, and `Column`/`Columns` expose `propertyChanged`. These are events of the element: a subscriber that lives longer than the view does not retain it, but a long-lived view retains its subscribers.

**Row lifecycle (established by source 6000.6.12f1, `Collections/Virtualization/VerticalVirtualizationController.cs`, `Collections/Virtualization/ReusableCollectionItem.cs`, `Collections/Controllers/CollectionViewController.cs`, `Controls/ListView.cs`)** [S1]:

| Trigger | unbindItem | destroyItem | What happens to the rows |
|---|---|---|---|
| `Rebuild()` (also called by the `makeItem` and `itemTemplate` setters, and by `RefreshItems` when a rebuild is scheduled) | for each active bound row, **before** destroy, only if `HasValidDataAndBindings()` (view with a controller, `itemsSource != null`, `makeItem`/`bindItem` consistent) — `Refresh(true)` l.107-130 | for **all** rows of the pool (active ones returned to the pool + inactive ones), via `m_Pool.Clear()` l.154-159 → `DestroyElement` → `OnDestroyItem` l.531-535 | detached, out of the pool, no longer referenced by the view |
| `RefreshItems()`, `bindItem = …`, **`itemsSource = …` (including `null`)** (setter: `CollectionViewController.cs` l.38-57 calls `RefreshItems()`) | row whose index stays valid: unbind then rebind; row beyond the new count (all of them if `itemsSource = null`): unbind via `ReleaseItem` (l.519-529), **without** the `HasValidDataAndBindings` condition, with the **old** index | **never** | returned to the internal pool (`DetachElement`: removed from the hierarchy, index cleared), **still retained by the view** together with what `makeItem` installed on them |
| scroll, resize | unbind of the old index then bind of the new one (`Setup` l.174-243) | no | recycled |
| view detached from its panel, removed, or collected | no | **no** (no detach handler empties the pool; only the scheduled scroll is paused, l.310-317) | collected with the view if nothing else retains it |
| `unbindItem = …`, `destroyItem = …` | — | — | no immediate effect (plain setters) |

Audit consequences:
- `itemsSource = null` does **not** trigger `destroyItem`: handlers installed in `makeItem` stay on the pooled rows. The unbind handler receives an index that no longer exists in the source: do not do `items[index]` in `unbindItem`; use the state stored on the row (`userData`, a row controller).
- To force `destroyItem` on a view you own: keep `unbindItem`/`destroyItem` in place, then call `Rebuild()` (or assign the new `makeItem`, which rebuilds synchronously), and only then remove the delegates. If `itemsSource` is already `null`, `Rebuild()` calls `destroyItem` but not `unbindItem`: `destroyItem` must therefore also do the unbind work (idempotently).
- `bindingSourceSelectionMode = AutoAssign`: the row gets `dataSource = itemsSource` (the whole list) and a `dataSourcePath` (`BaseListViewController.cs` l.185-193); neither unbind nor `DetachElement` resets `dataSource` to `null`: a pooled row retains the **old** list until its next bind or a `Rebuild()`. If the view outlives its source, a rebuild (or replacing the view) is the only way to let go of the old list.
- Multi-column (`Controls/MultiColumn/MultiColumnController.cs`): `unbindCell` receives the **source** index (after sorting, l.207-219); `destroyCell` is called only for cells **bound at least once** (a cell created by `makeCell` and never bound is not destroyed by this path, l.225-237): do not rely on `destroyCell` alone to remove what `makeCell` installed. `MultiColumnController.Dispose()` removes its own subscriptions to the header (l.270-294); a controller replaced through `SetViewController` is disposed by the view (`BaseVerticalCollectionView.cs` l.879-897). Adding, removing or reordering a column, restoring the header's view data, or changing a column's visibility or the primary column rebuilds the view (`MultiColumnController.cs` l.542-579; visibility and primary column through a scheduled rebuild): each such change runs unbind + destroy on every row and recreates them.

**Trees (`TreeView`, `MultiColumnTreeView`; source 6000.6.12f1, `Controls/TreeView.cs`, `Controls/BaseTreeView.cs`, `Controls/TreeViewHelpers.cs`, `Collections/Controllers/BaseTreeViewController.cs`, `TreeViewController.cs`, `DefaultTreeViewController.cs`, `MultiColumnTreeViewController.cs`)**:
- Same row machinery as the list: trees use the same `VerticalVirtualizationController` and pool (`BaseTreeView.cs` l.171-174), so the table above (Rebuild = unbind then destroy every row; refresh = unbind and pool, never destroy; detach = nothing) applies. `TreeView.makeItem`/`itemTemplate` setters rebuild, `bindItem` refreshes (`TreeView.cs` l.65-140); `unbindItem`/`destroyItem` are forwarded as-is (`TreeViewController.cs` l.51-60). The tree adds its own handlers on each row at make time (`onPointerUp`, `onToggleValueChanged`, `BaseTreeViewController.cs` l.300-337) and removes them only in `InvokeDestroyItem` (l.322-331): pooled rows keep them, like user handlers.
- **`SetRootItems` does not refresh the rows.** `BaseTreeView.SetRootItems<T>` goes to `DefaultTreeViewController<T>.SetRootItems` (creating and installing that controller with `SetViewController` if the current one has another type, `TreeViewHelpers.cs` l.12-24), which returns early only if `items` equals the controller's current source — but that source is an internal wrapper list over the view model, so a user list never matches and in practice only `SetRootItems(null)` before any source was ever set returns early — otherwise clears its id→node and node→data dictionaries, replaces (and disposes) the native hierarchy, rebuilds it, then raises `itemsSourceChanged` without calling `RefreshItems` (`DefaultTreeViewController.cs` l.48-82; the base view only re-raises the event, `BaseVerticalCollectionView.cs` l.1193-1198). Visible rows stay bound to the old data until the next `RefreshItems()`/`Rebuild()`/scroll; at that refresh they are unbound with indices that refer to the old tree and, if beyond the new count (all of them after `SetRootItems(null)`: the source becomes an empty view-model list, not `null`), returned to the pool without `destroyItem`. Call `Rebuild()` (or at least `RefreshItems()`) right after `SetRootItems`, and never look the data up by index in `unbindItem` (`GetItemDataForIndex` reads the new tree).
- `itemsSource` on a tree: the `BaseTreeView.itemsSource` setter is internal; `BaseTreeViewController.itemsSource` throws `InvalidOperationException` on set (l.154-158); `DefaultTreeViewController<T>.itemsSource = null` maps to `SetRootItems(null)` (l.21-39).
- **What the tree keeps that a list does not:** the default controller holds the user data (`TreeDataController<T>`, node→data dictionary) and an id→node dictionary until the next `SetRootItems` (l.53-60); a native `Unity.Hierarchy` with its flattened view and view model (`BaseTreeViewController.cs` l.72-75, 106-148). That native hierarchy is disposed when `SetRootItems` replaces it, or by the controller's **finalizer** (l.101-104); `CollectionViewController.Dispose()` (called when `SetViewController` replaces the controller) does not dispose it, and no tree controller overrides `Dispose` to do so (`MultiColumnTreeViewController.Dispose` l.108-113 only disposes the column controller): a dropped tree controller frees its native hierarchy only when collected. The view keeps `expandedItemIds`, a `[SerializeField] List<int>` (`BaseTreeView.cs` l.231-238) persisted through view data when `viewDataKey` is set (`SaveViewData`, `BaseTreeViewController.cs` l.664-669, 686-687, 725-727, 754-755) and re-applied in `OnViewDataReady` (`BaseTreeView.cs` l.376-384): ints only, not a retention of items. Removing items does not prune it: `TryRemoveItem` removes the node, its descendants, their data and their id→node entries (`DefaultTreeViewController.cs` l.161-191) but never touches `expandedItemIds`, and `SetRootItems` does not clear it either; it is only rewritten by expand/collapse of an id, `ExpandAll` and `CollapseAll` (`BaseTreeViewController.cs` l.659-669, 681-687, 706-727, 751-755). Stale ids accumulate in the list and in the saved view data, and are re-applied to any new item reusing the same id (bounded growth of ints, a functional surprise rather than a leak). `DefaultMultiColumnTreeViewController<T>` mirrors `DefaultTreeViewController<T>` for `itemsSource`, `SetRootItems`, `AddItem` and `TryRemoveItem` (`DefaultMultiColumnTreeViewController.cs` l.30-91, 170-194), plus the column controller of `MultiColumnTreeViewController`.
- Tree events to unsubscribe: `itemExpandedChanged` (`BaseTreeView.cs` l.131) plus the list events above; `MultiColumnTreeView` adds `columnSortingChanged` and `headerContextMenuPopulateEvent`. `RebuildTree()` on `BaseTreeViewController` is `[Obsolete]` and does nothing (l.164-165).

Rules:
- Install permanent handlers in make, remove them in destroy. Associate the current model in bind and remove it in unbind; idempotent removal with a fallback in destroy. For model events, remember the exact source and not `items[index]` when unsubscribing. Reset visual state, value (`SetValueWithoutNotify` if appropriate), classes, userData, tasks, captures, model-specific bindings. Do not remove permanent UXML bindings on every unbind if they are reusable.
- For a persistent view destroyed by the controller, remove its selection listeners (`selectionChanged`, `itemsChosen`, others if used) and release its source and its own delegates. Do not clear `unbindItem`/`destroyItem` before the view has been able to clean the existing rows (`Rebuild()` first, see the table above; `itemsSource = null` alone does not call `destroyItem`), or keep a registry of owned associations and clean them independently; do not modify the delegates of a borrowed view. Do not call `ReleaseResources` on a row still managed by the virtualization.
- `RefreshItems`/`RefreshItem` rebind the visible elements (cheap); `Rebuild` when the change requires recreating the elements (for example a factory change). Avoid rebuilding every frame. The historical `MultiColumnListView` and `column.visible` problems (2024: memory growth when showing/hiding columns, IN-75104 declared fixed but reported as persistent by the author) must be reproduced on the patch; do not assume that `columns.Clear()` + re-add guarantees a single rebuild or keeps width/sort/selection. The unbind/destroy order and the effect of `itemsSource = null` are not in the Script Reference; they are established above from source 6000.6.12f1 (re-check on another patch). [F4, D6]

```csharp
// Example for a manual ListView: itemTemplate and items are owned
// by the controller, MyItem is a business type. No zero-alloc promise.
listView.makeItem = () =>
{
    var row = itemTemplate.Instantiate();
    var button = row.Q<Button>("action-btn");
    // ClickEvent provides currentTarget, unlike clicked.
    button.RegisterCallback<ClickEvent>(OnRowClick);
    return row;
};
listView.bindItem = (row, index) =>
{
    var item = items[index];
    row.Q<Button>("action-btn").userData = item;
    row.dataSource = item;
};
// unbindItem may receive an index that no longer exists in items
// (itemsSource replaced or set to null): never read items[index] here.
listView.unbindItem = (row, _) => ResetRow(row);
// destroyItem must also unbind: Rebuild() with itemsSource == null skips unbindItem.
listView.destroyItem = row =>
{
    ResetRow(row);
    row.Q<Button>("action-btn").UnregisterCallback<ClickEvent>(OnRowClick);
};

// Controller methods:
void ResetRow(VisualElement row)
{
    row.Q<Button>("action-btn").userData = null;
    row.dataSource = null;
    // Clean here any model-specific binding, children included.
}
void OnRowClick(ClickEvent evt)
{
    if (evt.currentTarget is VisualElement e && e.userData is MyItem item)
        HandleItem(item);
}

// Definitive teardown of a view the controller owns:
// listView.Rebuild();            // unbind (if source valid) + destroy every row
// listView.itemsSource = null;   // after Rebuild: rows are already destroyed
```

For an action that must also work with keyboard/gamepad, prefer `Button.clicked` with a per-row handler kept (a row controller object or stored delegate), reading its current model. `ClickEvent` alone does not guarantee accessible activation. The template must contain `action-btn`; validate that contract. For a ListView driven by UXML/DataBinding, do not impose manual construction: keep the built-in binding system and follow the actual owner of `itemsSource`.

## 5. Scheduler, animations, coroutines and tasks

### 5.1 Scheduler

An element's scheduler runs its tasks while the element is attached; detaching suspends them, re-attaching can resume them. A detached task and a collectable element are not a leak. If the callback's owner has a shorter lifetime or the work must not resume, keep the handle and `Pause()` explicitly. A merely hidden element can still run tasks. [D7]

```csharp
private IVisualElementScheduledItem ticker;
void StartTicker(VisualElement host)
{
    StopTicker();
    ticker = host.schedule.Execute(OnTick).Every(100);
}
void StopTicker()
{
    ticker?.Pause();
    ticker = null;
}
```

Recreate only on host change or chosen resumption; otherwise `Resume()` the kept handle. If a task stops itself from its own callback, avoid creating a new task after teardown. Also examine `ExecuteLater`, `Until`, one-shot callbacks and captured delegates. Application-level tickers that keep a static per-panel table (see §3.1) must be emptied at panel disposal and Play exit, not only on detach.

### 5.2 Animations

`experimental.animation` / `ValueAnimation<T>` are experimental APIs; check their presence. `autoRecycle` means an automatic return to the pool after completion; the 6000.6 page does not document its default value (historically true): read it rather than assume it. Do not keep/reuse an auto-recycled handle after completion: it may already have been reassigned. For a private animation kept with `KeepAlive()`, plan exactly one final release `Stop()` then `Recycle()`; do not recycle an auto-recycled animation nor recycle from a completion callback that also recycles it. `Stop()` can fire the completion callback: invalidate the owner and neutralize the application callback when needed before stopping. [D8]

```csharp
// Only for a ValueAnimation<T> exclusively owned,
// on which KeepAlive() was called and which has not been recycled yet.
var anim = retainedAnimation;
retainedAnimation = null;
if (anim != null)
{
    // Neutralize the controller's own completion callback if installed.
    anim.Stop();
    anim.Recycle();
}
```

If a normal animation is auto-recycled, drop references at its completion and respect its contract on cancel. USS transitions are not ValueAnimations: inspect `TransitionEndEvent`, `TransitionCancelEvent` handlers and UI state; do not apply Stop/Recycle to USS transitions.

### 5.3 Other tasks

A MonoBehaviour's coroutines do not all follow its `enabled` (disabling the behaviour alone does not stop them); stop those tied to the view. `Task`, `Awaitable`, .NET timers and service callbacks do not follow the panel's cycle. Associate a generation or a `CancellationTokenSource` per scope, cancel and dispose the source, ignore stale results after await, check state before mutating the UI, go back to the main thread. Cooperative cancellation does not exempt you from releasing the acquired result/handle. Tasks waiting indefinitely or anchored by a service can retain a screen; do not block the main thread to wait for them.

## 6. Runtime Data Binding, CustomBinding, Localization, visibility

- `dataSource` is inherited when there is no local source; resetting it to null can bring back an inherited source. A `DataBinding` can also carry its own source. Audit the root, explicitly configured descendants, bindings and their converters/closures, `userData`, lists and external sources. `root.dataSource = null` does not clean everything. Permanent UXML bindings are often meant to survive reuse. Clear only owned bindings via `ClearBinding`/`ClearBindings` on the elements concerned. Do not assume each `SetBinding` stacks bindings; it replaces the targeted binding by its contract, but check the old binding's cycle. Collection rows in AutoAssign mode keep `dataSource = itemsSource` while pooled (§4).
- `CustomBinding`: only `Update(in BindingContext)` is mandatory; the hooks `OnActivated(in BindingActivationContext)`, `OnDeactivated(in BindingActivationContext)`, `OnDataSourceChanged(in DataSourceContextChanged)` are described in the 6.6 manual and belong to the base class `Binding` (no dedicated page under CustomBinding); check signatures on the patch. `OnDataSourceChanged` is only called when the object assigned to `dataSource` changes, not when the source's internal data changes: do not rely on it to follow model notifications. Unbind the old source then bind the new one, clean on deactivation. A binding instance can be reused on several targets/properties: per-activation state (element + bindingId) or a dedicated instance; not a single shared field that would be overwritten. Use `BindingUpdateTrigger.OnSourceChanged` if the model exposes a suitable notification/version, or `WhenDirty` and `MarkDirty` for external events. [D9]
- `ConverterGroups.RegisterGlobalConverter` / `RegisterConverterGroup`: global registry; avoid conversions capturing scene instances or views; prefer static functions and idempotent initialization for Editor/Player modes and disabled Domain Reload. Do not claim a global clear if the unregistration API is not verified. For Property Bags, check `[GeneratePropertyBag]`, `[CreateProperty]` and generation in the project; the reflection/boxing gain is a performance topic, not proof of a leak.
- `LocalizedString.StringChanged`, `LocalizationSettings.SelectedLocaleChanged`: remove the same handler on the same source instance when the scope ends; do not unsubscribe or destroy someone else's shared resource. For the package's localization bindings, follow that package's contract. Test a locale change during reload and after deactivation.
- `display: none` (out of layout), `visibility: hidden` (space kept), `opacity: 0` (transparent) do not destroy elements nor their references. Their memory cost differs per "Best practices for managing elements": `visibility: hidden` releases render commands and meshes, `display: none` keeps them (and leaves layout), `opacity: 0` has a one-off cost while the element stays in the tree; `RemoveFromHierarchy` allows GC but recreation is expensive. [D13] Since 6.4, zero opacity avoids tessellation and rasterization of the subtree [F5]. It is not a logical deactivation; do not infer that input, scheduler or runtime binding stop. Attached elements can still take part in bindings according to their trigger/dirty state; older forum posts mention this cost, without establishing that each binding is evaluated every frame on every 6.6 patch. [F6] Measure; detach/suspend bindings and subscriptions if the heavy view is unused, or keep a bounded cache for a fast reopen. Test focus and interaction.
- Avoid useless mutations/repeated notifications (`NotifyPropertyChanged`, setters, boxing of structs as source, invalid paths, logs). Check values before writing when the contract asks. Do not promise zero GC or assume all setters allocate.

## 7. Native, GPU resources, atlas, text, drawing

### 7.1 Shared PanelSettings

A `PanelSettings` is a ScriptableObject potentially shared by several scenes/panels; it is not necessarily a permanent GC root, but in the Editor an asset stays loaded across Play sessions, and so does whatever it references. Its panel is disposed in the asset's `OnDisable` (source 6000.6.12f1 `GameObjects/PanelSettings.cs` l.900-903) and when the Live Reload option changes (l.737-760); whether the asset gets `OnDisable` at Play exit in the Editor was not checked, and the field audit (§13.4) observed the root of such a panel outliving Play. Inspect delegates and objects stored on it [S1]:

| Member | Stored where | Retention / note |
|---|---|---|
| `dynamicAtlasSettings.customFilter` (`DynamicAtlasCustomFilter`) | the asset | its target is retained as long as the asset |
| `SetScreenToPanelSpaceFunction(Func<Vector2, Vector2>)` | `m_AssignedScreenToPanel` on the asset, reapplied each time the panel is recreated (l.1075-1081, 216-219) | the delegate's target (often a MonoBehaviour) is retained by the asset until reset. The 2D overload wraps the argument in a lambda even when it is `null` (l.1077): to revert, `SetScreenToPanelSpaceFunction3D(null)` stores `null` directly (l.1050-1054). **Settled by reading (not run):** the panel's setter replaces `null` with the identity function (`Panel.cs` l.1997-2004: `value ?? DefaultScreenToPanelSpace`), so `SetScreenToPanelSpaceFunction3D(null)` restores the default. The 2D overload stores a non-null wrapper `p => (Vector3)screenToPanelSpaceFunction(p)` (l.1077), so after `SetScreenToPanelSpaceFunction(null)` the setter keeps the wrapper and every conversion (`Panel.ScreenToPanel`, l.2007-2010, used by pointer routing in `DefaultEventSystem.cs` l.378, picking in `DocumentPicker.cs` l.95 and `RuntimePanelUtils.ScreenToPanel`/`CameraTransformWorldToPanel` l.24, 40) invokes a null delegate: `NullReferenceException`. The wrapper is also re-applied whenever the panel is recreated (l.216-219). This contradicts the Script Reference ("Set to null to revert to the default behavior") and its own example, which calls the 2D overload with `null` in `OnDisable`; no issue-tracker entry or forum report of it was found. Audit rule: to revert, use `SetScreenToPanelSpaceFunction3D(null)`; flag `SetScreenToPanelSpaceFunction(null)` as a functional bug on 6000.6.12f1. Whether a caller catches and logs the exception was not checked; a run would confirm the symptom |
| `SetScreenToPanelSpaceFunction3D(Func<Vector2, Vector3>)` | same field | same |
| `SetPanelChangeReceiver(IDebugPanelChangeReceiver)` | `m_PanelChangeReceiver` on the asset (l.912, 930-935) | marked `[Conditional("ENABLE_PROFILER")]`: calls are compiled out where the symbol is undefined (release players), so a receiver set in Editor/Development retains its target in the asset. The official example sets it in `OnEnable` and never resets it: require `SetPanelChangeReceiver(null)` in the owner's `OnDisable` |
| `targetTexture`, `themeStyleSheet`, `textSettings` | the asset | see §7.4 and §9 for ownership of the texture |

If a delegate captures a view, restore the previous state or remove only your own registration, with arbitration if several consumers exist; do not globally reset a shared configuration when a single component is disabled. Do not modify `focusController` arbitrarily (check API/ownership). If a private clone is created, detach its consumers before `Object.Destroy`. [D10]

### 7.2 Dynamic Atlas / renderer

`RuntimePanelUtils.SetTextureDirty(this IPanel panel, Texture2D texture)` (extension method, source 6000.6.12f1 `GameObjects/RuntimePanelUtils.cs` l.99) signals a content change of a texture already in the atlas: omitting it = risk of stale content, not proof of a leak. For a dynamic texture, check filters and cost. `ResetDynamicAtlas(this IPanel)` (releases meshes and render commands of every textured element: "use sparingly") and `ResetRenderer(this IPanel)` (releases meshes, render commands and pools owned by the renderer) reset caches/rendering (rebuild cost); keep them for a measured need, a confirmed workaround or a controlled maintenance phase. Do not call them on every close nor on a shared panel without agreement. Atlas growth tied to the set of textures/glyphs or a pool high-water mark can be expected. [D10]

### 7.3 Painter2D, VectorImage and meshes

`Painter2D : IDisposable` releases unmanaged resources. A standalone `new Painter2D()` (offscreen drawing) is therefore to be disposed by whoever creates it (`using`); `Clear()` only empties the content of a detached painter. `context.painter2D` is provided by Unity and the official example does not dispose it: treat it as borrowed (engineering rule, the docs do not state it explicitly). A `VectorImage` created at run time and owned by the code must be detached from its consumers (image, background, etc.) before `Object.Destroy`, not a shared project asset. Do not assume that `VectorUtils` from another package exists or that the return type is the same. [D11]

- `generateVisualContent += handler`: follow the cycle of the callback and its captures. The docs forbid modifying the element's properties during generation (it alters the generated content); out of caution do not modify the tree either. The callback is not called every frame but at creation and on each repaint: use `MarkDirtyRepaint` when data changes. The docs do not ask to remove `generateVisualContent`: a handler on its own instance is collectable with the element; only remove handlers whose target lives longer. `MeshWriteData`, context and buffers provided by Unity are borrowed, limited to the callback/contract duration; do not store or dispose them as if owned.
- 6.6: `AddMeshModifier(MeshModificationCallback callback, bool recursive = false, int priority = 0)` (run on the main thread after the element's mesh generation, before the GPU copy; `recursive` covers dirty descendants, panel-wide use on the root), `RemoveMeshModifier(MeshModificationCallback)`, `ClearMeshModifiers()`. Source 6000.6.12f1 `VisualElementMeshModifier.cs` l.25-85: registrations are kept in a list on the element **without deduplication** (adding the same delegate twice = two registrations; `RemoveMeshModifier` removes only the first match by delegate equality); nothing in that file removes them on detach. A modifier on its own element is collectable with it; remove explicitly your own modifiers (same delegate instance, as many times as added) at the end of scope when they capture a controller or are registered on a longer-lived element (panel root); never `ClearMeshModifiers()` on a shared element. `NativeArray`/`NativeList` allocated by the code: choose the right Allocator, dispose once after all reader/writer jobs end, or via the `Dispose(JobHandle)` dependency when supported. Do not dispose allocations lent to Unity.
- `IMGUIContainer` implements Dispose: release a private container abandoned for good according to its contract, not a container the Editor will reuse. If `onGUIHandler` captures a preview, also clean that owner. Do not promise that all engine buffers disappear immediately.

### 7.4 Textures, RenderTexture, fonts, text and effects

- For each `Texture2D`, `RenderTexture`, `Material`, `Sprite`, `StyleSheet`, `VectorImage`, `FontAsset`, PanelSettings clone: determine whether it was created/acquired by the code, imported, shared, Addressable, or provided by Unity. Release according to the acquisition mechanism and the consumers' lifetime. `RenderTexture.GetTemporary` -> `ReleaseTemporary` (not Destroy); `new RenderTexture` -> detach, `Release` if freeing the storage is wanted and `Destroy` if the object is abandoned for good; `Release()` alone does not destroy the object. `Object.Destroy` is deferred in Play Mode; Editor outside Play may require `DestroyImmediate` only for private non-asset objects.
- Dynamic fonts accumulate glyphs, atlases and native data; bounded growth after warm-up can be normal. Measure the glyph population, fallback fonts and owned objects; `ClearFontAssetData` only if the API exists, ownership is exclusive and the visual effects are acceptable. Do not clear a shared font on every view close. Check TextCore versions and font type.
- `background-image` declared in UXML/USS: a 6.1 report (staff: "sounds like a bug", no public ticket) shows textures still referenced through `styleDataRef.RefCounted` / the StyleSheet after the window was destroyed, while textures assigned by code were released. If the Memory Profiler shows that path, test resetting `style.backgroundImage` to `StyleKeyword.Null`/null before destruction and reproduce on the 6.6 patch before concluding. [F11]
- `TextElement.SetText` (6.6) can avoid materializing strings via `ReadOnlySpan<char>` and the overloads documented in 6.6: `char[]` (start, length), `StringBuilder`, `float` (optional format), `int`. Do not promise zero global allocation: reading `.text`, listening for value changes, formatting, layout or glyph generation can allocate. The span overload writes into a native buffer and only materializes the string when `.text` is read; `ChangeEvent<string>` is only sent if listeners exist in the hierarchy (one listener is enough to bring the allocation back). `SetTextUtf8(ReadOnlySpan<byte>)` is a separate method, with no managed string but slower (transcoding): the docs recommend `SetText`. There is no `SetText(string)`: use `.text` or `AsSpan`. Check these overloads exist on the installed patch; do not confuse GC churn with a leak. [D11, F2, F7]
- Font Engine: 6.3/6.4 forum reports describe growth of `Font Engine/Layout Tables` at each Play Mode entry with custom fonts. The 6000.6.0f1 release notes list "Layout and Substitution Tables leaking between domain reloads" as fixed (UUM-138000); residual growth in 6.6 must be reproduced in a Player before being attributed to user code.
- `backdrop-filter` and other effects add GPU/RT costs depending on render mode, pipeline, hardware and surface. Check screen/world-space support in the 6.6 manual and measure; an extra cost alone is not a leak. A VRAM leak with UI Toolkit filters under Vulkan was reported in 6.3 beta (staff: "fix soon", fix version not published): if VRAM grows with filters, test another Graphics API before blaming the code. [F5, F10]

## 8. Addressables, loading and dependencies

Package version: Unity 6000.6.12f1 bundles **Addressables 2.11.2** (`Editor/Data/Resources/PackageManager/Editor/manifest.json`: `"com.unity.addressables": { "version": "2.11.2", "minimumVersion": "2.11.2", "mustBeBundled": true }`, and `com.unity.addressables-2.11.2.tgz` next to it). The rules below were checked against that package's documentation and runtime source [D12, S2]; a project may pin another version: read its `packages-lock.json`.

An acquisition (`LoadAssetAsync`, `LoadAssetsAsync`, `InstantiateAsync` etc.) holds a reference count; a copied handle is not an independent acquisition. `IsValid()` only checks that the handle's internal operation exists and that its version matches (`AsyncOperationHandle.cs` l.227-230: `m_InternalOp != null && m_InternalOp.Version == m_Version`): not ownership, not load success. Balance every acquisition even on failure (2.11.2 docs, `AddressableAssetsAsyncOperationHandle.md`: "If an operation is unsuccessful, it's best practice to still release the operation handle. Unity releases any assets that it loaded during a failed operation, but releasing the handle still clears the handle's instance data."). `LoadAssetsAsync` cannot be cancelled once started; releasing the handle before it finishes decrements the reference count and releases automatically when the load completes (`load-wait-asynchronous-coroutines.md`). Keep the handle as long as the view uses the asset or its dependencies, in particular instantiated UXML, templates, USS, sprites and textures.

`InstantiateAsync` of a GameObject is distinct from `VisualTreeAsset.Instantiate()` (C# VisualElements, no Addressables count of its own). With `trackHandle = true` (default), the instance's handle is recorded so that `Addressables.ReleaseInstance(go)` releases it (`AddressablesImpl.cs` l.1248-1263); a plain `Object.Destroy(go)` does **not** release it at once: the tracked operation is released only when the instance's scene unloads, by `ResourceManager.CleanupSceneInstances` for instances whose result is already destroyed (`ResourceManager.cs` l.1044-1065; docs `UnloadingAddressableAssets.md`: "automatically released"). Instances in a scene that is never unloaded (DontDestroyOnLoad, persistent scene) therefore keep their reference count until then: prefer `ReleaseInstance`. With `trackHandle = false`, release the handle yourself. Do not `Destroy` a loaded asset you do not own.

- If an operation is in progress: dropping a handle does not cancel I/O. Detach `Completed` if still valid; invalidate generation/state before teardown; also protect the late-completion path, error, quick disable/enable and reload. Do not read `Result` if invalid or failed. Subscribing `Completed` on an operation that is **already done** does not invoke the handler synchronously: the operation is queued for a deferred callback (`AsyncOperationBase.cs` l.292-311) that runs at the next `ResourceManager.Update` (driven by the package's `MonoBehaviourCallbackHooks.Update`, `ResourceManager.cs` l.262, 1067-1128), i.e. in the same frame if that update has not run yet, otherwise the next one; the docs say "the callback is invoked in the same frame" (`load-addressable-assets.md`). Consequences: the handler can run after the subscribing method has returned and after a teardown in the same frame — guard it with the generation, and remove it with `Completed -=` if the scope ends first.
- Remove consumers before release: owned subtree, style references, assets assigned to the PanelRenderer, caches and fields, callbacks, models. If the view persists while disabled, either keep the handles, or remove consumers then reload on the next enable. Do not clear the Unity root or a foreign tree. The official loading example is not a universal lifecycle contract.

```csharp
// Excerpt: class owning a single UXML load and its content.
// Call Load(host, key) on a ready, borrowed host; Unload on replacement,
// controller disable/destroy, or before abandoning the host, by policy.
// Imports: UnityEngine.AddressableAssets; UnityEngine.ResourceManagement.AsyncOperations;
// UnityEngine.UIElements; UnityEngine.
private AsyncOperationHandle<VisualTreeAsset> handle;
private bool ownsHandle;
private VisualElement host;
private VisualElement content;
private int generation;
private System.Action<AsyncOperationHandle<VisualTreeAsset>> completed;

void Load(VisualElement target, string key)
{
    Unload();
    host = target;
    if (host == null || host.resourcesReleased) { host = null; return; }
    int current = generation;
    handle = Addressables.LoadAssetAsync<VisualTreeAsset>(key);
    ownsHandle = true;
    // Never synchronous, even if the asset is already loaded: the handler runs
    // at the next ResourceManager update, possibly after an Unload in this frame.
    completed = op =>
    {
        if (current != generation || !ownsHandle || !op.IsValid()) return;
        if (op.Status != AsyncOperationStatus.Succeeded || host == null || host.resourcesReleased)
        {
            Unload();
            return;
        }
        try
        {
            content = op.Result.Instantiate();
            host.Add(content);
        }
        catch (System.Exception ex)
        {
            Unload();
            Debug.LogException(ex);
        }
    };
    handle.Completed += completed;
}

void Unload()
{
    ++generation;
    var old = handle;
    var callback = completed;
    bool release = ownsHandle;
    var oldContent = content;
    handle = default;
    completed = null;
    ownsHandle = false;
    content = null;
    host = null;
    if (release && old.IsValid() && callback != null) old.Completed -= callback;
    if (oldContent != null && !oldContent.resourcesReleased)
    {
        // Clean owned application subscriptions/bindings first,
        // then remove the content. Contract: no other consumer of this asset.
        oldContent.RemoveFromHierarchy();
    }
    // Released even on failure (2.11.2 docs).
    if (release && old.IsValid()) Addressables.Release(old);
}
```

This fragment assumes a single owner, main-thread operations, no re-entrant call to `Load` during attach/detach and a valid template. For a general system, serialize transitions or handle re-entrant requests; plan a recovery strategy if detachment or application cleanup fails (do not release an asset still in use) and remove any dependency explicitly added to other views. For separately loaded USS, remember which owner added the style, call `styleSheets.Remove` before release only if that reference belongs to it, and keep a separate handle. `Resources.Load`/AssetBundles follow other contracts; `Resources.UnloadUnusedAssets` does not fix live references and must not be called on every screen.

## 9. World Space and Input System

- Dynamic panels: test enemy creation/destruction, pooling, scene change, camera/input, reparenting and shared panels. Unbind callbacks, tasks and application resources; let the PanelRenderer manage its own root. A pooled GameObject keeps its Renderer and its UI: clean only the rental state, then rebind on acquisition.
- `InputAction.performed` / `canceled` / `started`: remove your own subscriptions. An `InputAction` or asset clone created by the code: Disable/Dispose or Destroy according to type and contract. A shared action/map, `InputActionReference` or `PlayerInput.actions` does not necessarily belong to the view: do not disable/dispose it when one consumer leaves. Check focus control, capture and selection after deactivation.
- Detach `PanelSettings.targetTexture` before Release/Destroy of an exclusively owned RT; check other camera/panel/material consumers. Do not reset to null a shared texture assigned by another owner. See section 7.

## 10. Caches, inline styles and pools

Static fields, `DontDestroyOnLoad`, query delegates, `UQueryBuilder`/`UQueryState` capturing the root, view lists and caches must be examined; they can be legitimate for a persistent UI. Require a size policy, eviction, invalidation by generation and cleanup on scope change. USS classes and the absence of useless inline mutations sometimes reduce the footprint or style work (an inline write gives the element its own copy-on-write style block, §2); neither inline styles nor repeated style additions prove a leak. Check `styleSheets.Contains` if needed and do not remove a shared sheet belonging to someone else. [D13]

Private `ObjectPool<VisualElement>`:
- `actionOnGet` rebinds cleanly; `actionOnRelease` removes from the hierarchy, cancels rental tasks, resets userData/dataSource/visual state, unsubscribes the model, keeps only the necessary permanent handlers. Do not call `ReleaseResources` here.
- `actionOnDestroy` cleans its own handlers and application resources, then optionally releases an isolated element abandoned for good (section 2). For a composite, do not blindly destroy its internal children.
- `maxSize` bounds inactive elements, not necessarily active loans. `Clear`/`Dispose` does not automatically eliminate borrowed elements. Track active ones separately and return/clean them before disposing the pool. Do not do `root.Clear(RecursiveReleaseResources)` before these elements return: it can return unusable elements to the pool. Do not release twice nor reuse the pool after its logical closing. Pools and atlases can keep a stable memory level without leaking. Pooled elements are detached parts: they are reached by no tree walk (§2).

## 11. Editor UI, SerializedObject, previews

- `EditorWindow.CreateGUI` is a construction point, not the only life event. Reload, reopening, selection changes and rebuilds can recreate the UI; do not guarantee that every Live Reload calls `CreateGUI` in every context. Isolate the subtrees belonging to the extension and handle teardown of the old generation. Prefer `OnEnable`/`OnDisable` for global Editor events; `OnDestroy` as an idempotent fallback. `EditorApplication.update`, playModeStateChanged, Selection, Undo, EditorSceneManager, PrefabStage, AssemblyReloadEvents, deferred callbacks and static windows are potential roots.
- Editor binding: `Bind`, `BindProperty`, `TrackPropertyValue`, `TrackSerializedObjectValue` belong to SerializedObject binding (`UnityEditor.UIElements`), distinct from Runtime DataBinding. `Unbind()` stops value tracking for the element and all its descendants. The docs state that `Unbind()` is usually unnecessary because tracking stops when the Inspector/window closes: keep it for rebinds and reused subtrees (for an `InspectorElement`, `Unbind()` before rebinding; do not call `Bind()` several times on the same element). Do not call it on a foreign root. On an actual rebind to another source, clean the old scope before the new one. Do not systematically call Unbind before each `TrackPropertyValue` if that would remove other wanted trackers. Do not manually bind the whole root of `CreateInspectorGUI` or `CreatePropertyGUI` when Unity does the automatic binding. [D14]
- `SerializedObject : IDisposable`. A `SerializedObject` created manually by the extension (kept over several frames: call `Update()` before reading): `Unbind()` on its consumers then `Dispose()` when abandoned for good. Do not dispose `Editor.serializedObject` or an object lent by the framework. In a deferred callback, do not capture a SerializedProperty that may be invalidated by disposal, selection change, undo or array size. Revalidate target and generation, re-acquire the property via its path if relevant.
- `PreviewRenderUtility.Cleanup()` for private previews; idempotence (set the field to null, remove `onGUIHandler` and own events before cleanup), handle OnDisable/OnDestroy and before assembly reload if needed. Detach alone may not cover Editor paths, notably UXML preview. [F8] A `PropertyDrawer` must manage the lifetime of the returned element and not assume one instance per field/inspector; use attach/detach and an explicit owner for external subscriptions.
- The official `Clear` example calls `rootVisualElement.Clear(VisualElementClearOptions.RecursiveReleaseResources)` in `OnDestroy` of a window that owns its content: acceptable at definitive destruction, but do not call it on disable, nor on a tree the Editor or another owner reuses. Let Unity manage its internal controls; for explicitly owned content, clean bindings before destruction, remove callbacks and native objects, then release if the contract allows. Do not run runtime teardown on project assets or shared Editor controls.
- When a retention is observed in the Editor, the holder can be the Editor itself (selection, Inspector, window state, Editor-only statics): reproduce with `Selection.activeObject = null` and the Inspector closed before each Play, and in a Development Player, before blaming the game code (§13).

## 12. Enter Play Mode, leak evidence and engine bugs

- Domain Reload disabled: static fields and static registrations can survive between sessions. The 6.6 manual recommends `[OnEnteringPlayMode]`/`[OnExitingPlayMode]` or `[AutoStaticsCleanup]` to reset; the `SubsystemRegistration` page says to use `OnCodeInitializingAttribute` for new code (`RuntimeInitializeOnLoadMethod(SubsystemRegistration)` stays valid in existing code). Static constructors are not re-run; if the code also runs in Edit Mode, reset on entering Play Mode, not only on exit; remove accumulated handlers (do not overwrite events you do not own). Unity 6.6 also documents `[AutoStaticsCleanup]` (`Unity.Scripting.LifecycleManagement`): resets statics on entering/exiting Play Mode without domain reload. It targets a type (all its statics; the type must be `partial` for the source generator) or a field/property/event. Rules: initializer re-applied or default value; `static readonly` collections kept and emptied via `Clear()`; non-readonly fields exposing an accessible parameterless `Dispose()` disposed before reset. So check that a field cleaned this way really owns the resource (otherwise double dispose of a shared object); resources without `Dispose()` (Unity Objects, Addressables handles) are not released. `[NoAutoStaticsCleanup]` excludes a member. Also test with Scene Reload disabled: Unity does not recreate objects nor call constructors, non-serialized fields keep their values, but OnEnable/OnDisable/OnDestroy are called as for a fresh load (exceptions for `[ExecuteAlways]`/`[ExecuteInEditMode]` scripts). Clean services before assembly reload, and test recompilation in Play Mode/Editor. A global service's callbacks must not retain an abandoned scene object. [D15]
- Tell a Unity bug from a code bug: build a minimal scene, reproduce with and without UI, without audit scripts, compare Player/Editor, target patch/build, backend and pipeline, document slope/stack/paths. Search the Issue Tracker and Unity Discussions; record the reproduced version, status and fix version. Do not conclude that a ticket on 2022.3/6.5/6.7 applies to 6.6. Do not change version without checking compatibility and ticket state.
- Examples: [I1] leak/silent crash with several UI Toolkit objects, UUM-150318, reproduced notably in 6000.6.0b10 and fixed in 6000.6.5f1 (and 6000.7.0b4) per the ticket; the 6000.6.5f1 release notes specify: a leak growing every frame for elements using the `-unity-material` style, up to OutOfMemoryException — search for `-unity-material` in the USS/inline styles of a project < 6000.6.5f1; Won't Fix in 6.5 (end of life): a 6.6 project older than 6000.6.5f1 must first update the patch; [I2] UUM-151371, hierarchy references and MissingReferenceException when removing a PanelRenderer with in-scene authoring (6000.6.1f1 reproduced, fix incompatible with the 6.6 branch per the ticket). UI Toolkit leaks fixed in 6000.6.0 (a project on a final 6.6 patch benefits; useful when comparing with 6.5): UUM-137552 (layout cache under heavy load), UUM-135928 (CommandList, tied to the `display` flex→none switch), UUM-145108 (Text LegacyRuntime), UUM-132677 (OSFallbacks after domain reload), UUM-104256 (RenderTexture in EditorMonitor), UUM-144652 (`-unity-material`/`background-image` elements rendered with the default shader after Addressables unload/reload). Other 6.6 fixes to know: UUM-158158 (`UIToolkitInteroperabilityBridge.CreatePanelGameObject` allocates 32 B of GC per frame and per panel with a distinct PanelSettings via `EventSystem.Update`, reproduced in 6000.6.6f1, fixed in 6000.6.9f1 — engine churn, not a user code leak); UUM-159835 (possible crash after domain reload in a scene containing a PanelRenderer, fixed in 6000.6.10f1); UUM-149777 (stylesheet leak from the UI Toolkit Project Settings page, Editor, fixed in 6000.6.0f1); 6000.6.7f1 contains PanelRenderer fixes (reparenting, reset). Record the exact patch and read the later 6000.6.x release notes before attributing a symptom to the code. These cases are leads, not proof for a given project. [F4] historical MultiColumnListView reports; [F1] PanelRenderer reload changes and hierarchy cases; [F5] summary of 6.4–6.7 features, keep only those shipped before/with 6.6.

### Measurement and thresholds

Use the UI Toolkit (time per phase: Pick All, Bindings, Update Style, Update Layout, Update Animation, Prepare Render, Render Panels) / UI Toolkit Details Profiler modules; in Play Mode only in-game UI is captured; counter names and tooltips were revised in 6000.6.11f1 (UUM-149707), use the installed patch's labels; global `Visual Element Count` / per-panel `Visual Elements`, `Event Count` / `Events`, `Hierarchy Changes`, `Panel Changes`, batches/draw calls and binding/layout cost. Counters count elements in panels, not the total of managed objects (notably detached elements), nor the number of handlers invoked. One event can legitimately produce several changes. [D16]

Memory Profiler: snapshots after warm-up, same configuration and a closed/comparable state, series of 10/50/100 operations or adapted, waiting time for destruction/finalizers and GPU, compare live objects (UI types, delegates, models, Unity Objects), native allocations tagged since 6.5, cache sizes and paths to the actual roots. Allocator reservations, caches, pools and GPU can stay high. Do not demand zero VisualElement, zero Texture2D or zero Font Engine in a live game. A forced GC can help isolate the managed side; it does not guarantee GPU or asset release. Test in a target Development Player, reproduce without heavy profiling if possible. [F2, D16]

**Minimal audit output**: context/version, finding and category, evidence/chain or hypothesis, owner and lifetime, minimal fix, test, source, limits. A retention diagnosis must explain who keeps the object and why it should no longer be alive; if no root is identified, keep the risk/hypothesis status.

## 13. Native leak census, managed retention and what each proof proves

General lessons from a real audit of an intermittent UI retention made with this skill (the anonymised case: a game UI built by code from XML, with drop-down controls whose popup lives outside the hierarchy while closed). Each point states its level of proof: **source** (read in source 6000.6.12f1, file and line), **measured** (observed in that audit, not reproduced here), **hypothesis**.

### 13.1 What a stack proves

- **Measured / reasoning.** An allocation stack (native leak detection "Enabled With Stack Trace", `UnsafeUtility.CheckForLeaks`, Memory Profiler allocation call stacks) shows where a leaked object was **born**, never **who retains** it. No stack depth will give the holder: the fault of a leak is a release that did not happen, an absent event. The proof of a leak is a **retention path** (Memory Profiler snapshot path to a GC root, or a holder walk from statics / GC handles).
- A stack taken **at the moment of an error** (allocator misuse, an `Allocator.Temp` used off its thread, an exception) does prove the cause: it records the faulty call itself.
- **Measured.** Recorded stacks are truncated (about eight frames of the application in that case; constructors invoked by reflection end at the reflection call): the screen/XML/asset that asked for a control is usually absent. Instrument creation: record, at construction, which screen/template/data line asked for the control (a cheap field or a weak registry), so a survivor can be attributed. Data such as an XML path never appears in a stack.

### 13.2 What a native census can and cannot see

- **Source.** A `VisualElement` gives back its native style data and layout node only through: its finalizer (`VisualElement.cs` l.1970-1993), explicit `ReleaseResources()` (l.2023-2058, refused with a parent or children), or `Clear(VisualElementClearOptions)` / `hierarchy.Clear(options)` on an ancestor; the queued node is freed by `LayoutManager.FreeNode` during `Collect()`/`TryRecycleNodes()` (at most 100 per call) or one per node creation (`LayoutManager.cs` l.392-447). Detaching from a panel releases nothing. An element never attached releases only at finalization.
- **Source.** `PanelRenderer` destruction releases its whole attached tree itself (`PanelRenderer.bindings.cs` l.475-488, 731-739). A native census taken after that can therefore only see elements left **outside** the panel tree.
- **Measured.** Consequently a native count of 0 says nothing about managed retention of elements already released: in that audit, after the panel's release, hundreds of contexts and thousands of controls stayed reachable after 5 collections and 5 s, while the native "port share" read 0 on every run. A fix that removes the native trace (for example releasing detached popups explicitly) does not prove that the retention is gone. Watch managed survivors separately (a weak registry of the types of interest, counted after collections).
- **Source.** Style blocks are copy-on-write (`StyleDataRef.cs` l.110-117): a native style block is counted only for an element that wrote one in its own right. Containers sharing a default block do not appear in a census, retained or not: "no container in the census" does not mean "no subtree retained". Distinguish style-data blocks (`StyleDataRef<T>.RefCounted.Create`, an inline style's copy-on-write) from layout nodes when reading stacks.
- **Measured.** `CheckForLeaks` can count allocations with no printed stack: compare the total with the sum of the printed blocks and report the difference (in that audit, about 200 allocations without a stack against 4 with one); do not hide it.

### 13.3 Census timing window

- **Source.** The finalizer only queues the layout node (into a `ConcurrentQueue`); the node and its style data are freed at a later recycle: the next UI update (`UpdatePanels` in Player/Play Mode, `UpdateSchedulers` in the Editor, at most 100 nodes each), one node per node creation, or domain unload (§2, "Who drains the recycle queue"). A census tool that reads the queue must let an update run, or trigger the recycle itself, between its collections. A census that does `GC.Collect(); GC.WaitForPendingFinalizers(); GC.Collect();` then reads the queue can miss an element that becomes finalizable only at the **second** collection: neither finalized nor queued, it is counted as leaked.
- **Rule.** Repeat `GC.Collect()` + `GC.WaitForPendingFinalizers()` + recycle until two passes in a row change neither the recycle queue nor the finalizer count (the internal `VisualElement.s_FinalizerCount`, read by reflection, l.1970), with a bound; count only then. An element held by a root is never finalized: it stays counted, nothing is masked.
- **Measured.** A deterministic experiment separates a timing false positive from real retention: build N detached controls (with their detached parts), drop them, count with no collection (all counted) and after 3 collections (none counted if nothing retains them).
- **Hypothesis.** Mono's conservative stack/register scanning (Boehm GC) could keep a detached subtree alive on some runs and explain intermittence. Not proven in that audit.

### 13.4 Editor noise to separate from the game

- **Measured.** Per-Play growth of Editor ScriptableObjects (`EditorWindowViewData`, `FilterFunctionDefinition`, `TestRunnerApi`, `Tools`, `HideAndDontSave`), UIR materials (`Hidden/UIR/ColorEffect`, `Unlit/Color`), USS class-list records (`StyleClassList`) kept by UI Toolkit, and the root of a PanelSettings asset's panel, which outlives Play (see §7.1 for when the panel is disposed). Prove it with two Plays of an empty scene before attributing it to the project. Count these separately in any census.
- **Hypothesis (open lead).** The holder of an intermittent retention can be in the Editor (selection, Inspector, window state): the runs with residue coincided with a particular Editor state at the first Play (small numbers, criterion chosen after the fact). Test with selection cleared and Inspector closed, and in a Development Player.

### 13.5 Holder search and its limits

- Check statics emptied only on detach (§3.1): per-panel ticker dictionaries `Dictionary<IPanel, …>`, hover/mouse-over trackers, registrations on a `visualTree` kept by an asset, script/Lua bridge tables keyed by elements.
- **Measured.** A walk from the application's statics and UI Toolkit's statics found no holder in that audit. Such a walk does not see: statics of other assemblies (Editor, engine, mscorlib), `ConditionalWeakTable` entries, GC handles, thread stacks. Only a Memory Profiler snapshot taken while the retention is present closes the question.
- In a table whose value reaches its own key (a dictionary from element to a closure that captures the element), the entry stays retained as long as the table is: this is ordinary strong retention, not a GC artefact. A `ConditionalWeakTable` avoids it only if the value does not escape elsewhere.

### 13.6 Method

- An intermittent defect at about 1 in 5 to 1 in 20 runs is not refuted by 3 clean runs; compute how many runs are needed before calling it gone, and keep the same sequence.
- A probe placed in a constructor (or any added tracking) can change what the GC sees; compare frequencies with and without it.
- Keep per-session logs (UI, scripting, census) so that teardown order can be compared between runs with and without residue.
- Status vocabulary: "leak risk: retention observed, root unknown" rather than "confirmed leak" until a root is named. Withdraw earlier claims explicitly when new runs contradict them.
