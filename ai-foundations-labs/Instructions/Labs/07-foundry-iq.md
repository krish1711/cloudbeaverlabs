---
lab:
  module: 'Module 2'
  title: Get started with Foundry IQ in Microsoft Foundry
  description: Use Foundry IQ to connect an agent to knowledge.
  level: 200
  duration: 30 minutes
  islab: true
  primarytopics:
    - Microsoft Foundry
---

# Get started with Foundry IQ in Microsoft Foundry

In this lab, you'll use Microsoft Foundry IQ to create an AI agent that uses knowledge contained in expenses policy documentation to advise employees on expense claim guidelines and procedures.

This exercise should take approximately **30** minutes to complete.

> **Note**: Many components of Microsoft Foundry, including the Microsoft Foundry portal, are subject to continual development. This reflects the fast-moving nature of artificial intelligence technology. Some elements of your user experience may differ from the images and descriptions in this exercise!

## Create a Microsoft Foundry project

Microsoft Foundry uses *projects* to organize models, resources, data, and other assets used to develop an AI solution.

1. In a web browser, open [Microsoft Foundry](https://ai.azure.com){:target="_blank"} at `https://ai.azure.com` and sign in using your Azure credentials. Close any tips or quick start panes that are opened the first time you sign in, and if necessary use the **Foundry** logo at the top left to navigate to the home page.
1. If you already have your `clientops-<yourname>` project from Module 1, select it and go to the next step. If you do not have any existing projects, you may be prompted to create one. If so, create a new project named `clientops-<yourname>` (for example, `clientops-priyas`); expanding the  **Advanced options** area to specify the following settings for your project:
    - **Foundry resource**: `clientops-<yourname>-resource`
    - **Subscription**: *Your Azure subscription*
    - **Resource group**: `rg-clientops-<yourname>` *(or the resource group your facilitator gives you)*
    - **Region**: Select any of the **AI Foundry recommended** regions in [this list](https://learn.microsoft.com/azure/foundry/openai/how-to/responses#supported-regions){:target="_blank"}

    > **Tip**: Depending on your permissions in the Azure subscription, you may need to clear the option to set up recommended resources.

1. Wait for your project to be created, and close any welcome dialogs that are displayed. It may take a few minutes. After creating or selecting a project in the new Foundry portal, it should open in a page similar to the following image:

    ![Screenshot of the Foundry project home page.](./media/foundry-portal-home.png)

## Create an AI agent

Now you're ready to create an agent that can help employees with expense claims.

1. On the **Home** page, in the **Build an agent** tile, select **Create an agent** (or on the **Build** page, select the **Agents** tab); and create a new agent named `expenses-agent`. If prompted, set the **Interaction mode** to **Text**.

     When ready, your agent opens in the agent playground.

    ![Screenshot of the agent playground.](./media/expenses-agent.png)

1. In the model drop-down list, ensure that a model has been deployed and selected for your agent.
1. Assign your agent the following **Instructions**:

    ```
   You are an AI agent that advises employees on expenses policies and expense claim processes.
    ```

1. Use the **Save** button to save the changes.
1. Test the agent by entering the following prompt in the **Chat** pane:

    ```
   What can you help me with?
    ```

    The agent should respond with an appropriate answer based on its instructions.

    > **TIP**: If an error occurs due to instant reference quota still being initialized, in the **Model** list, select **Browse more models** and then search for and deploy any available gpt-5 or later model.

1. Now try this:

    ```
   How much can I claim for a taxi?
    ```

    The agent may respond with what *seems* like a correct answer. However, the agent currently has no knowledge of your company's expense policies and procedures; so the answer isn't grounded in accurate information.

    Let's fix that!

## Add a Foundry IQ knowledge base

Foundry IQ is a central connection point for data sources that agents can use as knowledge bases. It enables you to create and manage a collection of knowledge that multiple agents can use, without the need to code data access and query logic in each agent.

### Download expenses policy documentation

1. Open a new browser tab, and navigate to **[expenses_policy.docx](data/expenses_policy.docx){:target="_blank"}**. We'll use this to provide a knowledge source that the agent can use to answer questions about expense claims.

    > **Tip**: This is a very small document for the purposes of this lab. In reality, an enterprise knowedge base would likely consist of a large volume of data - often in one or more databases or other enterprise systems.

1. Download **expenses_policy.docx** to your local computer (it doesn't matter where).

### Create the Foundry IQ search resource

1. Return to the browser tab containing the Foundry portal agent playground, and in the main navigation pane on the left, select **Knowledge** to open the Foundry IQ page.

    ![Screenshot of the Foundry IQ page.](./media/foundry_iq.png)

1. At the bottom of the page, select the **Create a new resource** link to create a new Foundry IQ (Azure AI Search) resource in your Azure subscription.

    ![Screenshot of the Foundry IQ Resource dialog.](./media/foundry_iq_resource.png)

    Enter the following values, accept the cost acknowledgement, and create your resource:

    - **Resource name**: `clientops-<yourname>-search`
    - **Subscription**: *Your Azure subscription.*
    - **Resource group**: *The resource group containing your Microsoft Foundry resource.*
    - **Region**: Any available region.
    - **Pricing tier**: Basic

    > **Note**: If you can't create the resource, or the portal offers a Foundry IQ resource that is **Managed by Foundry** instead, ask your facilitator which one to use. Creating the resource needs permission to create resources in your resource group.

1. Wait for the Foundry IQ resource to be created. It can take a few minutes. Leave this browser tab open: you come back to it after the next task.

### Required: set API access control to Both on the search resource

> **Important: don't skip this task.** A new search resource accepts only *role-based access* (Microsoft Entra ID), but Foundry connects to it with an *API key*. Until you set **API access control** to **Both**, uploading the policy file and chatting with the knowledge base fail with access errors. This is the step most people miss.

1. Open a new browser tab and navigate to the [Azure portal](https://portal.azure.com){:target="_blank"} at `https://portal.azure.com`; signing in with your Azure credentials.
1. In the search box at the top of the portal, enter `rg-clientops-<yourname>` (or the resource group your facilitator gave you), and open the resource group. Verify that your Foundry IQ search resource is listed along with your Microsoft Foundry resource and project.

    ![Screenshot of resources in the Foundry portal.](./media/azure_resource_group_with_search.png)

1. Select the search resource, `clientops-<yourname>-search`, to open it. (Its type is **Search service**.)
1. In the navigation pane on the left of the search resource, select **Keys**. It is under **Settings** (or **Security + networking**, depending on your portal version).
1. Under **API access control**, select **Both** (API keys and role-based access control). If you're asked to confirm the change, select **Yes**.
1. Wait for the notification that the change is saved. Then **check**: refresh the browser page, open **Keys** again, and make sure **Both** is still selected. If it isn't, select **Both** again.

    Keep this **Keys** page in mind: later in this lab you copy a key from it into Foundry. Never paste a key into a lab file, a results file or a chat.

    > **Note**: If you can't change **API access control**, your account isn't allowed to. Ask your facilitator to set it to **Both** on `clientops-<yourname>-search`, and don't continue until it shows **Both**.

### Give your project read access to the search resource

You also give your Foundry project permission to read the search indexes, so the agent can search them with its own identity.

1. In the navigation pane on the left of the search resource, select **Access control (IAM)**.

    ![Screenshot of the AI Search access control page.](./media/ai_search_iam.png)

1. In the **Add** drop-down list, select **Add role assignment**. Then, on the **Role** tab, search for and select the `Search Index Data Reader` role, and then select **Next**.

    ![Screenshot of the Add role assignment (role) page.](./media/add_role_assignment_role.png)

1. On the **Members** tab, select **Managed identity**, and then use the **+Select members** link to search for and select your **Foundry project** identity (`clientops-<yourname>`).

    ![Screenshot of the Add role assignment (member) page.](./media/add_role_assignment_member.png)

1. Complete the process to **Review and assign** the role membership to add your Foundry project's managed identity to the *Search Index Data Reader* role on your Foundry IQ search resource.

    > **Note**: If **Add role assignment** is not available or fails, your account isn't allowed to assign roles. Ask your facilitator to assign the *Search Index Data Reader* role on `clientops-<yourname>-search` to your project's managed identity, and continue when it's done.

1. Leave the Azure portal tab open (you need it again later in this lab), and return to the Foundry portal tab.

### Check the connection in Foundry

1. In the Foundry portal, on the **Knowledge** page, refresh the browser page.

    When your Foundry IQ resource is connected, the page shows a **Connection** box with the name of your search resource, and a **Create a knowledge base** button (there are no knowledge bases yet).

    ![Screenshot of the Foundry IQ knowledge bases page.](./media/foundry_iq_knowledge_bases.png)

1. Check that the **Connection** box shows `clientops-<yourname>-search`. If it shows another resource, select your search resource in the drop-down list.

    > **Tip**: If the page doesn't show your connection after a few minutes, select **Manage connections** (or **Manage**), select your search resource, and connect to it.

### Create a knowledge base from the policy document

In Foundry IQ you create a knowledge base by first adding a *knowledge source* (here, the uploaded policy file), and then saving the knowledge base around it.

1. **Before you start, check the access setting.** In the Azure portal tab, on your search resource's **Keys** page, **API access control** must show **Both**. If it shows anything else, go back to the task **Required: set API access control to Both on the search resource**, and fix it first.
1. On the **Knowledge** page, select **Create a knowledge base**.
1. When you're asked to choose a knowledge source type, select **Upload files**, and then select **Connect** (if that button is shown). The **Create a knowledge source** dialog opens.
1. Under **Files**, select **Add files or drag and drop**. In the file dialog, go to the folder where you downloaded **expenses_policy.docx** (usually **Downloads**), select the file, and select **Open**. You can also drag the file from your folder onto the box.

    The file appears in the list under the box, with its size. The dialog says the files are uploaded after the knowledge source is created.

1. Complete the rest of the dialog:
    - **Name**: `expenses-policy`
    - **Description**: `Company expenses policy`
    - **Embedding model**: keep the default (for example **text-embedding-3-small**). If no model is shown, select the one the portal offers, and let it deploy.
    - **Advanced settings**: leave as they are.

    ![Screenshot of the Create a knowledge source dialog.](./media/foundry_iq_file.png)

1. Select **Create**. The knowledge base creation page opens, with `expenses-policy` listed as its knowledge source.
1. On the knowledge base creation page, enter these values, and leave the other settings as they are:
    - **Name**: `expenses-documentation`
    - **Description**: `Expense guidelines for employees`
    - **Chat completions model**: your `gpt-5.4-mini` deployment (if this setting is shown)

    Leave the **Improve retrieval** section (retrieval instructions) empty.

    > **Note**: The *retrieval instructions* are used by Foundry IQ to guide how knowledge is searched for in the available knowledge sources (in this case, there's only one; but there could be more!)

1. Select **Save knowledge base** (if you then see a **Save** button, select it too).
1. Refresh the browser page, and check that the status of the `expenses-policy` knowledge source is **Active**. If it isn't yet, wait a minute and refresh again. For a small file this takes about a minute.

    > **Tip**: If the upload or the knowledge source fails with an access or permission error, check that **API access control** on your search resource is set to **Both** (task **Required: set API access control to Both on the search resource**), wait two minutes, and try again.

### Switch the connection to key authentication

Foundry connects to the search resource with an API key. In this task you give the connection the key.

1. On the knowledge base page, select the back button to return to the **Knowledge** page. Then select the **Manage** link next to the **Connection** drop-down list.
1. Scroll down to **Connected resources**, and select the row for `clientops-<yourname>-search`. Find the **Authentication** section.
1. Select **Key authentication**, and then select **Edit authentication**.
1. Leave the dialog open, and switch to the Azure portal tab, which should still be open on your search resource. Select **Keys**, and copy the **Primary admin key** (use the copy button next to it).
1. Switch back to the Foundry portal tab, paste the key into the dialog, and select **Save**.

    > **Important**: Paste the key only into this Foundry dialog. Don't save it anywhere else, and don't share it.

1. Close the Azure portal tab. Then, in the Foundry portal, in the navigation pane, select **Knowledge**, and open your `expenses-documentation` knowledge base.

## Use the knowledge store in the expenses agent

Now you're ready to use the new knowledge store in the expenses agent.

1. In the page for your saved knowledge store, in the **Use in an agent** drop-down list, select your expenses agent.

    The agent is opened in the agent playground, with the knowledge store attached.

1. Select **Save**, so the agent keeps the knowledge store, and then use the **New chat** button to start a new conversation. A chat only uses settings that have been saved.

1. In the chat pane, enter the following query:

    ```
   How much can I claim for a taxi?
    ```

1. Review the response from the agent, and note that at the bottom of the response, a citation for the expenses documentation is listed.

    ![Screenshot of the agent response.](./media/expenses_agent_with_knowledge.png)

    The expenses agent is now using Foundry IQ to access the expenses documentation knowledge store when needed to answer a user's question.

    > **Tip**: If an error occurs when calling the Foundry IQ tool, wait a minute or so then restart the chat conversation and try again.

## Summary

In this exercise, you explored how to use Foundry IQ to connect an agent to a knowledge source. While the example in this exercise is simple, it demonstrates the ability to ground agents in contextual knowledge to improve the accuracy and relevance of responses.

Using Foundry IQ offers many advantages over a custom implementation of the retrieval augmented generation (RAG) pattern that's prevalent in generative AI solutions. By centralizing access to knowledge in a single tool, you can offload the data source selection and retrieval logic to Foundry IQ, and reuse knowledge sources across multiple agents without the need to duplicate code or data access logic.

## Keep your resources

Keep these, because the capstones use them:

- the Foundry IQ search resource, `clientops-<yourname>-search`, with **API access control** set to **Both** and its role assignment: **Capstone 2** builds the course knowledge base on it, and Capstones 4 and 6 and the final capstone use that knowledge base
- your project and the `gpt-5.4-mini` deployment

The `expenses-agent` agent and the `expenses-documentation` knowledge base are only for practice, and no later activity uses them. You can leave them, or delete just those two items from the **Agents** tab and the **Knowledge** page.

> **Important**: Don't delete your `clientops-<yourname>` project, its Foundry resource or the resource group: the next labs and capstones use them. You delete everything at the end of the course, in the final capstone.

> **Note**: The Foundry IQ search resource (Basic tier) is charged for every hour it exists, even when no one is using it. Facilitators: plan the course so that it is created close to Capstone 2, and make sure it is deleted at the end of the course.

---

*Source: Microsoft Learning exercise [07-foundry-iq](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/07-foundry-iq.html), with the key and knowledge base steps from Microsoft Learning exercise [B1-create-a-foundry-iq-knowledge-agent](https://github.com/MicrosoftLearning/mslearn-ai-agents/blob/main/Instructions/Consolidated/B1-create-a-foundry-iq-knowledge-agent.md), used under the MIT License (see [LICENSE-MICROSOFT](../../LICENSE-MICROSOFT.md)). For this course, the resource and project names are changed, the Anton helper is removed, and the clean-up section is replaced by what to keep for later activities. The expenses policy file is a copy of Microsoft's, the role name is corrected to the one the portal shows, notes are added for accounts with limited permissions, the Azure portal access settings (API access control set to Both, and the role) are moved before the knowledge base is created, and the file upload steps are written out in full.*
