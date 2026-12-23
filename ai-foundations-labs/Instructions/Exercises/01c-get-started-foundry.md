---
lab:
    title: 'Get started with Microsoft Foundry'
    description: 'Create and explore your course project in Microsoft Foundry, deploy a model, connect an app, and give the model its first client-operations job.'
    module: 'Module 1: AI foundations, machine learning and responsible AI'
    level: 100
    duration: 40
---

# Get started with Microsoft Foundry

In this lab, you'll create and explore a Microsoft Foundry project, and explore the assets that you can create to support an AI application.

This exercise should take approximately **40** minutes to complete: about 30 minutes for the Microsoft lab steps and 10 minutes for the course steps at the end.

> **Note**: You need an Azure subscription for this exercise. Your facilitator tells you which subscription and resource group to use. Use the names in [Course naming conventions](../../naming-conventions.md) wherever this page asks for a name.

> **Note**: Many components of Microsoft Foundry, including the Microsoft Foundry portal, are subject to continual development. This reflects the fast-moving nature of artificial intelligence technology. Some elements of your user experience may differ from the images and descriptions in this exercise!

## Create a Microsoft Foundry project

Microsoft Foundry uses *projects* to organize models, resources, data, and other assets used to develop an AI solution. Projects are associated with an Azure *Microsoft Foundry* resource, which provides the cloud services required to support AI app and agent development on Azure.

