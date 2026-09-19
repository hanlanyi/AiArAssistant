# AAA — Atto, Acco, Anno

**AAA** is a mixed-reality assistant for Meta Quest, named after the three agents that live in
it: **A**tto, **A**cco and **A**nno. You talk to it in natural language, and the agents reason
about your request and change the scene around you — spawning objects, flying to a work spot,
or physically reshaping their own body into a new form.

Everything runs against a **local, OpenAI-compatible LLM endpoint** (LM Studio on a machine on
the same LAN). There is no cloud service and no required Python server in the loop.

---

## Current State

The **Unity client is the runtime.** It owns the conversation agents, the tool registry, the
prompt configuration, the memory/summarization layer, and the LLM provider.

- Unity **6000.0.26f1**, URP, Meta XR / MR Utility Kit, targeting **Meta Quest** (Android).
- Default LLM: LM Studio serving `google/gemma-4-e4b` at `http://<dev-machine>:1234/v1/chat/completions`
  (the endpoint host is editable in-headset and persisted via `PlayerPrefs`).
- EditMode + PlayMode test suites run headless via a PowerShell wrapper.
- The Python material under `AI/` is **legacy / reference only**.

> **Note on branches:** active development lives on the **`vibecoding`** branch. `main` and
> `dev` currently track documentation only.

---

## The Agents

A single user message is handled by a small cast of agents, each with its own system prompt,
memory store, and tool registry. They share one provider and one scene-context store.

