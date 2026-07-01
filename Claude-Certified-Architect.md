This is the home page to include all my notes for preparation for CCA. _ Right now available for only partner sites_

## Agentic Workflow vs Autonomous Agents

<img width="841" height="784" alt="image" src="https://github.com/user-attachments/assets/e33b1c87-eaa5-4fa9-9e58-9a5c7aeccd80" />


## Setting up 

[Setting up CLI on Windows](https://support.claude.com/en/articles/14552382-your-first-day-in-claude-code)

## Basics 

The Explore → Plan → Code → Commit Workflow  **- Mantra **

Start with  [Claude Code 101](https://anthropic.skilljar.com/claude-code-101/469792)

### Memory - Claude.md

### Context 

### MCP

A standardized, pluggable infrastructure that connects AI agents to external data sources, tools, and services. It acts as an abstraction layer that allows an agent to interact with internal company data (like support tickets or databases) and perform actions in the real world.

### Skills

Agent Skills are folders of instructions, resources, and scripts that tell an agent what to do. There are skills for different specific tasks which they are good at, like skills for code review, to write unit tests. Skills are .md markdown files under skills folder, the agents find for the right skills based on the prompt given to the agent. Essentially an extended, modular prompt contained in a Markdown file, often accompanied by local scripts (Python, Bash, etc.) and reference files. They act as specialized instructions or procedural guides that tell an agent how to perform specific tasks. Skills are better than prompts and instructions because all skills are not needed to be loaded in the context, without giving / commands. based on the description of the skills, the agent pick up the right skill. A typical skill has the following folder

`my-skill/`
`├── SKILL.md          # Required: metadata + instructions`
`├── scripts/          # Optional: executable code`
`├── references/       # Optional: documentation`
`├── assets/           # Optional: templates, resources`
`└── ...               # Any additional files or directories `  

### Optional directories
[​](https://agentskills.io/specification#scripts/)
**scripts/**
Contains executable code that agents can run. Scripts should:
* Be self-contained or clearly document dependencies
* Include helpful error messages
* Handle edge cases gracefully
Supported languages depend on the agent implementation. Common options include Python, Bash, and JavaScript.


**references/**
Contains additional documentation that agents can read when needed:
* REFERENCE.md - Detailed technical reference
* FORMS.md - Form templates or structured data formats
* Domain-specific files (finance.md, legal.md, etc.)
Keep individual [reference files](https://agentskills.io/specification#file-references) focused. Agents load these on demand, so smaller files mean less use of context.

**assets/**
Contains static resources:
Templates (document templates, configuration templates)
Images (diagrams, examples)
Data files (lookup tables, schemas)

**Progressive disclosure**
Agents load skills progressively, pulling in more detail only as a task calls for it. Skills should be structured to take advantage of this:
Metadata (~100 tokens): The name and description fields are loaded at startup for all skills
Instructions (< 5000 tokens recommended): The full SKILL.md body is loaded when the skill is activated
Resources (as needed): Files (e.g. those in scripts/, references/, or assets/) are loaded only when required
Keep your main SKILL.md under 500 lines. Move detailed reference material to separate files.
[​](https://agentskills.io/specification#file-references)
File references
When referencing other files in your skill, use relative paths from the skill root:
SKILL.md

Use the [skills-ref](https://github.com/agentskills/agentskills/tree/main/skills-ref) reference library to validate your skills:
skills-ref validate ./my-skill
This checks that your SKILL.md frontmatter is valid and follows all naming conventions.
[Overview](https://agentskills.io/home)
[Client Showcase](https://agentskills.io/clients)

Skills has hierarchical structure -> Enterprise -> Personal (~/.claude/skills) -> Project -> Plugins

All the fields of skills.md are mentioned in [agentskills.io](https://agentskills.io/home)   

**Use Agent Skills when:**

You are working with local coding agents (like Claude Desktop or Claude Code).
You need to provide the model with static domain knowledge or specialized procedures (e.g., specific company coding standards or formatting rules) 
You want to run local scripts to manipulate files or automate tasks on your machine.

**Use MCP when:**

You are building agentic microservices that need to operate headlessly in the cloud.
You require real-time data access from external systems like databases, ticket trackers, or event streaming platforms.
You need a standard, secure interface to handle authentication (OAuth 2.1) and communication across distributed network resources.

### Hooks
Hooks let you run commands at specific points in Claude Code's lifecycle. The key difference between hooks and everything else covered in this course is that hooks are deterministic — they always run. The same set of instructions can be given in the claude.md file, but due to nature of AI being non deterministic it may or may not run, with hooks it will surely run, finally block in java

**Common use cases include:**

* Auto-formatting after file edits
* Logging all executed commands for compliance
* Blocking dangerous operations like modifying production files
* Sending yourself notifications when Claude finishes a task  

Hooks are also a folder with a settings.json which has various events when hooks should be invoked 

# Certification Basics

| Domain | Weight |
|---|---|
| 1. Agent architecture and orchestration | **27%** |
| 2. Tool design and MCP integration | **18%** |
| 3. Claude Code configuration and workflows | **20%** |
| 4. Prompt engineering and structured output | **20%** |
| 5. Context management and reliability | **15%** |

# Agent architecture and orchestration


1. The Communication Stack
Understanding how code interacts with Claude:

* Your Code: The application layer (Python/JS).
* Anthropic SDK: Handles the heavy lifting (retries, auth, response parsing).
* Claude API: Routes requests to the model.
* Claude Servers: The engine (the model itself).


## References

[Skills vs MCP](https://www.youtube.com/watch?v=pvxNcQTcIy4)
[The 7 Skills You Need to Build AI Agents](https://www.youtube.com/watch?v=mtiOK2QG9Q0)

