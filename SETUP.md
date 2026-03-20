# First-Time Setup Guide

## Before You Start (do this part yourself)

You need to do these steps manually before Claude Code can help with the rest.

### 1. Install Claude Code

Claude Code is a command-line AI assistant. You need a Claude Pro, Team, or Max subscription (ask Daniel if you don't have one).

Open **Terminal** (find it in Applications → Utilities, or search Spotlight for "Terminal") and run:

```bash
# Install Homebrew (macOS package manager) if you don't have it
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Node.js (required by Claude Code)
brew install node

# Install Claude Code
npm install -g @anthropic-ai/claude-code
```

**If you already set up Claude Code for the In Vitro Planning project, skip to step 3.**

### 2. Launch Claude Code

In Terminal, type:
```bash
claude
```

The first time, it will ask you to log in with your Anthropic/Claude account. Follow the prompts.

### 3. Paste the rest of this file

Once Claude Code is running, copy everything below the line and paste it in. Claude will walk you through the remaining setup.

---

Claude, you are helping a new user set up the Fermentation Analysis project on their machine. Walk through each step below. Before each step, check if it's already done and skip if so. Be friendly and explain what you're doing.

## Step 1: Create Project Folder

Check if `~/Projects` exists. If not, create it:
```bash
mkdir -p ~/Projects
```

## Step 2: Prerequisites

### Git
Check: `git --version`
- Should already be installed on macOS. If not: `xcode-select --install`

### GitHub CLI (for pushing analysis reports)
Check: `gh --version`
- If missing: `brew install gh`
- Then authenticate: `gh auth login` — follow the browser prompts
- This lets Madeleine push analysis reports to the shared repo

## Step 3: Clone the Repository

```bash
cd ~/Projects
git clone https://github.com/dneef-ai/fermentation-analysis.git "Fermentation-Analysis"
cd "Fermentation-Analysis"
```

## Step 4: Configure Git Identity

```bash
git config user.name "Madeleine Hollander"
git config user.email "madeleine@agteria.com"
```

## Step 5: Set Up Airtable (Required)

This project uses Airtable as its primary data store. You need to connect it.

### Create an Airtable API Token
1. Go to https://airtable.com/create/tokens
2. Create a new token named "Claude Code - Fermentation Analysis"
3. Add scopes: `data.records:read`, `data.records:write`, `schema.bases:read`, `schema.bases:write`
4. Grant access to these bases:
   - **Gas Analysis** (appSwI8b8IFXEVGUx)
   - **VFA analysis** (appflDkmC1beAJRvO)
5. Copy the token (starts with `pat...`)

### Add the Airtable MCP Server
Ask Claude to add the Airtable MCP server to your settings:

"Please add the Airtable MCP server with my API token: pat..."

Claude will configure the MCP server in your settings. You'll need to approve the tool permissions when they come up.

### Verify Airtable Connection
Ask Claude: "List the tables in the Gas Analysis base"

You should see: Experiments, Gas Results, Treatment Summary. If this works, Airtable is connected!

## Step 6: Verify Everything Works

Ask Claude: "Show me the most recent experiment in the Gas Results table"

If it returns data, you're all set.

## Step 7: You're Ready!

Tell the user:

> **Setup complete!** To analyze a new experiment, open this project folder in Claude Code:
>
> ```bash
> cd ~/Projects/Fermentation-Analysis
> claude
> ```
>
> Then type `/project:analyze-experiment` to analyze new results.

---

## Optional: Install Superpowers Plugin

In Claude Code, run:
```
/install-plugin superpowers@claude-plugins-official
```

This adds structured brainstorming and planning workflows. Not required but improves the experience.

## Optional: Connect Google Drive (for direct sheet access)

If you want Claude to read raw data directly from the shared Google Drive:

Ask Claude: "Please add the Google Drive MCP server to my settings"

This lets Claude read Google Sheets from the R&D > AB-03 shared drive directly, instead of you needing to export CSVs first.
