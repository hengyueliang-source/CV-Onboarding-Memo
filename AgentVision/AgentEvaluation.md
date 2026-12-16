# Designing Production Agents by Working Backward from Evaluation

Last updated: December 16, 2026

Author: Hengyue Liang

# Tenet

**Design the agent and its harness by working backward from how we’ll evaluate and maintain the service in production.** Our architecture determines how quickly and reliably we can tell whether a change improves the agent or introduces a regression.

# Philosophy

**Maximize independent testability and minimize coupling between components.** In practice, we should be able to do three things.

- **Test a tool in isolation** by calling its backend endpoint directly and verifying the result and any side effects.
- **Replay a single decision** by giving the model the recorded context and inspecting its next action without executing it.
- **Resume a task from a checkpoint** by restoring the agent’s context and the environment just before a failure.

Without these capabilities, even a one-line change to the system prompt can leave us choosing between running an expensive end-to-end test suite and shipping with little idea of what might break. Targeted tests give us fast feedback on the behavior we intended to change. A smaller sample of end-to-end tasks helps us catch unexpected regressions elsewhere.

## 1. An ideal evaluation pyramid

Suppose we change one line in the system prompt to encourage the agent to look up missing information before asking the user. How much of the service do we need to run to find out whether the change worked?

Consider a simple agent with one LLM and a flat catalog of $N$ deterministic tools, including an endpoint that queries a ticket database. A user asks the agent to reassign Alice’s unresolved, high-priority tickets to Bob. We can test the same task at five levels, each answering a different question.

| Level | What we want to know | How we test it | Model calls per case |
|---|---|---|---|
| **L1 · Tool test** | Does the query return exactly the matching tickets? | Run the tool against a known dataset and compare ticket IDs. | 0 |
| **L2 · Single-decision replay** | Does the agent look up Alice’s ID before asking the user? | Rebuild the model request from a recorded interaction. Inspect the proposed action without executing it. | 1 per version |
| **L3 · Partial rollout** | If the lookup finds two people named Alice, does the agent resolve the ambiguity before changing any tickets? | Resume from a checkpoint and execute the agent’s next few actions in a simulator. | Typically 2–5 for a short test |
| **L4 · Full simulated task** | Does the agent reassign exactly the right tickets within budget? | Run a held-out task from the beginning. Check the final state, action history, and cost. | Full task |
| **L5 · Production evaluation** | Do users complete more reassignments with fewer unnecessary questions? | Compare decisions on shadow traffic, then measure user outcomes in a monitored A/B test. | Varies with live traffic |

Most tests belong at the base of the pyramid, where feedback is fastest. Each step up covers more of the service and generally costs more to run. Also see Appendix A below for an example of L2 replay.

For routine changes, start with the relevant L1–L3 checks. Once they pass, run a targeted sample of L4 tasks. Schedule the broader L4 benchmark independently to catch failures the narrower tests miss.

### When replay (L2) becomes a rollout (L3)

The difference between L2 and L3 is what happens **after the model chooses an action**. At L2, we stop and grade the choice. At L3, we restore the agent’s context and the simulated environment at the same point in time, execute the chosen action, and let the agent respond to the result.

**A different path can still be correct.** Suppose the recorded agent searched by first name and found two people named Alice. The updated agent uses a team name the user already supplied and finds one match. Replaying the original two results would hide the benefit of the more precise query. The simulator must return fresh results, and the grader should check whether the agent identified the right person and respected the task constraints.

## 2. Design the service around evaluation boundaries

Working backward from L2 and L3 gives us our first design requirement. The harness must separate choosing an action from executing it. That lets us stop after the decision at L2 or continue in a simulator at L3. We can derive a requirement from each level in the same way.

| Evaluation | What the harness must support |
|---|---|
| **L1 · Tool tests** | Expose each tool through an explicit contract so tests can call it directly and verify side effects. |
| **L2 · Single-decision replay** | Reconstruct the model’s inputs and separate action selection from execution. |
| **L3 · Partial rollouts** | Restore the state of both the agent and the environment, then generate fresh observations for each action. |
| **L4 · Full simulated tasks** | Swap in a simulator without changing the agent loop and let an independent grader inspect the outcome. |
| **L5 · Production evaluation** | Link each run to its model, prompt, and tool versions and record user outcomes, latency, and cost. |

## 3. Implications for multi-agent SaaS services — DTE vs. AaT

Suppose our service supports three largely independent trades. Vertical A handles flooring, vertical B handles plumbing, and vertical C handles roofing. An engineer adds one line to the flooring takeoff instructions.

> When several revisions of a floor plan are available, use the latest approved revision.

