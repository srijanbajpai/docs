What is an agent?

An agent is an automated system authorized or designed to perform actions on the basis of the needs of a user in order to achieve a specific objective. It can break down a complex request down into smaller actionable steps, use external APIs, and self-correct. An agent can be configured in a certain way to cater to the exact needs of the user. They behave similarly to other users in the workspace, can be mentioned using @, can delegate issues through assignment, create and reply to comments, and collaborate on projects.

Agents work natively within Ren, understand the context, history, projects, teams to turn your ideas into executable actions. For example, you can:

* Ask it to answer questions about your workspace   
* Tell it give a summary of the ongoing tasks within teams, projects and customer requests  
* Create a system to update issues, projects, milestones and objectives

Create, update and delete Agents

Creation  
Using Ren, you can create, configure and deploy your own agents. To do this, 

const  
{  
data  
:  
agent  
}  
\=  
await  
client.agent.  
create  
({  
 body: { name:  
"Support triage"  
, slug:  
"support-triage"  
},  
})

Updation:  
There are two types of updates: metadata and functional changes.

---

## 1\. Update Agent Metadata (Name, Icon, Tags)

Use ren agents update to change metadata without creating a new version:

ren agents update \<agent-id\> \\  
  \--name "New Agent Name" \\  
  \--icon "🤖" \\  
  \--tags assistant ops  
This updates the agent immediately. No new version is created.

---

## 2\. Create a New Version (Prompt / Model / Dependencies)

When you change the prompt, model, or dependencies (skills/MCPs), you create a new version:

ren agents versions create \<agent-id\> \\  
  \--prompt "You are a new prompt..." \\  
  \--model "claude-sonnet-4-6" \\  
  \--description "What this agent does" \\  
  \--body '{  
    "skillIds": \["skl\_1", "skl\_2"\],  
    "mcpIds": \["mcp\_github"\],  
    "version": "patch"  
  }'  
Parameters:

* \--prompt – New system prompt (scalar flag)  
* \--model – claude-haiku-4-5 or claude-sonnet-4-6  
* \--description – What this agent does  
* \--body – JSON for nested fields and version bump  
  * skillIds – Array of skill IDs (full-replace)  
  * mcpIds – Array of MCP IDs (full-replace)  
  * version – major, minor, or patch bump

---

## Getting Current State Before Updating

Always fetch the current agent first if you're modifying dependencies:

ren agents get \<agent-id\>  
This shows:

* Current prompt  
* Current model  
* Current skills  
* Current MCPs  
* Latest version number

Why? When you pass skillIds or mcpIds, it replaces the full list. You must merge manually:

\# Get current state  
ren agents get agt\_review

\# Output shows:  
\# skillIds: \["skl\_code\_analysis", "skl\_formatting"\]  
\# mcpIds: \["mcp\_github"\]

\# If you want to ADD "skl\_testing", you must pass ALL of them:  
ren agents versions create agt\_review \\  
  \--body '{  
    "skillIds": \["skl\_code\_analysis", "skl\_formatting", "skl\_testing"\],  
    "mcpIds": \["mcp\_github"\],  
    "version": "minor"  
  }'  
If you only passed \["skl\_testing"\], you'd lose the other two skills.

---

## Version Bumps

Choose a version bump that reflects your change:

* patch – Bug fix in prompt or minor rule adjustment  
* minor – New skill attached or workflow change  
* major – Model change or breaking workflow change

---

## Using \--body

The \--body field accepts:

* JSON string: '{"skillIds": \[...\], "version": "patch"}'  
* File path: @agent-updates.json  
* Stdin: @- (pipe JSON from another command)

Example with file:

\# agent-updates.json  
{  
  "skillIds": \["skl\_1", "skl\_2"\],  
  "mcpIds": \["mcp\_github"\],  
  "version": "minor"  
}

\# Apply it  
ren agents versions create agt\_review \--body @agent-updates.json  
---

## Common Update Scenarios

### Update Prompt Only

ren agents versions create agt\_review \\  
  \--prompt "You are a code reviewer. \[NEW INSTRUCTIONS\]" \\  
  \--body '{"version": "patch"}'

### Change Model

ren agents versions create agt\_review \\  
  \--model "claude-haiku-4-5" \\  
  \--body '{"version": "minor"}'

### Add a New Skill

\# 1\. Get current state  
ren agents get agt\_review

\# 2\. Add the new skill to the list  
ren agents versions create agt\_review \\  
  \--body '{  
    "skillIds": \["skl\_code\_analysis", "skl\_formatting", "skl\_testing"\],  
    "mcpIds": \["mcp\_github"\],  
    "version": "minor"  
  }'

### Remove a Dependency

\# Remove mcp\_github, keep skills the same  
ren agents versions create agt\_review \\  
  \--body '{  
    "skillIds": \["skl\_code\_analysis", "skl\_formatting"\],  
    "mcpIds": \[\],  
    "version": "minor"  
  }'  
---

## Check Workflow

After updating, verify it worked:

ren agents get \<agent-id\>  
This shows the latest version with your changes.

Deletion of an agent

Ren does not have a permanent delete command for agents. Instead, agents are archived.

### Archive an Agent

ren agents archive \<agent-id\>  
Example:

ren agents archive agt\_code\_reviewer  
---

## What Archiving Does

Archiving an agent:

* Hides it from listings (ren agents list)  
* Prevents it from being discovered (ren agents search)  
* Stops it from being usable in new sessions  
* Does not permanently delete the data  
* Does not remove it from projects that already use it

---

## Scope

By default, archiving operates in the org scope. For a private agent, use:

ren agents archive \<agent-id\> \--scope user  
---

## Permanent Deletion

There is no CLI command for permanent deletion of agents.

If you need to permanently remove an agent from your system:

* Contact your organization administrator  
* Check the Ren web console for permanent deletion options  
* The data may be recoverable from backups

Version Control:  
Ren supports versioning- you can use client.agent.version.\* to list, create, get or archive versions of an agent. When you link an agent into a project you can pin it to a specific agentVersionId.

