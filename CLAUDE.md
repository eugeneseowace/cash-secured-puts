# Notes for Claude

- Power BI connector: user has a company Power BI Online account and wants Claude connected to `https://api.fabric.microsoft.com/v1/mcp/powerbi`. A previous attempt failed with AADSTS700016 because `sales_enquiry` was entered as the OAuth Client ID (must be blank or a GUID). See `.claude/skills/power-bi-connector/SKILL.md`.