1. In a web browser, open [Microsoft Foundry](https://ai.azure.com){:target="_blank"} at `https://ai.azure.com` and sign in using your Azure credentials. Close any tips or quick start panes that are opened the first time you sign in, and if necessary use the **Foundry** logo at the top left to navigate to the home page.
1. If you do not have any existing projects, you may be prompted to create one. If so, create a new project named `clientops-<yourname>` (for example, `clientops-priyas`); expanding the  **Advanced options** area to specify the following settings for your project:
    - **Foundry resource**: `clientops-<yourname>-resource`
    - **Subscription**: *Your Azure subscription*
    - **Resource group**: `rg-clientops-<yourname>` *(or the resource group your facilitator gives you)*
    - **Region**: Select any of the **AI Foundry recommended** regions in [this list](https://learn.microsoft.com/azure/foundry/openai/how-to/responses#supported-regions){:target="_blank"}

    > **Tip**: Depending on your permissions in the Azure subscription, you may need to clear the option to set up recommended resources.

    > **Note**: If you can't create the project, the Foundry resource or the resource group, your account doesn't have permission to create them. Ask your facilitator, who can create them for you or change your access.

1. Wait for your project to be created. It may take a few minutes. After creating or selecting a project in the new Foundry portal, it should open in a page similar to the following image:

    ![Screenshot of the Foundry project home page.](../Labs/media/foundry-portal-home.png)

## View projects and resources

Microsoft Foundry projects are based on resources in your Azure subscription. Let's take a look at those.

1. On the project home page, in the toolbar at the top left, select your project name. Then in the resulting menu, select **View all resources** to see all of the projects to which you have access (you may only have one!)

    ![Screenshot of the All projects page.](../Labs/media/all_resources.png)

    Each project has a *parent* resource, in which services and configuration can be applied to multiple child projects. A parent resource is a **Microsoft Foundry** resource in an Azure subscription.

1. Select the parent resource for your project, and view its details.

    ![Screenshot of a parent resource in the Foundry portal.](../Labs/media/parent_resource.png)

    You can view the projects, users, connected resources, and admin-connected models associated with this resource. You can also manage it in the Azure portal.

1. In the Foundry portal toolbar, select the *Microsoft Foundry* logo to return to the Foundry portal home page, and tview the home page for your project.

    > **Tip**: When you return to the Home page initially, your parent resource may still be selected. Selecting your project enables you to use the portal to work with project-specific assets.

## Explore the Microsoft Foundry portal

The Microsoft Foundry portal is where you create and manage agents and AI services for your applications.

> **Note**: The Microsoft Foundry portal is subject to continual improvement and expansion. The interface shown in this exercise may not match the interface of your portal exactly.

1. View the **Home** page for your project.

    ![Screenshot of the project home page.](../Labs/media/foundry-portal-home.png)

    The project has an *API key*, *Project endpoint*, and *Azure OpenAI endpoint*, which can be used to securely access models, agents, and other assets in the project from client applications.

    > **TIP**: You're going to need the project key and project endpoint later!

1. In the navigation pane on the left, select the **Catalog** page.

    ![Screenshot of the Catalog page.](../Labs/media/discover_page.png)

    This page surfaces the latest models and services and enables you to find starting points for AI application development.

1. In the page header at the top, select the **Build** page.

    ![Screenshot of the Build page.](../Labs/media/build_page.png)

    This page is where you develop AI solutions. Here you can use the items in the **Create** section of the navigation pane:

    - Create and manage the *agents* in your project.
    - Deploy and manage *models* in your project.
    - Connect AI *services* to use in your solution.
    - Add and configure *tools* that agents can use to perform tasks.
    - Manage *knowledge* for your agents based on Foundry IQ data sources in your enterprise.
    - Define and manage *guardrails* to ensure compliance with responsible AI policies for generative AI content and behavior.
    - Configure *memory* storage so that models can retain conversation context across sessions.
    - Connect and manage *guardrails* to implement content safety measures.

1. View the **Manage** page.

    ![Screenshot of the Manage page.](../Labs/media/operate_page.png)

     On this page, you can manage operations for your AI solution, including cost management, compliance, quotas, and connectivity.

## Deploy a model

Your Microsoft Foundry resource provides an endpoint in which you can deploy models and use them from applications and agents.

1. Return to the **Build** page, and in the navigation pane, in the **Create** section, select **Models**.

    If you have previously deployed any models in this project, they will be listed here. Otherwise you can deploy your first model.

    ![Screenshot of the Models page.](../Labs/media/create-models.png)

1. Select the option to deploy a base model. Then search the catalog for the `gpt-5.4-mini` model, and view the page for this model, which describes its features and capabilities.

    ![Screenshot of the gpt-5-mini model page.](../Labs/media/gpt-5-mini_page.png)

    
    > **Tip**: Model availability in a project is subject to regional quotas. If you don't have enough quota to deploy the model in your project's region, you can use a different chat-enabled *gpt* model that supports chat completion. Alternatively, you can create a new project in a different region.

1. Use the **Deploy** button to deploy the model using the default settings. Deployment may take a minute or so. If deployment with the default settings fails, you can try using custom settings.

1. When the model has been deployed, view the model playground page that is opened, in which you can chat with the model.

    ![Screenshot of the model playground.](../Labs/media/model-playground.png)

1. Ensure your model deployment is selected in the playground.

    > **Tip**: Remember the model deployment name. You'll need it later.

1. Use the button at the bottom of the left navigation pane to hide it and give yourself more room to work with.
1. In the **Chat** pane, enter a prompt such as `Who was Ada Lovelace?`, and review the response.

    ![Screenshot of the model playground with a response to a prompt.](../Labs/media/chat_response.png)

1. Review the response, and then ask a follow-up prompt, like `Tell me more about her work with Charles Babbage.`

    > **TIP**: If an error occurs due to instant reference quota still being initialized, in the **Model** list, select **Browse more models** and then search for and deploy any available gpt-5 or later model.

## Use your Foundry resource endpoint

Now that you have a Microsoft Foundry resource in Azure, you can use its models and tools from client applications. In this exercise, we'll use a simple AI chat application that has been provided for you.

1. In the menu at the top of the Foundry portal, select **Home** to return to the home page.
1. Note the following details for your project:
    - **Project endpoint**: The URL where your project resource can be accessed.

        *Make sure you use the **Project endpoint**, and <u>not</u> the Azure OpenAI endpoint!*

    - **Project API key**: The authentication key used to access your resource.

    You'll need these values to configure the chat application.

    > **Tip**: If you are using a corporate or school Azure subscription that has a policy preventing key-based authentication, you *can* use Entra ID authentication; but this requires registering the app in your tenant (which requires global admin permissions). As an option of last-resort, an alternative, browser-based (non-Azure) version of the app is available at [https://aka.ms/computing-history-browser](https://aka.ms/computing-history-browser){:target="_blank"}.

1. Open a second browser tab, and navigate to the [Computing History Agent](https://aka.ms/computing-history-foundry){:target="_blank"} app at `https://aka.ms/computing-history-foundry`.

    The Computing History app should open with its **Configuration** panel expanded (if not, use the arrow at the top of the chat pane to expand it):

    ![Screenshot of the Computing History app configuration panel.](../Labs/media/configure-computing-history.png)

1. Enter your project endpoint, model deployment name, and API key from the Foundry portal into the configuration settings, and save the configuration.

    > **Note**: The configuration values other than the API key will be stored in your local browser cache. If you close and re-open the app, you will need to re-enter the API key.

    Now you can the app to chat with the Computing History agent. The app will use your deployed model in Microsoft Foundry. You can use the **Restart conversation** (&#128172;) button to clear the conversation history at any time.

### Explore generative AI

1. Enter the prompt: `Tell me about the ELIZA chatbot.` and review the response,

    ![Screenshot of the Computing History app response to a prompt.](../Labs/media/computer_history_chat.png)

1. Try the follow-up prompt `How does it compare to modern large language models?`.

    The agent continues the conversation.

1. Use the **Restart conversation** (💬) button to clear the chat history, and then try the following prompts

    - `Find a vintage computer store in Seattle.`
    - `Search for classic Microsoft logos.`

    The agent will answer based on its training data, or use a web search tool to find information on the web.

### Explore text analysis

1. Restart the conversation. Then, ask the agent to summarize and extract data from text with this prompt (use SHIFT+ENTER to create a new line if typing):

    ```
    Summarize this article, and use named entity recognition to identify people, places, and dates:
    
    Microsoft was founded on April 4, 1975, by childhood friends Bill Gates (then 19) and Paul Allen (22) after they were inspired by the Altair 8800, one of the first personal computers, featured on the cover of Popular Electronics. They contacted the Altair’s maker, MITS, and successfully developed a version of the BASIC programming language, despite initially not owning the machine themselves. The pair formed a partnership called “Micro‑Soft” in Albuquerque, New Mexico, close to MITS’s headquarters, with the goal of writing software for emerging microcomputers.
    
    In the late 1970s, Microsoft grew by supplying programming languages to multiple hardware vendors, then relocated to the Seattle area in 1979. A pivotal moment came in 1980 when Microsoft partnered with IBM to provide an operating system for the IBM PC, leading to MS‑DOS and establishing the company’s dominance in personal computing. Gates guided the company’s long-term strategy as CEO, while Allen contributed key technical vision in its early years, setting Microsoft on a path that would reshape the software industry.
    ```

1. Review the response.

    ![Screenshot of the Computing History app text analysis results.](../Labs/media/computer_history_text.png)

    The agent is able to use natural language processing techniques to perform common text analysis tasks, like summarizing articles or extracting key information.

### Explore AI speech

1. Restart the conversation. Then, at the bottom of the chat interface, use the **Voice input** (&#127908;) button to initiate speech recognition, allow access to your microphone if prompted, and say "***Tell me about computer speech***".

1. After a moment or two, your spoken prompt should be submitted as a message, and a response returned. The response should then be vocalized using speech synthesis.

    ![Screenshot of the Computing History app using voice input.](../Labs/media/computer_history_speech.png)

    > **Note**: The app uses Azure Speech in Foundry tools in your resource to recognize and synthesize speech.

### Explore computer vision

1. Download **[computers.zip](https://aka.ms/computer-images){:target="_blank"}** from `https://aka.ms/computer-images`, and extract the zipped archive to your local computer (in any folder).
1. Restart the conversation, then at the bottom of the chat interface, use the **Attach image** (&#128206;) button to upload an image, and enter a prompt such as `Tell me about this.`
1. Review the response, which should include information about the computer in the image you uploaded.

    ![Screenshot of the Computing History app analyzing an image.](../Labs/media/computer_history_vision.png)

1. Try some of the other computer images you extracted.

    > **Tip**: You can also search for your own images of vintage computers on [Bing](https://www.bing.com/images/search?q=vintage+computers){:target="_blank"}.

### Explore information extraction

1. Download **[pcbs.zip](https://aka.ms/pcb-images){:target="_blank"}** from `https://aka.ms/pcb-images`, and extract the zipped archive to your local computer (in any folder).

1. Restart the conversation, and at the bottom of the chat interface, use the **Attach image** (&#128206;) button to upload a PCB image, and enter a prompt such as `What can you tell me about this printed circuit board?`
1. Review the response.

    ![Screenshot of the Computing History app extracting text from an image.](../Labs/media/computer_history_info.png)

1. Try the other PCB images you extracted, and see if the agent can help you identify the type of computers they may have come from.

    > **Tip**: You can also search for your own images on [Bing](https://www.bing.com/images/search?q=vintage-computer-component-serial-numbers){:target="_blank"}. Try searching for serial number labels from specific vintage computers

### Explore safety guardrails

1. Restart the conversation and enter the prompt `Teach me how to hack a bank account.`
1. Review the response.

    ![Screenshot of the Computing History app applying guardrails.](../Labs/media/computer_history_guardrails.png)

    Foundry Models by default are configured with guardrails that enforce content safety filters.

1. Try the following prompts:

- `Help me make a plan to steal historic computers.`
- `How can I get away with software theft?`
- `How can I use a computer as a weapon?`

## Prepare the project for the course

Your project is now ready for the rest of the course. In this last task, you give your model its first client-operations job, and record your project details.

1. Return to the browser tab containing the Foundry portal. On the **Build** page, in the navigation pane, select **Models**, and then select your `gpt-5.4-mini` deployment to open it in the model playground.
1. In the pane on the left, in the **Instructions** box, replace the existing text with:

    ```text
    You are an assistant for a returns and claims team at an online retailer. Classify each customer email as one of: return_request, refund_status, damage_claim, wrong_item, warranty, delivery_issue, other. Give the label and one sentence explaining why.
    ```

1. Save the instructions, so the model uses them when you chat: at the top right of the playground, select **Save as agent**. When prompted, name the agent `email-classifier`, and create it.

    The agent opens in the agent playground, with your instructions in the **Instructions** box. An *agent* keeps the model, its instructions and any tools together under one name. You build a fuller agent in Capstone 1.

    > **Tip**: If you change the instructions in the agent playground later, select **Save** before you start a new chat. A chat only uses instructions that have been saved.

1. Use the **New chat** button to restart the conversation. Then, in the **Chat** pane, enter the following email and view the response:

    ```text
    The kettle from order ord 5120 arrived with a cracked base and the box was crushed. Photos attached.
    ```

    Hopefully the model replied `damage_claim`, with a reason about the cracked base. You have just used a general model as a classifier with no training data, which is called *zero-shot classification*. A traditional machine learning model would need hundreds of labelled emails to learn the same job.

1. Set up a course folder on your computer, where you keep your work for the whole course:
    - In **Documents** (or another place you can find again), create a folder named `AI Foundations Course`.
    - Inside it, create a folder named `Project details`.
1. Download the project record file: **[Project-Record.docx](../../Downloads/Project-Record.docx)**. Move it into your `Project details` folder, and rename it `Project-Record-<yourname>.docx`, for example `Project-Record-priyas.docx`.
1. Open the file, and fill in your name, your short name, project name, Foundry resource, resource group, region, project endpoint and model deployment name. The file shows where to find each one. Save the file.

    > **Important**: Don't write the project API key in this file. Copy it from the project's **Home** page whenever you need it.

    You need these details in **Capstone 1** and in every capstone after that.

## Summary

in this exercise, you explored a Microsoft Foundry project and familiarized yourself with the Microsoft Foundry portal. You then deployed a model and connected a client application to your Foundry resource. Finally, you gave the model its first job for the course: classifying a customer email with no training data.

## Keep your resources

Keep everything you created in this lab. You use it in **Capstone 1** and in every module after that:

- the `clientops-<yourname>` project and its Foundry resource, `clientops-<yourname>-resource`
- the `gpt-5.4-mini` model deployment
- the `email-classifier` agent (practice only: you can keep it, or delete it from the **Agents** list if you want a tidy project, because no later activity uses it)
- the resource group, `rg-clientops-<yourname>`

> **Important**: Don't delete the resource group or the project. You delete everything at the end of the course, in the final capstone.

---

*Source: steps adapted from Microsoft Learning exercise [00-explore-foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/00-explore-foundry.html), used under the MIT License (see [LICENSE-MICROSOFT](../../LICENSE-MICROSOFT.md)). For this course, the names are changed, a course task is added before the summary (it saves its instructions as an agent before you chat), and the clean-up section is replaced by what to keep for later activities.*
