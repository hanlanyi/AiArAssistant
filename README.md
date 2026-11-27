# AAA: Atto, Acco, Anno

![AAA architecture](pics/architecture.svg)

**AAA** is a mixed-reality assistant for **Meta Quest**. It is named after the three agents
that live in it. You talk to it in plain language. The agents reason about your request and
change the room around you: they spawn objects, fly to a work spot, or reshape their own body.

Project page: **<https://hanlanyi.github.io/aaa/>**

> **Branches:** active code is on **`vibecoding`**. `main` holds the project introduction only.

---

## The three agents

| Agent | Role | Tools |
| --- | --- | --- |
| **Atto** | Answers and plans. Atto talks to you, decides what to do, and delegates step by step. Its `FinalAnswer` is what you see. | `delegate_to_executor`, `transform_anno`, `anno_go_home`, `clear_cubes` |
| **Acco** | Builds. Acco flies to the target spot and places cubes. | `spawn_cube` |
| **Anno** | Changes shape. Anno's body is 27 voxels (3×3×3) that rearrange into a preset: `cube`, `plane`, `pillar`, `stairs`, `pyramid`. | Driven by Atto |

The three agents stand in a loose line in front of you, next to the chat panel. When you turn
around, they follow. An agent away on a task flies back to its slot afterward.

## How one turn runs

1. You type in the headset panel. The client attaches scene context: room anchors from Meta's
   MR Utility Kit and the objects already spawned.
2. Atto runs a ReAct loop. It calls the model, parses `Thought` / `Action` / `Observation` /
   `FinalAnswer`, runs the tool, observes the result, and repeats.
3. A delegation tool runs the sub-agent inline. The result comes back as Atto's next
   `Observation`, so there is no separate scheduler.
4. Tools change the scene: a cube spawns, an agent flies, or Anno morphs.

## Design choices

- **Local model, no cloud.** Every agent calls an OpenAI-compatible endpoint served by LM Studio
  on a PC in the same LAN (default model `qwen/qwen3.6-35b-a3b`, port `1234`). You can retype
  the endpoint inside the headset.
- **Unity is the runtime.** Agents, tools, prompts and memory all live in the Unity 6 client.
  No Python server sits in the loop.
- **Shapes are data.** Each Anno preset is 27 voxel cells in `anno_shapes.json`. Adding a shape
  needs no recompile.
- **Fix the prompt, not the parser.** When a small model's output breaks tool parsing, the prompt
  changes and the parser stays strict.
- **Test both sides.** A "give me a cube" test passes only if the answer says so *and* a cube
  exists in the scene.
- **SDK behind an interface.** Meta SDK calls sit behind a platform layer with a null
  implementation, so tests run headless.

## Try it without a headset

The `vibecoding` branch has a **Virtual Showcase**: a virtual room with a floating AR chat panel
and a scripted camera. It runs through 17 scenarios in three acts: Atto answers questions, Acco
builds and clears the room, and Anno morphs through its shapes. The same 17 scenarios also run
as a live PlayMode end-to-end test suite.

```bat
Start_AAA_Showcase.bat
```

The launcher starts LM Studio and loads the model, builds the Windows player if needed, and
opens the window. Controls: `V` camera · `P` panel · `Space` pause · `N` next · `R` replay.

## Stack

Unity 6 (URP) · Meta XR SDK / MR Utility Kit · Meta Quest (Android) · LM Studio · OpenAI-compatible
chat API · scripted build-and-deploy over `adb` · EditMode + PlayMode tests.

## History

The project started in 2024 with AR experiments and a first local LLM. In 2025 agent routing
moved into an MCP server with a Python host ([2025 write-up](https://hanlanyi.github.io/2025/06/11/2506-AI-AR-Assistant/),
[original overview](pics/overview.png)). In 2026 the runtime moved into the Unity client, and
Atto, Acco and Anno were added one by one. The Python backend under `AI/` is kept for reference
only.

## License

See [LICENSE](LICENSE).
