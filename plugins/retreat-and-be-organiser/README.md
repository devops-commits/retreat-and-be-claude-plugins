# Retreat & Be Organiser for Claude

Calculate retreat budgets, break-even points and preparation timelines from your own figures. No booking, publishing or payment.

## Setup

Install this plugin in Claude, Cowork or Claude Code. In Claude chat or Cowork, open the plugin's Connectors section and add the bundled organiser connector. Claude Code uses the remote HTTP connector directly. No Retreat & Be account or API key is required. Internet access is required. The endpoint path contains `chatgpt` for historical reasons; the connection uses standard MCP.

Install in Claude Code: `/plugin install retreat-and-be-organiser --marketplace devops-commits/retreat-and-be-claude-plugins`.

## Usage

Ask Claude to calculate a retreat budget, break-even point or preparation timeline. Supply the parameters requested by the skill. Returned errors and missing information must be reported honestly. This plugin does not book, charge, issue tickets or publish listings. Prices and calculations are indicative.

## Privacy and data handling

The plugin sends only tool arguments needed for the request to its declared Retreat & Be connector. Do not enter names, passports, payment details, health information or participant lists. The organiser performs calculations on supplied figures without an external supplier API. The plugin files contain no analytics, credentials or independent data store. Hosting and supplier logs can have their own retention; do not interpret this as a promise of zero retention. Claude conversation storage is controlled by Anthropic and your account settings.

Service notice: [data handling and contact](https://api.retreatandbe.com/chatgpt-organiser/privacy). This existing notice describes the shared service and may mention ChatGPT; Claude conversations are governed by [Anthropic privacy information](https://www.anthropic.com/legal/privacy). See also [Retreat & Be privacy](https://retreatandbe.com/fr/privacy).

## Support

Use the contact details in the linked service notice or [report a plugin issue](https://github.com/devops-commits/retreat-and-be-claude-plugins/issues). Include reproducible steps without personal data or credentials.

## License

Proprietary. You may install and use the unmodified plugin for personal or internal business purposes. Republishing, selling, sublicensing or redistributing modified plugin files requires written permission. Anthropic may review and distribute the plugin through its authorized directory. See [LICENSE](LICENSE) for the full terms. Earlier versions published under MIT retain their original license.
