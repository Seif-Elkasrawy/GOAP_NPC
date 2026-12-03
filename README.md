# GOAP NPC (thesis fork): cooperative multi-agent planning for Unreal Engine 5.7

This is a fork of [narratech/GOAP_NPC](https://github.com/narratech/GOAP_NPC), the Goal-Oriented Action Planning plugin by Narratech Laboratories. I extended it for my Master's thesis in Visual Informatics at the Faculty of Informatics, Masaryk University: the plugin was ported to Unreal Engine 5.7, its planner and controller were reworked, and a coordination layer was added so that several NPCs can work together on a shared objective and recover when a task fails or an agent is lost.

The demo project that exercises every feature, including a twelve-agent bank heist, is [Seif-Elkasrawy/GOAP_NPC_Demo](https://github.com/Seif-Elkasrawy/GOAP_NPC_Demo).

Seifeldin Elkasrawy, Masaryk University

---

## Requirements

- Unreal Engine 5.7, Win64 (as set in `GOAPNPC.uplugin`)
- A C++ project (the plugin is distributed as source)

## Installation

1. Copy the `GOAPNPC` folder into your project's `Plugins` folder.
2. Right-click the `.uproject` file and choose **Generate Visual Studio project files**.
3. Build the project and open it in the editor. The plugin is enabled through the `.uproject` or **Edit > Plugins > AI > GOAP NPC**.

## What the fork changes

### Single-agent planning

- **Per-agent action instances.** Each controller creates its own instances of its action classes at `BeginPlay`, so agents no longer share state through the class default object.
- **Planner search.** The open list is a binary heap with lazy deletion, so the cheapest node is taken without scanning the whole list. Actions are indexed by their effects, so only actions that can satisfy a missing atom are considered. The heuristic sums the cost of the cheapest action that produces each missing atom.
- **Tri-state action result.** `doAction` returns `EGOAPActionResult`: `InProgress`, `Succeeded` (effects are applied) or `Failed` (reported to the controller). An unwired return pin defaults to `InProgress`.
- **Event-driven replanning.** A cached plan is kept until something invalidates it: a new goal, a changed world state, a failed action, or the plan running out. An agent whose goal is already satisfied waits for an event. An agent with no plan retries every `noPlanRetryInterval` seconds (default 1). `GOAP.EventDrivenReplanning 0` restores replanning on every call, as a baseline for comparison.
- **Failure memory.** A failed action receives a cost penalty (`failurePenalty`, default 10) that decays over time (`penaltyDecayRate`, default 0.5 per second), so the planner tries another approach. After `maxFailuresPerGoal` failures (default 6) the agent gives up on its goal, which `hasGivenUp()` reports.
- **Targets.** `findClosestTarget` picks the nearest actor of the action's `targetsType`, excluding the agent itself. Targets are held as weak pointers, so a destroyed target reads as `nullptr`.
- **Fixes:** a memory leak in `AGOAPController`, uninitialised pointers, dead code, and header comments on every class.

### Squad coordination (`AGOAPSquadCoordinator`)

Place one coordinator in the level and fill in its properties.

- **Tasks** (`FSquadTask`): goal atoms, a priority, a location and an optional name. Every tick, unassigned tasks are given to free squad members, highest priority first and nearest agent first, through the agent's `setGoal`. A task is complete when its goal atoms hold in the assigned agent's world state. `AddTask` adds tasks at run time.
- **Broadcast objects.** Any actor that implements `IGOAPBroadcastable` (`IsConditionMet`, `GetBroadcastAtom`) is watched. Once its condition is met, its atom is pushed to every squad member once, and agents waiting for that fact replan. This is how phases of a shared objective are chained.
- **Lost agents.** If a task's agent is destroyed, the task returns to `Unassigned` and goes to another agent.
- **Handback.** If an agent gives up, the task is handed to another agent and the first one is excluded from it. If nobody eligible is left, the task becomes `Failed`. Optional retry: `failedTaskRetryCooldown` (0 = never) and `maxFailedTaskRetries` (default 3).
- **Preemption** (`bEnablePreemption`, off by default). A task with no free agent may take an agent from a task at least `preemptionMargin` lower in priority, lowest priority first, then nearest. The preempted agent is not excluded and gets no failure count.
- **Objectives** (`FSquadObjective`): a name and the names of the tasks that must all complete. `OnObjectiveCompleted` fires once when they do. An objective fails automatically when a required task has failed for good, and `FailObjective(Name)` fails it from game code. Tasks whose objectives have all failed are no longer assigned. A required task name that matches no task is reported at `BeginPlay`.

## Quick start

1. **Actions.** Create Blueprint subclasses of `GOAPAction`. Set `cost`, `targetsType`, `preconditions` and `effects`, and implement `checkProceduralPrecondition` (can the action run now?) and `doAction` (one step of the behaviour, returning `InProgress`, `Succeeded` or `Failed`).
2. **Controller.** Create a Blueprint subclass of `GOAPController`. Fill in `actions`, the starting `currentWorld` and, for a single agent, `desiredWorld`. Call `executeGOAP` regularly, for example from Event Tick through a short Delay.
3. **Squad.** Place a `GOAPSquadCoordinator`, add the pawns to `squadMembers`, author `tasks`, and optionally add `broadcastObjects` and `objectives`. The coordinator sets each agent's goal, so `desiredWorld` can be left empty.

Two rules that save debugging time:

- A fact shared through a broadcast object should appear only as a precondition, never as an action's effect. Otherwise any agent can plan to produce it itself and nobody waits.
- A precondition `atom = false` is only satisfied if the atom is present as `false` in the world state. A missing atom does not count as false.

## Debugging and profiling

| Console variable | Default | Effect |
|---|---|---|
| `GOAP.DebugDraw` | 0 | 0 off; 1 status label above each agent and a marker at each squad task; 2 adds the current action and step, failure count, goal and a line to the target |
| `GOAP.EventDrivenReplanning` | 1 | 1 replan only on events; 0 replan on every `executeGOAP` call |
| `GOAP.LogSquad` | 0 | Log coordinator events: assignment, preemption, completion, handback, failure, retry, broadcast |
| `GOAP.LogActions` | 0 | Log every action result and replan request |
| `GOAP.LogStats` | 0 | Log planner expansions and time per plan |
| `GOAP.LogNodes` | 0 | Log each node expanded during planning |
| `GOAP.LogCandidates` | 0 | Log why each candidate action was accepted or rejected |

- **Visual Logger** (Tools > Debug > Visual Logger): agent events are recorded under `LogGOAPAgent`, coordinator events under `LogGOAPSquad`.
- **Profiling:** planner and coordinator work is wrapped in CPU trace scopes for Unreal Insights, and the CSV Profiler category `GOAP` records per-frame statistics (`csvprofile start` / `csvprofile stop`).
- Drawing, Visual Logger and CSV code compile out of Shipping builds. Keep the logging variables at 0 when measuring performance.
- The original `debug` flag on the controller still works but is superseded by `GOAP.DebugDraw` and the Visual Logger.

## Known limitations

- Tasks are predefined. The coordinator allocates them but does not decompose an objective into tasks.
- One agent per task. Group tasks (one task for several agents) are not implemented.
- Targets are not reserved across agents, so two agents can head for the same target. The failure memory recovers, at the cost of a failed action.
- An agent whose task has no possible plan keeps it indefinitely. It never fails, so it is never handed back.
- Failure knowledge is per agent and per action, not shared between agents and not tied to a specific target.
- Nothing cancels an agent's goal from outside except a new `setGoal` (for example through preemption).
- Facts are booleans, and a broadcast atom is announced once and is not withdrawn.
- Completion is tracked per task goal, not per agent. A task whose goal atoms are already true in the receiving agent's world state completes the moment it is assigned, so a task left by a lost agent can be credited to an agent that has already achieved the same goal.

## License

MIT, see [LICENSE](LICENSE). Original work copyright Narratech Laboratories; modifications copyright Seifeldin Elkasrawy. Original plugin page: [narratech.com/project/goap-npc](https://narratech.com/project/goap-npc/).