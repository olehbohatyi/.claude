# Choose who a rule applies to

| Location | Scope |
|---|---|
| `.claude/settings.local.json` | You, in this repo. "Yes, and don't ask again" saves its rule here |
| `~/.claude/settings.json` | You, everywhere |
| `.claude/settings.json` | Everyone in the repo, once committed |
| Managed settings | Entire organization, cannot be overridden |

Repo `deny` rules apply immediately. Repo `allow` rules wait for each person to accept the workspace trust dialog. Workspace trust also controls when repo hooks start running.

Managed settings come from the admin console, MDM, or `managed-settings.json`. They are the only place for a security team's policy.

Keep the enforced set small wherever it lives.
