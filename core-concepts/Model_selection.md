# 

# Choosing a Model for Your Agent

When you create an agent in Ren, you need to pick a model that matches what your agent will do. Think of it like picking the right tool for a job—a hammer for nails, a saw for wood.

## There are 2 models to choose between currently

### Claude Haiku 4.5 — For Simple Tasks

Use this for quick, straightforward work.

Best for:

* Single actions (like sending a message or fetching data)  
* Tasks that don't need much thinking  
* When speed matters  
* When you want to save on costs

Example: An agent that just formats dates or looks up a phone number.

### Claude Sonnet 4.6 — For Complex Work

Use this for anything that needs real thinking.

Best for:

* Multi-step tasks (like "research this, then analyze it, then write a report")  
* Connecting multiple tools together  
* Writing longer responses  
* Tasks that need reasoning

Example: An agent that researches a topic, summarizes findings, and writes recommendations.

## How to Choose

Start with Sonnet. If you're not sure which one to pick, use Sonnet. It's more powerful and works for almost everything.

Only switch to Haiku if:

* Your agent does one simple thing  
* You need it to be really fast  
* You're watching your costs closely

## Setting Your Model

When you create a new agent version, include the model you want:

ren agents versions create agt\_… \\  
  \--model "claude-sonnet-4-6"  
Or let your pod's default handle it:

\--model null

## Key Takeaway

Each time you update your agent's prompt or tools, you can change the model if needed. Pick the simplest model that gets the job done, but lean toward Sonnet when in doubt.  
 