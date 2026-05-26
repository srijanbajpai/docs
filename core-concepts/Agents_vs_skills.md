When to create agents v/s skills

## 

## Agent vs. Skill: Quick Decision

### Create an AGENT when:

You need something that runs independently and makes decisions.

\> Code reviewer that flags bugs  
\> Pipeline monitor that detects failures  
\> Customer support bot that resolves issues  
\> Slack bot that routes messages

You can define it in one sentence:

* "Review Python pull requests for bugs"  
* "Monitor data pipelines for failures"  
* "Handle billing support questions"

You're picking between Haiku (simple) or Sonnet (complex reasoning).

---

### Create a SKILL when:

You're teaching HOW to do something in detailed steps.

\>  "How to clean data with pandas" (multi-step procedure)  
\> "How to write an effective bug report" (template \+ rules)  
\> "How to analyze sentiment in text" (algorithm \+ validation)

Multiple agents will use it.

One skill attached to the Python reviewer agent AND the JavaScript reviewer agent.

It's too complex to fit in an agent prompt.

If your agent prompt is bloated with "how to do X", that belongs in a skill.

It's reusable across different contexts.

A spell-checking skill works for any agent writing text.

---

## The Pattern

AGENT (the orchestrator)  
├─ Makes decisions  
├─ Runs independently  
├─ Picks a model (Haiku or Sonnet)  
└─ Attaches skills \+ MCPs

SKILL (the knowledge)  
├─ Teaches procedures  
├─ Reusable by multiple agents  
├─ Contains detailed steps  
└─ Does NOT run independently

Agents: What should *run*?  
Skills: What should *teach*?

---

## Common Mistakes (Anti-patterns)

❌ Over-attaching: "My agent uses 10 skills"  
Three focused skills beats ten loose ones. Keep it to 3–5.

❌ Bloated skills: One skill handles data cleaning, analysis, visualization, AND reporting  
If a skill grows two unrelated workflows, split it.

❌ Stale dependency lists:

ren agents versions create agt\_… \--body '{"skillIds": \["skl\_123"\]}'  
This *replaces* all skills, losing old ones. Always ren agents get first, merge the array, then push.

❌ Skill with one user: "A skill used by only one agent"  
Just put it in the agent prompt instead.

---

## Real Example: Customer Support

Wrong approach: One mega-agent that does everything  
Right approach: One agent with specialized skills

Agent: "Customer Support"  
├─ Skills:  
│   ├─ billing-troubleshooting (refunds, subscriptions)  
│   ├─ product-knowledge (features, limitations)  
│   └─ escalation-rules (when to route elsewhere)  
├─ MCPs: crm (customer data), ticketing  
└─ Prompt: "Handle support. Route to the right skill based on issue type."

The agent makes routing decisions; the skills contain domain knowledge