| Agent | Role | Tools |
| --- | --- | --- |
| **Atto** (A) | Orchestrator. Plans the request, then delegates step by step. Its `FinalAnswer` is what the user sees. | `delegate_to_executor`, `transform_anno`, `anno_go_home` |
| **Acco** (B) | Executor. Flies to the target position and builds. | `spawn_cube` |
| **Anno** (C) | Shape-shifter. A body of 27 small cubes (3x3x3) that flies to a work spot and rearranges into a preset shape. | — (driven by Atto's tools) |

Sequencing falls out of the ReAct loop rather than a separate scheduler: Atto's delegation
tools *run the sub-agent inline* and feed its real result back as the next `Observation:`, so a
request like *"put a cube over there, then turn Anno into stairs"* is just two iterations of
Atto's normal reasoning loop.

Anno's presets (`cube`, `plane`, `pillar`, `stairs`, `pyramid`) live in
`Assets/Resources/anno_shapes.json` as 27 integer voxel cells each — adding a shape is a
JSON-only change, no recompile. While idle or flying, Anno is a single merged cube; the 27
small cubes are only instantiated for the duration of a morph.

---

## Architecture

```
User text (Quest UI panel)
        |
   UIClient ─────────── UIClientSceneContextStore ◄── Platform/ (Quest | Null)
        |                  anchors + spawned objects     MRUK scene understanding
   MultiAgentCoordinator
        |
   ConversationAgentRuntime (one per agent)
        |   prompt ─► provider ─► parse ─► dispatch tool ─► observe ─► loop
        |
   OpenAICompatibleProvider ─► LM Studio (local LLM over LAN)
        |
   ConversationToolRegistry ─► SpawnCubeTool / TransformAnnoTool / AnnoGoHomeTool / ...
        |
   Scene side effects (CubeSpawner, AgentVisual flight, AnnoBody morph)
```

Key namespaces under `AR/AAA/Assets/Scripts/`:

- **`Conversation/Runtime/`** — `ConversationAgentRuntime`, `ConversationSession`,
  `ConversationTurn`. Runs one turn: build prompt → call provider → parse → dispatch tools →
  update memory, bounded by `maxReasoningLoops`.
- **`Conversation/Providers/`** — `OpenAICompatibleProvider` and its request/response types.
- **`Conversation/Config/`** — `ConversationProviderConfig` (endpoint, model, temperature,
  timeout, memory limits) and `ConversationPromptConfig` (**single source of truth for tool-use
  prompt formatting**; per-agent prompt assets live in `Config/PromptConfigs/`).
- **`Conversation/Parsing/`** — `ReActParser` for `Thought:` / `Action:` / `Observation:` /
  `FinalAnswer:` output.
- **`Conversation/Memory/`** — rolling history plus summarization once the transcript grows past
  `maxCharactersBeforeSummary`.
- **`Conversation/Streaming/` and `Conversation/Debug/`** — stream listener interface consumed by
  the UI, and a debug sink with adjustable verbosity.
- **`Agents/`** — `MultiAgentCoordinator`, `AgentVisual` (flight), `AnnoBody` / `AnnoGrid` /
  `AnnoShapeLibrary` (morphing), plan DTOs, flight debugger.
- **`Tools/`** — `IConversationTool` + `ConversationToolRegistry`; the bridge from LLM intent to
  scene side effect.
- **`Platform/`** — device abstraction with `Abstractions/`, `Core/`, `Null/` (tests and
  headless) and `Quest/`. Meta SDK calls are wrapped here so the rest of the code stays
  SDK-agnostic; `PlatformServicesLocator` picks Quest or Null at runtime.
- **`UIClient*.cs`** — the in-headset panel: chat log, API client, scene context, endpoint bar,
  plus `VrUiPanelDragController` for grab-and-move.

`SampleScene.unity` is the authoritative end-to-end validation scene; `Test Scene.unity` is for
isolation work.

---

## Repository Layout

```
AR/
  AAA/                     Unity 6 client — the active project
    Assets/Scripts/        Conversation, Agents, Tools, Platform, UI
    Assets/Tests/          EditMode + PlayMode suites
    Assets/Resources/      anno_shapes.json
    Assets/Editor/         BuildScript, LLM connectivity probe, prompt setup
  build-and-deploy.ps1     Headless build + adb install + launch on Quest
  run-unity-tests.ps1      Headless test runner
  Docs/                    Design notes and vendored MRUK reference docs
AI/                        Legacy Python prototypes (AAAHost, LocalLLM, command_manager)
openspec/                  Change proposals and specs
pics/                      Documentation assets
```

---

## Getting Started

**Prerequisites**

- Unity `6000.0.26f1` with Android build support
- A Meta Quest headset in developer mode, plus `adb`
- LM Studio (or any OpenAI-compatible server) on the LAN, port `1234`

**Run the LLM**

Load `google/gemma-4-e4b` in LM Studio and start the local server on `0.0.0.0:1234`. Make sure the
headset can reach the dev machine's IP — the endpoint can be retyped from the panel's endpoint
bar at runtime if the address changes.

**Build and deploy to Quest**

```powershell
powershell -ExecutionPolicy Bypass -File AR/build-and-deploy.ps1
powershell -ExecutionPolicy Bypass -File AR/build-and-deploy.ps1 -SkipBuild    # reinstall last APK
powershell -ExecutionPolicy Bypass -File AR/build-and-deploy.ps1 -SkipDeploy   # build only
```

**Run the tests** — close the Unity editor on `AR/AAA` first, or batchmode fails on a project lock.

```powershell
powershell -ExecutionPolicy Bypass -File AR/run-unity-tests.ps1 -UnityExe "<path>\Unity.exe" -TestPlatform EditMode
powershell -ExecutionPolicy Bypass -File AR/run-unity-tests.ps1 -UnityExe "<path>\Unity.exe" -TestPlatform PlayMode
```

EditMode covers the parser, memory store, tool registry, agent runtime, shape library, grid math
and coordinator routing. `LocalLlmConnectivityTests` exercises the real provider against a
locally started LM Studio (`localhost`, `google/gemma-3-4b`) instead of mocking HTTP.

---

## Conventions

- Test tool-driven behavior on **both** sides: assert the user-visible agent output *and* the
  scene-side effect. For the canonical "give me a cube" check, the final answer must contain
  `spawn` **and** a cube must actually exist.
- When the model's output shape breaks tool parsing, fix the prompt in
  `ConversationPromptConfig.cs` (or the per-agent prompt asset) rather than loosening the parser.
- Validate any endpoint or contract change from the Unity path, not with `curl` alone.
- Never commit real secrets; `key.json` is a placeholder.

---

## Legacy Backend (`AI/`)

`AAAHost` (FastAPI + WebSocket), `LocalLLM` and `command_manager` are earlier prototypes from
when agent routing lived server-side. They are kept for reference and are not part of the current
runtime path.

```bash
uv run fastapi dev main.py --host 0.0.0.0 --port 5001
npx wscat -c ws://<host>:5001/api/ws
```

---

## License

See [LICENSE](LICENSE).