How much of the plumbing and roofing behavior do we need to retest? The answer depends on which agents see the new instruction and which workflows use the flooring results.

### Two ways to expose the same tools

**Direct Tool Exposure (DTE)** gives one agent a flat catalog of tools across all verticals. The master agent decides which tools to call and how to interpret their results.

```text
                   Master Agent
                  /     |      \
                 /      |       \
          A1 A2 A3   B1 B2 B3   C1 C2 C3
          └──┬───┘   └──┬───┘   └──┬───┘
          Vertical A  Vertical B  Vertical C
```

**Agent as a Tool (AaT)** gives the master agent a catalog of specialized agents. The master agent delegates work and coordinates the results. Each vertical agent owns its instructions, tool catalog, and decisions about how to complete its part of the task.

```text
                   Master Agent
                  /     |      \
                 /      |       \
           Agent A   Agent B   Agent C
             /|\       /|\       /|\
          A1 A2 A3  B1 B2 B3  C1 C2 C3
```

Both designs let us test individual tools at L1. The difference shows up at L2. With DTE, the shared system prompt is part of the **model input** for every request. Adding the flooring rule changes that input for plumbing and roofing requests, too. That urges us to sample those verticals for regressions - and the actual test coverage we need depends on the risk of the change - and more than often, we don't know the risk; see Appendix B for an example.

With AaT, we can put the rule in Agent A’s private prompt. If a plumbing workflow never invokes Agent A or uses its results, the inputs to that workflow remain unchanged as long as the shared configuration stays the same. A request that combines flooring and plumbing still needs an integration check.

### Separate customer intent from trade-specific execution

**The master agent interprets what the customer wants. Each vertical agent decides how to carry out its part of the work.** A shared contract for requests and results lets each team develop and evaluate its agent independently.

Suppose a customer asks a question about the current project.

> How many square feet of flooring do I need on the second floor, excluding bathrooms? Use the latest approved plans.

The master agent translates that request into a task the flooring agent can accept.

```yaml
vertical: flooring
task: quantity_takeoff
project_id: project_042
floor: 2
exclude_room_types: [bathroom]
drawing_revision: latest_approved
unit: sq_ft
```

Customers can phrase the request in many ways. The contract defines which tasks the flooring agent accepts, what each field means, and what the result must include. For example, the agent should return the measured area, the units, the drawing revision, and a list of any rooms it could not measure. If a room’s dimensions are illegible, its area is **unknown**. Reporting zero would silently understate the total.

This division gives each team a distinct evaluation goal.

- **The master agent team** tests whether the agent understands varied requests, asks for clarification when needed, delegates to the right trades, and communicates the results without losing exclusions or caveats.
- **Each vertical team** tests how accurately, reliably, and efficiently its agent executes a well-defined task across a range of drawings and project conditions.

### Apply the evaluation pyramid recursively

Each vertical agent has its own evaluation pyramid. The master agent has one for delegation and coordination. **A single tool call from the master agent can represent an entire L4 task for the flooring agent.**

| Level | Flooring agent | Master agent and customer experience |
|---|---|---|
| **L1** | Does the drawing lookup return the correct revision dates and approval status? | Does the delegation interface reject requests outside the customer’s project permissions? |
| **L2** | Does the agent select the latest approved plan when a newer draft exists? | Does the master agent delegate the task to the flooring agent and preserve the requested floor, exclusions, revision policy, and units? |
| **L3** | If no approved plan exists, does the agent flag the missing plan before measuring? | If the flooring agent cannot measure a room, does the master agent label the total as partial? |
| **L4** | Can the agent calculate the correct area from a held-out drawing set within budget? | Can the agents turn the original request into an accurate answer with the correct scope and units? |
| **L5** | How often do users correct the drawing revision used for a takeoff? | How often do users complete a takeoff without restating their requirements? |

To test the master agent **in isolation**, replay a matching recorded response or supply a mock result with one unmeasured room. We can then check how the master agent explains a partial total without rerunning the takeoff.

To test **the complete customer experience**, run the agents together on the same task in a sandbox and monitor outcomes in production.

If a customer receives an incorrect total, the recorded handoff helps us locate the failure.

1. Did the master agent include the bathroom exclusion in the task it sent?
2. Did the flooring agent apply that exclusion to the correct drawing and report any unmeasured rooms?
3. Did the master agent preserve the units and caveats when it presented the result?

## 4. Additional architectural advantages of AaT

### Capability transfer

Can a master agent benefit from a stronger vertical agent even when the master agent would struggle to perform the task itself?

