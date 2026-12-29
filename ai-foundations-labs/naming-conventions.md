---
title: Course naming conventions
---

# Course naming conventions

Use these names in every lab and capstone, so that what you create in one activity is ready for the next. Everyone works in their own project. Replace `<yourname>` with your own short name:

- Use your first name and the first letter of your last name, for example `priyas` for Priya Shah.
- Use lowercase letters only: no spaces, dots or accents, and no more than 12 letters.
- If someone in your class already uses the same short name, add a number, for example `priyas2`. Your facilitator can confirm the names before the first lab.
- Use the same short name everywhere in the course, including in the names of your files.

| Item | Name | First created in | Used again in |
|---|---|---|---|
| Resource group | `rg-clientops-<yourname>` *(or the one your facilitator gives you)* | Module 1 lab | All labs and capstones |
| Foundry resource | `clientops-<yourname>-resource` | Module 1 lab | All labs and capstones |
| Foundry project | `clientops-<yourname>` | Module 1 lab | All labs and capstones |
| Model deployment | `gpt-5.4-mini` | Module 1 lab | All labs and capstones |
| Foundry IQ (Azure AI Search) resource | `clientops-<yourname>-search` | Module 2 Foundry IQ lab | Capstones 2, 4, 6 and the final capstone |
| Triage agent | `email-triage-agent` | Capstone 1 | Kept for later modules |
| Knowledge base | `client-x-knowledge`, with sources `client-x-policy` and `client-x-orders` | Capstone 2 | Capstones 4, 6 and the final capstone |
| Policy agent | `client-policy-agent` | Capstone 2 | Capstone 6 and the final capstone |
| Enquiry analyst agent | `enquiry-analyst-agent` | Capstone 3 | Final capstone |
| Voice agent | `returns-voice-agent` | Capstone 4 | Final capstone |
| Text-to-image deployment | for example `gpt-image-1-mini` | Module 5 lab | Capstone 5 |
| Evidence reviewer agent | `evidence-reviewer-agent` (instructions also saved as `evidence-reviewer-instructions.txt` in your `Capstone 5` folder) | Capstone 5 | Final capstone |
| Receipt check agent | `receipt-check-agent` | Capstone 6 | Final capstone |
| Case agent | `clientops-case-assistant` | Final capstone | |

The labs also create practice agents and a practice knowledge base with their own names (`email-classifier`, `computing-historian`, `message-practice-agent`, `photo-practice-agent`, `speech-agent`, `speech-tool-agent`, `customer-support-agent`, `expenses-agent`, `expenses-documentation`) practice tool connections (`language-tool`, `speech-tool`) and a practice storage account (`stclientops<yourname>`). The capstones don't use them, so you can delete those items one by one if you want. Each lab's **Keep your resources** section says which items are safe to delete.

> **Important**: Never delete the project, the Foundry resource or the resource group during the course. Every lab and capstone ends with a list of what to keep. The steps to delete everything come at the end of the final capstone.

## Your course folder

Keep all your course work in one folder on your computer, with one subfolder for each capstone:

```text
AI Foundations Course
    Project details
        Project-Record-<yourname>.docx
    Capstone 1
        Capstone-1-Results-<yourname>.docx
    Capstone 2
        ...
```

Each capstone gives you a results file to download. Name it `Capstone-<number>-Results-<yourname>.docx`, for example `Capstone-1-Results-priyas.docx`, and fill it in with your own work.
