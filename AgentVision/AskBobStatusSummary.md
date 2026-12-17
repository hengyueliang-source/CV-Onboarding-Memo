# Bobyard Agent Status Report

## 1. Platform Runtime Infra

The platform agent (Ask Bob) is designed with a concept to maximally leveraging out-of-the-box agent building SDK:
- LLM backbone - OpenAI (GPT 6.2 sol)
- Orchestration (harness) - Mastra
- Backend tool endpoints (with access controls) - Django

The advantage:
- Built-in handling of prodcution environment, such as error handling, session management, human-in-the-loop support, concurrence, etc.
- Simplified agent dev experience on a higher abstract level.

The disadvantage:
    - Lose the fine-grained control for latency, cost optimization.

#### Recommendation

No need to change. Continue with the existing process:
- Ask Bob is a general, standard chat bot experience, which benefits the most of the standardized agent SDK.
- Top priority is making things work, rather than optimization.
- For future token economy, the largest gain comes from down grading the LLM backbone, which can be easily tested with logged production data.


## 2. Platform Eval Infra

The platform eval infra current supports the following:
    - Simulation environment: end-to-end agent execution with mocked tool calling
    - Sandbox environment: end-to-end exeuction with actual tool calling

#### Recommendation

1. No need to change the infra. Both are essenstial components for agent evaluation, no matter platform master chatbot agent, or vertical sub agent (as a tool).
2. Make the evaluation more targeted (following the agent eval pyramid), with standardized, hierarchical output metric for each agent component (tool accuracy, single step inference accuracy, short-horizon planning success rate, end-to-end task success rate, etc)
3. Make the data pipeline serving the simulation / sandbox environment a general service which can be reused by vertical sub agents - write, store, read, replay sampling.


## 3. Vertical service (sub) agents building

Currently the platform intergrates only three sub agents as tool, all are build by different stack:
    - Two are scripted workflows (fixed transition logic) with individual steps asking LLM intelligence (OpenAI and Gemini)
    - One fully dynamic agent built on top of OpenAI agent SDK

#### Recommendataion

1. *No need to consolidate* the vertical service (sub) agent building to a unified framework:
    - Standardized agent SDK creates too much slackness and resource waste, whereas a vertical service (sub) agent may not need to be a chatbot structured agent at all (e.g., a prescribed workflow).
    - Simple agent harness is easy to build with AI coding tool
2. No need to invest in the "optimal agent harness per trade":
    - An "optimized" agent harness per trade is likely to bring no more than 2% of task completion rate, than using a out-of-the-box harness, such as OpenAI Agent SDK, with the risk of far worse error recovery, edge case handling, etc.
    - Directional suggestion for vertical agent building: use Agent SDK if the service agent needs large degree of reasoning flexibility; use scripted workflow if the trade takeoff can be described with deterministic logic, with LLM acting only as a condition checker.  

## 4. Vertical service (sub) agents evaluation

Current status: N/A

#### Recommendation:

Vertical trade owner owns the evaluation of the vertical agent, which includes the following:
- Follow the agent evaluation pyramid, implementing the targetted, hierarchical test suites.
- Minimal requirement: provide L4 level offline evaluation benchmark upstream - This is will serve as the L1 level (tool accountability test) for the master Ask Bob Agent.
- Best practice: Reuse the data pipeline provided by the platform team; vertical owners own the data adpter, evaluation instrumentation, and judge signal.


## Best future opportunity

Cross team alignment on the agent evaluation pyramid. Once aligned, instrument how platform team supports the agent evaluation data pipeline, including:
1. Write, store, read, update (Note: this is for agent evaluation (trajectory), not the dataset storage for CV models)