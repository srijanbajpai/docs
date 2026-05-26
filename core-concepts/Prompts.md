Good System Prompt Practices

A good prompt is crucial for the agent to understand what the objective of the user is, and hugely determines the quality of the responses and actions generated. As a result, it is ideal to implement good system prompt practices so that the AI is able to process the entire workflow effectively. The following sections discuss what constitutes a good prompt.

## The Four Core Traits

### 1\. Specific

State what the agent does, not what it *could* do.

 Wrong: "You are a helpful assistant"  
 Right: "You are a code reviewer for Python pull requests"

### 2\. Actionable

Give concrete steps, not abstract goals.

Wrong: "Always do your best"  
Right: "1. Check for undefined variables 2\. Look for N+1 queries 3\. Verify error handling"

### 3\. Scoped

Say what's *out* of scope to prevent spillover.

Wrong:  "You are a support agent"  
Right: "You handle billing questions only. Route feature requests to product team. Escalate refunds over $500."

### 4\. Tool-Aware

Say *when* to use tools, not what they do (the tool description already explains that).

Wrong:  "You have a database search tool that searches databases"  
Right: "Use the database search tool only after clarifying the user's request"

## The Template

You are \<role\>. Your job is \<single primary responsibility\>.

\#\# Workflow

1\. \<step\>

2\. \<step\>

\#\# Output

\<format, structure, fields\>

\#\# Rules

\- \<always do\>

\- \<never do\>

\- \<how to handle ambiguity\>

## Key Rules

* Keep it under 200 words. Long prompts waste tokens and confuse the model.  
* Push detail into skills. If you're explaining *how* to do something in detail, move it to a skill.  
* Avoid personality fluff. "Helpful, polite, friendly" are useless—they don't change behavior.  
* Don't restate tool descriptions. They already explain what the tool does.  
* Skip defensive padding. "Always be careful" is vague and unfalsifiable. Instead: "Always verify SQL syntax before executing."

## How to Iterate

Don't guess upfront. Instead:

1. See a real failure. Watch your agent make a mistake.  
2. Identify the cause. Was it a missing rule? Unclear workflow?  
3. Add one specific rule. Don't rewrite—just add the line that prevents that failure.  
4. Create a new version. Push it through the CLI.

Example:

ren agents versions create agt\_… \\

  \--prompt "You are... \[UPDATED with new rule\]" \\

  \--body '{"version":"patch"}'  
The key insight: Most behavior issues trace back to vague prompts, not missing tools.

