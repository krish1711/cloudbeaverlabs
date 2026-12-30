---
title: AI Foundations Deep Dive
---

# AI Foundations Deep Dive: labs and capstones

These labs and capstones accompany the **AI Foundations Deep Dive** course (AI-901 with advanced concepts). They use a synthetic client-operations scenario: Client X, an online retailer whose team handles returns, refunds, damage claims and warranty.

Most activities run in the Microsoft Foundry portal and need no programming. Work through each module's activities in the order listed.

> **Note**: Use the names in [Course naming conventions](naming-conventions.md) in every activity, and keep your `clientops-<yourname>` project until the final capstone is finished. All data in these activities is synthetic.

## Module 1: AI foundations, machine learning and responsible AI

| Order | Activity | Type | Duration | Needs Azure |
|---|---|---|---|---|
| 1 | [Explore AI workloads](Instructions/Labs/00-ai-workloads.md) | Demo | 15 min | No |
| 2 | [Get started with Microsoft Foundry](Instructions/Exercises/01c-get-started-foundry.md) | Lab | 40 min | Yes |
| 3 | [Capstone 1: Build your first client-operations assistant](Instructions/Capstones/01-capstone-foundation-design.md) | Capstone | 75 min | Yes |

## Module 2: Generative AI, LLMs, prompting, grounding and agents

| Order | Activity | Type | Duration | Needs Azure |
|---|---|---|---|---|
| 1 | [Get started with generative AI and agents](Instructions/Labs/02a-generative-ai.md) | Lab | 35 min | Yes |
| 2 | [Get started with Foundry IQ](Instructions/Labs/07-foundry-iq.md) | Lab | 30 min | Yes |
| 3 | [Capstone 2: Ground your assistant in the Client X policy](Instructions/Capstones/02-capstone-policy-agent.md) | Capstone | 90 min | Yes |

> **Note**: The Foundry IQ lab creates an Azure AI Search resource that is charged for every hour it exists. Do it when your facilitator tells you, close to Capstone 2.

## Module 3: Natural language processing and text analytics

| Order | Activity | Type | Duration | Needs Azure |
|---|---|---|---|---|
| 1 | [Get started with text analysis](Instructions/Labs/03b-text-analysis.md) | Lab | 25 min | Yes |
| 2 | [Turn customer messages into case data](Instructions/Exercises/03c-customer-messages-to-case-data.md) | Lab | 35 min | Yes |
| 3 | [Capstone 3: Analyze customer enquiries with Azure Language and an agent](Instructions/Capstones/03-capstone-enquiry-analysis.md) | Capstone | 75 min | Yes |

## Module 4: Speech, voice interaction and conversational AI

| Order | Activity | Type | Duration | Needs Azure |
|---|---|---|---|---|
| 1 | [Get started with speech](Instructions/Labs/04a-speech.md) | Lab | 45 min | Yes |
| 2 | [Get started with voice agents](Instructions/Labs/08-configure-voice-agent.md) | Lab | 30 min | Yes |
| 3 | [Capstone 4: Build a voice support agent](Instructions/Capstones/04-capstone-voice-agent.md) | Capstone | 90 min | Yes |

> **Note**: The voice activities need a microphone, ideally a headset, and Chrome or Edge.

## Module 5: Computer vision, multimodal and visual generation

| Order | Activity | Type | Duration | Needs Azure |
|---|---|---|---|---|
| 1 | [Get started with computer vision](Instructions/Labs/05a-image-analysis.md) | Lab | 30 min | Yes |
| 2 | [Turn customer photos into claim evidence](Instructions/Exercises/05b-customer-photos-to-claim-evidence.md) | Lab | 35 min | Yes |
| 3 | [Capstone 5: Review customer photos with a multimodal model](Instructions/Capstones/05-capstone-visual-review.md) | Capstone | 90 min | Yes |

> **Note**: The image-generation steps need a text-to-image model, such as `gpt-image-1-mini`. Which models you can deploy depends on your subscription and region.

## Module 6: Information extraction, document intelligence and knowledge retrieval

| Order | Activity | Type | Duration | Needs Azure |
|---|---|---|---|---|
| 1 | [Get started with information extraction](Instructions/Labs/06a-content-understanding.md) | Lab | 25 min | Yes |
| 2 | [Check Client X receipts in Microsoft Foundry](Instructions/Labs/06b-receipt-validation.md) | Lab | 30 min | Yes |
| 3 | [Capstone 6: Extract receipt data and check it against the order records](Instructions/Capstones/06-capstone-receipt-extraction.md) | Capstone | 90 min | Yes |

> **Note**: Knowledge retrieval with Foundry IQ was covered in the Module 2 lab **Get started with Foundry IQ**. Capstone 6 uses the knowledge base you built in Capstone 2.

The second lab gives participants hands-on practice with the analyzer and model playground workflow used in Capstone 6. The capstone extends it to four receipts and adds a saved agent and policy retrieval tests.

## Final capstone

| Order | Activity | Type | Duration | Needs Azure |
|---|---|---|---|---|
| 1 | [Final capstone: Run the client-operations AI assistant end to end](Instructions/Capstones/07-final-capstone.md) | Capstone | 180 min | Yes |

> **Important**: The final capstone ends with the steps to delete your Azure resources. Until then, keep everything you create in the labs and capstones.

## Data

The [Data](https://github.com/krish1711/cloudbeaverlabs/tree/main/ai-foundations-labs/Data) folder holds the synthetic files the capstones use: the Client X policy, the customer emails, the order records, the customer photos and the receipts. Each capstone page links to the files it needs.

