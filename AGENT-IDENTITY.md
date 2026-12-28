# AGENT-IDENTITY.md — moved to opencode-identity

The machine-account identity runbook that used to live here has moved to
the **single place for setting up OpenCode**:

**→ <https://github.com/awingrove/opencode-identity/blob/main/docs/agent-identity.md>**

It now ships as an installable plugin (`agent-identity`, registered by
`install.sh` alongside the budget router), with the harness permission
backstop in the emitted config snippet, the per-repo GitHub ruleset
checklist (bypass list empty — nobody bypasses), rotation and
failure-signature sections, and a human-owned per-repo allowlist for repos
that should run with your identity (`~/.config/opencode/identity-policy.json`).

This file remains as a pointer so existing links keep resolving. Do not
duplicate the runbook here — edit it upstream in opencode-identity.
