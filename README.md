# Sparrow AI connectors

You can ask Claude or Cursor which certificate runs out next, or whose license is due. For that it needs somewhere to look the dates up. These five connectors keep the dates for you, and each one works on its own.

| Connector | What it does |
|---|---|
| [Certified Payroll Check](plugins/certified-payroll-check) | Check Davis-Bacon payroll |
| [Sparrow Driver File Tracker](plugins/driver-file-tracker) | Track DOT driver files |
| [Sparrow Lien Deadline Tracker](plugins/lien-deadline-tracker) | Track construction lien dates |
| [Sparrow SSO Expiry Tracker](plugins/sso-expiry-tracker) | Track SSO expiry dates |
| [Sparrow Staff License Renewals](plugins/staff-license-renewals) | Track staff license renewals |

Each folder has the server address. Add it as a remote MCP server in your app. It'll ask for your email and send you a code. That makes your free account.

We host the servers, so this repository only holds the plugin packages. You can read more at https://sparrowplugins.com/ai-connectors/ or write to support@sparrowplugins.com if something doesn't work.
