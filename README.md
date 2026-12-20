# claude-skill-techops-ss

Claude Code skill: techops-ss-azure.

## techops-ss-azure

Takes Azure portal screenshots of resource groups for a Tech Ops team, as proof of provisioned resources. The screenshots show the tenant and the signed-in user, with Essentials open, resources grouped by type, and the left menu collapsed.

It runs in the built-in browser of the Claude desktop app. You sign in yourself, and the skill never types credentials.

```
/techops-ss-azure tenant = contoso resource group = rg-contoso-app-dev-01
```

Screenshots are saved to `Downloads/<TENANT>-Screenshots/<rg>/`.

### Install

- **Per project:** copy `.claude/skills/techops-ss-azure/` into your repo, or open Claude Code in this repo.
- **For yourself:** copy the `techops-ss-azure` folder to `~/.claude/skills/` (on Windows, `C:\Users\<you>\.claude\skills\`).