In [a preliminary study of AaT](https://arxiv.org/abs/2612.08227), my coauthors and I investigated this question using a simulated document management service. Each task could be specified up front and completed by a single service. We compared how well each model performed when it called tools directly and when it delegated the task to a service agent powered by Opus.

| Master agent model | DTE | AaT with Opus as the service agent |
|---|---:|---:|
| Qwen3 32B | 11.0% | 94.7% |
| DeepSeek-V3.2 | 33.3% | 95.0% |
| Haiku | 47.7% | 93.7% |
| Opus | 96.3% | 95.3% |

The largest gains came on tasks the master agent struggled to perform on its own. Opus achieved similar success rates whether it called tools directly or delegated to another agent running Opus. **Capability transfer** explains why different master agents could achieve similar results by delegating to the same strong service agent.

In practice, this suggests that we can concentrate domain-specific reasoning capabilities in vertical agents while selecting the master agent’s LLM primarily for its ability to understand customer intent, delegate tasks accurately, and synthesize results. This creates opportunities to use a less expensive master agent without compromising domain-specific execution quality.

### 4.1 Independent model selection and cost optimization

We can use each agent’s evaluation pyramid to shortlist models for its role. The master agent team can test whether a faster model preserves scope, units, and exclusions across varied customer requests.

### 4.2 Vertical-specific fine-tuning and post-training

The same execution trajectories and evaluation infrastructure we use to diagnose failures can support vertical-specific model post-training. Over time, each vertical team could fine-tune smaller models using verified domain-specific examples and optimize its agent harness accordingly.

This creates an opportunity to develop highly specialized, cost-efficient in-house agents while reducing our dependence on expensive frontier model APIs.

### 4.3 Token and context efficiency as the service scales

Adding tools to a flat catalog can increase the amount of context required for every request. The master agent may need more instructions for selecting tools and more tool definitions in its context. If we narrow the catalog to a shortlist for each request, we also need to evaluate how reliably the shortlist includes the right tools.

With AaT, the master agent sees a single interface for roofing tasks. The roofing agent loads the detailed tool definitions only when invoked. This approach has two potential benefits.

- **Token efficiency.** Processing fewer input tokens can lower inference costs.
- **Context efficiency.** Including fewer tool definitions in the master agent’s context window leaves more room for customer instructions, relevant observations, and task history.

### 4.4 Limitations

The [study’s scope](https://arxiv.org/pdf/2612.08227#page=9) leaves an important question open for our service. How much capability transfers when the master agent must clarify an ambiguous request or coordinate several trades?

Consider a customer who requests flooring and plumbing takeoffs from the same plan revision. Each agent could pass its own benchmark and still return quantities from different revisions. At L3, supply two results with conflicting revision IDs and check whether the master agent catches the mismatch. At L4, run both agents together and verify that the final quantities come from the requested revision.

**Use the vertical benchmarks to choose promising changes. Use the customer’s complete task to decide whether to ship them.**

## 5. Next steps

### 5.1 Agree on the design principles across teams

Let’s review this proposal with stakeholders across the teams that build, operate, and evaluate the service. Do we agree on what a successful customer outcome looks like, which capabilities we need to test independently, and where delegation makes sense? Where we disagree, let’s work through a concrete customer workflow and revise the proposal together.

### 5.2 Design the system from the top down

Once we agree, we’ll use this document as the **source of truth for our design principles and evaluation requirements**.

1. **Define success for the customer.** What must the combined takeoff include, and how will we verify that both trades used the requested plan revision?
2. **Assign responsibilities.** Decide which parts of the workflow belong to the master agent, each vertical agent, and the underlying tools.
3. **Specify the interfaces and tests.** Define what each component receives and returns, where we capture state for replay, and how we’ll test each handoff and the complete workflow.

The first design should trace one customer request through the system and show how we would detect and isolate a failure at each step.

## Appendix A : Trajectory Replay Illustration

A full task can contain many model calls. A recorded trajectory gives us a separate evaluation opportunity at each decision point.

```text
S0 ──A0──► S1 ──A1──► S2 ──A2──► S3 ──A3──► Success

S = Agent-visible state
A = Agent decision
```

At a given decision point, hold the history and available tools constant. Then rebuild the model request for each version of the prompt.

```text
Recorded state S2
       ├──► Original prompt ──► Decision A2
       └──► Updated prompt  ──► Decision A2′
```

## Appendix B: example of unknown risk of a simple prompt change.

In my prev. company, we once add one line of prompt change to our browsing agent:

```
If you encounter captcha, do not proceed and directly return with message "Task failed due to Captcha".
```

Everything else was kept unchanged.

Despite the fact that the browsing agent does not always return when it encountered captcha, the agent itself start to not follow a strict JSON output schema instructed at the bottom of the system prompt - what a unknown risk.



