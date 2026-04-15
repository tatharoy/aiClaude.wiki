This is the home page to include all my notes for preparation for CCA. _ Right now available for only partner sites_

## Setting up 

[Setting up CLI on Windows](https://support.claude.com/en/articles/14552382-your-first-day-in-claude-code)

## Basics 

The Explore → Plan → Code → Commit Workflow  **- Mantra **

Start with  [Claude Code 101](https://anthropic.skilljar.com/claude-code-101/469792)

### Context 

### MCP

A standardized, pluggable infrastructure that connects AI agents to external data sources, tools, and services. It acts as an abstraction layer that allows an agent to interact with internal company data (like support tickets or databases) and perform actions in the real world.

### Skills

Agent Skills are folders of instructions, resources, scripts that tells an agent what to do. There are skills for different specific tasks which they are good at, like skills for code review, skills to write unit tests. Skills are .md markdown files under skills folder, the agents find for the right skills based on the prompt given to the agent. Essentially an extended, modular prompt contained in a markdown file, often accompanied by local scripts (Python, Bash, etc.) and reference files. They act as specialized instructions or procedural guides that tell an agent how to perform specific tasks

**Use Agent Skills when:**

You are working with local coding agents (like Claude Desktop or Claude Code).
You need to provide the model with static domain knowledge or specialized procedures (e.g., specific company coding standards or formatting rules) 
You want to run local scripts to manipulate files or automate tasks on your machine.

**Use MCP when:**

You are building agentic microservices that need to operate headlessly in the cloud.
You require real-time data access from external systems like databases, ticket trackers, or event streaming platforms.
You need a standard, secure interface to handle authentication (OAuth 2.1) and communication across distributed network resources.


