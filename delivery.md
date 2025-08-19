# Exercise chosen
I choose the Agent exercise.

# What I inspected first & why
- Firstly, I read through the code and figure out the overall structure and workflow loop from the orchestrator: plan -> route -> debate -> judge -> verfiy -> (optional improve if budget allows) -> update router; the reason is to grasp the general idea of the system: what it is trying to do, what are the components and how they are connected;
- Then I read more details about each component (planner, router, judge, verfier), see how they are constructed, any assumptions they made and how they interact.
- Lastly, I looked back at the orchestrator that I focused on in the beginning, while keeping the component-level knowledge in mind, and attempt to inspect what are the important points that could be improved in an hour of work.

# Main problems I see and how to fix them (high impact)
## 1. Free-form model outputs
- The problem: the model output is in free-form text, which makes the downstream selection and verification less stable, less organized and it leads to more hallucination. By experience from real world scenarios, we can unleash a much greter power of the LLM when organizing the output in a pre-defined structure to increase the performance and the stability.

- The fix: we provide a strict JSON structure for the answer output (with clearly defined answers, claim and confidence), with a safe fallback to the original text. 

- The impact: this simple fix is a quick win on the system design, because with the JSON structure it allows further guardrails and extensibility (such as adding a more detailed or specific rationale from the LLM, adding certain voting mechanisms like majority votes, etc).

## 2. Weak math detection and routing
- The problem: it is hard to ignore that our HeuristicPlanner choses between "math" and "reason+summarize" (choosing the skill does have a big impact for the downstream) with 1, a heuristic that seems to be overly broad, it is a math problem as long as it sees a digit in the text, which is quite common in non-math problems, and 2, no further adjustment of the K-models, even though math problems are often deterministic, by experience, the LLM performs much better if we tune the model to be more deterministic and lower the randomness.

- The fix: we add more logic to decide if it is a math problem (either contianing digits and math operators, or containig certian math terminologies as the prompt could be just a text-only description). If a task is classified to be a math problem, we set the k_models=1 and lower the sampling temperature to make the outputs deterministic.

- The impact: The second simple fix gives us a more accurate routing of tasks, less wasted cost with math problems, and more reliable math answers.


# If I had 2 weeks to work on this what would I do
- I could refactor the current code into a framework such as LangGraph and put each component (planner, debate, judge, verifier) into LangGraph nodes and connect them with edges, to ensure better code orgnaization, maintainability and extensibility.
- I could work on a better task classifier of the math vs reasoning + summary, with some prompt eingeering such as "few shots" (providing some examples) instead of the current 0 shot strategy.
- I could extend the current JSON schema to add more claim/rationale guardrails, as well as deterministic logic checks (no duplicates, no contradictions etc) before even hitting the verifier, which could reduce costs by preventing obvious errors.
- The current judge could also be improved, and its result could also be organized into JSON structure: adding scores per criteria, adding a smoother reward signal in-between [0,1] instead of the current binary strategy.
- Add more configurable parameters (temperature, max token etc) in each step  --- by experience, it is often necessary to break down and tailor each step and fine tune them separately, in order to generate a better final result.  