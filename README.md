# ❄️ Coverage Desk

**Build a holiday coverage agent with its own Microsoft 365 account, and an app for the team lead from one prompt.**
This is the demo from the AI at Work webinar on December 8, 2026, packaged so you can build it yourself.

### 👉 [Open the walkthrough](https://sravaniseethi.github.io/coverage-desk/)

Prompts to copy, sample data to download, a clip of every step, and a demo reel you can watch start to finish.

[![Coverage Desk walkthrough](assets/og.png)](https://sravaniseethi.github.io/coverage-desk/)

## What you'll build

| Part | What it is | Built with |
| --- | --- | --- |
| **1. Coverage Desk** (agent) | An agent with its own Microsoft 365 account: a name, an email address, a job title and a manager. People @mention it in Teams to log time off and ask who's out. It flags gaps and emails a summary from its own mailbox. | Copilot Studio Preview, Teams, Outlook |
| **2. Holiday Coverage Board** (app) | An app built from one prompt and connected to a SharePoint list. The team lead sees who's out each day and assigns cover. IT sees it in the Microsoft 365 admin center. | Copilot Studio, SharePoint, Microsoft 365 admin center |

Each part works on its own. Agent accounts are a [Frontier preview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-account), so check the [prerequisites](https://sravaniseethi.github.io/coverage-desk/#before) before you start Part 1. If they aren't in place yet, start with Part 2.

## Quick start

1. **Download the kit:** [coverage-desk-kit.zip](downloads/coverage-desk-kit.zip) has the sample data and every prompt in two text files.
2. **Part 1, the agent:** create the agent in [Copilot Studio Preview](https://copilotstudio.preview.microsoft.com/), paste the instructions from [coverage-desk-agent.txt](downloads/coverage-desk-agent.txt), upload [team-time-off.xlsx](downloads/team-time-off.xlsx), add an agent account, publish, then @mention it in Teams.
3. **Part 2, the app:** create a SharePoint list from [team-time-off.csv](downloads/team-time-off.csv), then paste the build prompt from [holiday-coverage-board-app.txt](downloads/holiday-coverage-board-app.txt) into Copilot Studio > Home > App.

The [walkthrough](https://sravaniseethi.github.io/coverage-desk/) has every step with a clip, what to check, and copy buttons.


## The demo, step by step

| | Part 1 · Agent | | Part 2 · App |
| --- | --- | --- | --- |
| [<img src="assets/posters/01-meet-coverage-desk.jpg" width="220" alt="Clip 1">](assets/video/01-meet-coverage-desk.mp4) | **1. Meet Coverage Desk**<br>Instructions and the team's time-off table | [<img src="assets/posters/08-build-the-app.jpg" width="220" alt="Clip 8">](assets/video/08-build-the-app.mp4) | **8. Build it from a prompt**<br>Connected to a SharePoint list |
| [<img src="assets/posters/02-give-it-an-account.jpg" width="220" alt="Clip 2">](assets/video/02-give-it-an-account.mp4) | **2. Give it an account**<br>Name, email, job title, manager | [<img src="assets/posters/09-tour-the-board.jpg" width="220" alt="Clip 9">](assets/video/09-tour-the-board.mp4) | **9. Tour the board, fix the gap**<br>Assign cover, saved to SharePoint |
| [<img src="assets/posters/03-publish.jpg" width="220" alt="Clip 3">](assets/video/03-publish.mp4) | **3. Publish**<br>The account goes live | [<img src="assets/posters/10-one-small-change.jpg" width="220" alt="Clip 10">](assets/video/10-one-small-change.mp4) | **10. One small change**<br>Crowded days turn red |
| [<img src="assets/posters/04-tell-it-your-time-off.jpg" width="220" alt="Clip 4">](assets/video/04-tell-it-your-time-off.mp4) | **4. Tell it your time off**<br>@mention it in Teams | [<img src="assets/posters/11-publish-and-share.jpg" width="220" alt="Clip 11">](assets/video/11-publish-and-share.mp4) | **11. Publish and share**<br>Its own link, shared with the team |
| [<img src="assets/posters/05-new-years-eve-gap.jpg" width="220" alt="Clip 5">](assets/video/05-new-years-eve-gap.mp4) | **5. New Year's Eve**<br>Three people out, one gap | [<img src="assets/posters/12-admin-sees-it.jpg" width="220" alt="Clip 12">](assets/video/12-admin-sees-it.mp4) | **12. IT can see it**<br>Microsoft 365 admin center |
| [<img src="assets/posters/06-email-as-itself.jpg" width="220" alt="Clip 6">](assets/video/06-email-as-itself.mp4) | **6. It emails, as itself**<br>From its own mailbox | | |
| [<img src="assets/posters/07-who-it-is.jpg" width="220" alt="Clip 7">](assets/video/07-who-it-is.mp4) | **7. Who it is**<br>Its People card and shared memory | | |

## What's in this repo

```
index.html                          The walkthrough (served by GitHub Pages)
downloads/
  team-time-off.xlsx                Knowledge file for the agent (Part 1)
  team-time-off.csv                 Data for the SharePoint list (Part 2)
  coverage-desk-agent.txt           Every Part 1 prompt and setting in one file
  holiday-coverage-board-app.txt    Every Part 2 prompt and setting in one file
  coverage-desk-kit.zip             The four files above
assets/
  video/                            12 silent clips, one per step
  posters/                          Preview image for each clip
  og.png                            Social preview image
```

## Run it yourself

- **Fork it:** fork this repo, then in your fork go to **Settings > Pages**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, and save. Your copy will be at `https://<your-user>.github.io/coverage-desk/`.
- **Locally:** download the repo and open `index.html` in a browser. No build step.

## Good to know

- An agent with an account keeps **one shared memory** for everyone it works with. Give it team information, not private files. ([Memory](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-account#memory))
- It **can't read documents with protecting sensitivity labels**, and it doesn't respond to people outside your tenant. ([Current limitations](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-account#current-limitations))
- Apps read and write data **as the person using them**. Share the SharePoint list as well as the app. ([Data access and consent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/apps-experience/publish-share-app#data-access-and-consent))
- Building and using agents and apps can consume **Copilot Credits**. ([Copilot Credits in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/billing-credit-overview))

## Learn more

[Give your agent an account](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-account) ·
[FAQ for agent accounts](https://learn.microsoft.com/en-us/microsoft-copilot-studio/faq-agent-accounts) ·
[Apps in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/apps-experience/apps-overview) ·
[Publish and share an app](https://learn.microsoft.com/en-us/microsoft-copilot-studio/apps-experience/publish-share-app) ·
[View and oversee apps](https://learn.microsoft.com/en-us/copilot/managed-runtime/admin/apps/inventory) ·
[Copilot Managed Runtime](https://learn.microsoft.com/en-us/copilot/managed-runtime/)

## Notes

- The people, companies and data are fictional.
- The clips were recorded in demo tenants in December 2026 and have no sound. Preview features change, so your screens may look different.
- Found something out of date? [Open an issue](https://github.com/SravaniSeethi/coverage-desk/issues).

Shared by Sravani Seethi · [MIT License](LICENSE)
