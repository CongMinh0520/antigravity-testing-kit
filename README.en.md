# Antigravity Testing Kit 🚀

[Tiếng Việt](README.md) | **English**

A practical toolkit for applying AI agents to software testing with Antigravity. Created by **Anh Tester** for QA professionals, it brings together agent rules, skills, workflows, plans, prompt templates, and integration scripts.

The kit supports both **manual and automation testing** across the testing lifecycle, from requirements analysis and test design to automation and reporting.

## Features

- End-to-end AI-assisted testing workflows, from requirements through test execution support.
- Manual testing support, including risk-based testing (RBT) and test case design.
- Automation guidance for web, mobile, and API testing using tools such as Playwright, Selenium, and Appium.
- Agent rules that promote maintainable patterns such as Page Object Model (POM), deliberate locator selection, and clear code.
- Reusable plans and prompt templates for common QA tasks.
- Integrations and utilities for Jira/Xray, Google Sheets, and Markdown-to-Excel conversion.

## Repository Structure

```text
.agent/
  rules/          Agent rules for testing and automation
  skills/         Specialized QA and testing skills
  workflows/      Step-by-step agent workflows
plans/
  manual/         Six-step manual test case workflow
  automation/     Six-step automation workflow
  cross-module/   Cross-module analysis and combination planning
practices/
  requirements/  Example and generated requirements
  testcases/     Example and generated test cases
prompt_templates/Reusable prompts for common tasks
scripts/
  convert_excel/ Markdown test case to Excel converter
  integrations/  Jira/Xray and Google Sheets integrations
```

## Getting Started

1. Clone this repository, or copy the `.agent` directory into the root of your project.
2. Open the project in Antigravity. The agent can use the included rules, skills, and workflows.
3. For a guided multi-step task, start with a plan's `QUICK_START.md` file.
4. For a one-off task, copy a prompt from `prompt_templates/`, replace the placeholders with your project details, and submit it to the agent.

## Plans

| Plan | Use | Quick start |
|---|---|---|
| Manual testing | Generate manual test cases using a six-step, risk-based process | [plans/manual/QUICK_START.md](plans/manual/QUICK_START.md) |
| Automation | Develop automation scripts through context, analysis, design, and review | [plans/automation/QUICK_START.md](plans/automation/QUICK_START.md) |
| Cross-module | Analyze dependencies across modules and create combination matrices | [plans/cross-module/QUICK_START.md](plans/cross-module/QUICK_START.md) |

## Scripts and Integrations

Each tool has its own directory and documentation:

- [Markdown to Excel converter](scripts/convert_excel/README.md)
- [Jira and Xray integration](scripts/integrations/jira/README.md)
- [Google Sheets integration](scripts/integrations/google_sheet/README.md)

Example setup for the Jira integration:

```bash
cd scripts/integrations/jira
npm install
cp .env.example .env
```

Configure credentials in `.env` as described in that integration's README. Do not commit real credentials.

## Contributing

Issues and pull requests are welcome. Please describe the problem or proposed change clearly when contributing.

## Community

- [Anh Tester](https://www.facebook.com/anhtester)
- [Automation Testing community](https://www.facebook.com/groups/automationtest)
- [Manual Testing community](https://www.facebook.com/groups/manualtest)
- [Automation Testing Telegram](https://t.me/+kSUGJ3pVvxkyZWU1)
- [Manual Testing Telegram](https://t.me/+8eChRz7OVqliZWRl)
- Website: [anhtester.com](https://anhtester.com)

## License

Distributed under the [MIT License](LICENSE).
