# Sparrow AI connectors

You can ask Claude or Cursor which certificate runs out next, or whose license is due. For that it needs somewhere to look the dates up. These fifteen connectors keep the dates for you, and each one works on its own.

| Connector | What it does |
|---|---|
| [Sparrow Building Inspections](plugins/building-inspections) | Track building inspections |
| [Sparrow Calibration Tracker](plugins/calibration-tracker) | Track calibration due dates |
| [Certified Payroll Check](plugins/certified-payroll-check) | Check Davis-Bacon payroll |
| [Sparrow Contract Notice Dates](plugins/contract-notice-dates) | Track contract notice dates |
| [Sparrow Driver File Tracker](plugins/driver-file-tracker) | Track DOT driver files |
| [Sparrow Lien Deadline Tracker](plugins/lien-deadline-tracker) | Track construction lien dates |
| [Sparrow Refrigerant Leak Log](plugins/refrigerant-leak-log) | Track refrigerant leaks |
| [Sparrow Retainage Tracker](plugins/retainage-tracker) | Track retainage owed to you |
| [Sparrow Safety Training Log](plugins/safety-training-log) | Track safety training dates |
| [Sparrow SSO Expiry Tracker](plugins/sso-expiry-tracker) | Track SSO expiry dates |
| [Sparrow Staff License Renewals](plugins/staff-license-renewals) | Track staff license renewals |
| [Sparrow Submittal Schedule](plugins/submittal-schedule) | Track construction submittals |
| [Sparrow Tool Checkout](plugins/tool-checkout) | Track who has each tool |
| [Sparrow Trucking Filings](plugins/trucking-filings) | Track IFTA, 2290, UCR dates |
| [Sparrow Vendor Insurance](plugins/vendor-insurance) | Track vendor certificates |

Each folder has the server address. Add it as a remote MCP server in your app. It'll ask for your email, send you a code, and that's your free account set up.

We host the servers. This repository only holds the plugin packages, so there's no server code to run here. You can read more at https://sparrowplugins.com/ai-connectors/ or write to support@sparrowplugins.com if something doesn't work.
