# prb-retrospective

A Claude Code skill that populates three analytical sections of a G2G PRB retrospective Google Doc (**5 Whys**, **Root Causes**, **Corrective Actions and Remediations (CARs)**) for a given GUS Incident Case number. The skill reads the incident's Slack channel and GUS PRB record, then writes the analysis directly into the Doc.

Skill definition: [`.claude/skills/prb-retrospective/SKILL.md`](.claude/skills/prb-retrospective/SKILL.md)

## Prerequisites

Three MCPs, from two sources:

| MCP                                          | Source                                 | Used for                                                |
| -------------------------------------------- | -------------------------------------- | ------------------------------------------------------- |
| **GUS**                                      | Salesforce Native AI Stack Marketplace | Query the PRB record and retrieve the Doc URL           |
| **Google Workspace** (`google-workspace-rw`) | Salesforce Native AI Stack Marketplace | Read and write the Google Doc                           |
| **Slack**                                    | AI Suite                               | Read the `#icc-<CaseNumber>` bridge channel and threads |

## Install

Install once, in order:

1. **AI Suite**: <https://git.soma.salesforce.com/pages/c360-ai-tooling/c360-ai-tooling-docs/installation-local/>
   - Slack MCP auth: <https://salesforce.enterprise.slack.com/docs/T01G0063H29/F09A59TJF08>
2. **Salesforce Native AI Stack Marketplace**: <https://docs.internal.salesforce.com/ai/aihub/ai-marketplace/getting-started/>
   - GUS MCP auth: <https://salesforce.enterprise.slack.com/docs/T01G0063H29/F0ATP3ELFJ6>

After install, run `/mcp` in Claude Code to confirm all three providers are listed and authenticated.

## Auth recovery

If a tool returns `PROVIDER_AUTH_REQUIRED` or 401 mid-session:

```bash
# Refresh all providers
/salesforce-trust-foundations:mcp-auth

# Re-auth a specific provider
mcp-adaptor auth --provider <provider> --env prod
```

## Usage

Give Claude an Incident Case number, digits only:

> Fill out the PRB retro for 90704682

The skill handles the rest. See [`SKILL.md`](.claude/skills/prb-retrospective/SKILL.md) for the full workflow.

## Support

- G2G questions: <https://salesforce.enterprise.slack.com/archives/C08UU5YEKS8>
- GUS MCP user docs: <https://docs.google.com/document/d/1SMeXW0h9bPQGVVUpNIe2GZgqDcNhGBP_iGCbzv7Ilk8/edit?tab=t.0>
- PRB Process wiki: <https://confluence.internal.salesforce.com/display/PRBLMMGMT/Problem+Management+Home>
