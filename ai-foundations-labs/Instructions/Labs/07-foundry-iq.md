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

### Set up access to the search resource in the Azure portal

Foundry connects to your new search resource with an *API key*, but a new search resource may accept only *role-based access* (Microsoft Entra ID). In this task you allow both, and you give your project permission to read the search indexes. If you skip it, uploading files or chatting with the knowledge base can fail with an access error.

1. Open a new browser tab and navigate to the [Azure portal](https://portal.azure.com){:target="_blank"} at `https://portal.azure.com`; signing in with your Azure credentials.
1. In the search box at the top of the portal, enter `rg-clientops-<yourname>` (or the resource group your facilitator gave you), and open the resource group. Verify that your Foundry IQ search resource is listed along with your Microsoft Foundry resource and project.

    ![Screenshot of resources in the Foundry portal.](./media/azure_resource_group_with_search.png)

1. Select the search resource, `clientops-<yourname>-search`, to open it.
1. In the navigation pane on the left of the search resource, expand **Settings**, and select **Keys**.
1. Under **API access control**, select **Both** (API keys and role-based access control). If you're asked to confirm the change, select **Yes**. Wait for the notification that the change is saved.

    With **Both**, Foundry can connect with the key, and the agent can also use your project's identity and the role you assign next.

    > **Note**: Don't copy the keys from this page, and never paste them into a lab file or results file.

1. In the navigation pane on the left of the search resource, select **Access control (IAM)**.

    ![Screenshot of the AI Search access control page.](./media/ai_search_iam.png)

1. In the **Add** drop-down list, select **Add role assignment**. Then, on the **Role** tab, search for and select the `Search Index Data Reader` role, and then select **Next**.

    ![Screenshot of the Add role assignment (role) page.](./media/add_role_assignment_role.png)

1. On the **Members** tab, select **Managed identity**, and then use the **+Select members** link to search for and select your **Foundry project** identity (`clientops-<yourname>`).

    ![Screenshot of the Add role assignment (member) page.](./media/add_role_assignment_member.png)

1. Complete the process to **Review and assign** the role membership to add your Foundry project's managed identity to the *Search Index Data Reader* role on your Foundry IQ search resource.

    > **Note**: If you can't change **API access control**, or **Add role assignment** is not available or fails, your account isn't allowed to make these changes. Ask your facilitator to set **API access control** to **Both** on `clientops-<yourname>-search` and to assign the *Search Index Data Reader* role to your project's managed identity, and continue when it's done.

1. Close the tab containing the Azure portal, and return to the Foundry portal tab.

### Connect Foundry to the search resource

1. In the Foundry portal, on the **Knowledge** page, refresh the browser page if it still shows the resource being created.

    When your Foundry IQ resource is connected, the page shows a **Connection** box with the name of your search resource, and a **Create a knowledge base** button (there are no knowledge bases yet).

    ![Screenshot of the Foundry IQ knowledge bases page.](./media/foundry_iq_knowledge_bases.png)

1. Check that the **Connection** box shows `clientops-<yourname>-search`. If it shows another resource, select your search resource in the drop-down list.

    > **Tip**: If the page doesn't show your connection after a few minutes, select **Manage connections** (or **Manage**), select your search resource, and connect to it. If you're asked for an authentication type, choose **API key** (key-based authentication).

### Create a knowledge base and upload the policy document

1. Select **Create a knowledge base**, and complete the basic configuration of the knowledge base by assigning the following values:
    - **Name**: `expenses-documentation`
    - **Description**: `Expense guidelines for employees`

    Leave the **Improve retrieval** section unconfigured.

    > **Note**: The *retrieval instructions* are used by Foundry IQ to guide how knowledge is searched for in the available knowledge bases (in this case, there's only one knowledge base; but there could be more!)

1. In the **Add knowledge sources** pane, select **Upload files**. The **Create a knowledge source** dialog opens.
1. Under **Files**, select **Add files or drag and drop**. In the file dialog, go to the folder where you downloaded **expenses_policy.docx** (usually **Downloads**), select the file, and select **Open**. You can also drag the file from your folder onto the box.

    The file appears in the list under the box, with its size. The dialog says the files are uploaded after the knowledge source is created.

1. Complete the rest of the dialog:
    - **Name**: `expenses-policy`
    - **Description**: `Company expenses policy` *(optional)*
    - **Embedding model**: keep the default (for example **text-embedding-3-small**). If no model is shown, select the one the portal offers, and let it deploy.
    - **Advanced settings**: leave as they are.

    ![Screenshot of the Create a knowledge source dialog.](./media/foundry_iq_file.png)

1. Select **Create**.
1. Wait for the file to be uploaded and processed. The knowledge source shows in the **Knowledge sources** list of your knowledge base. For a small file this takes about a minute.

    > **Tip**: If the upload fails with an access or permission error, check that **API access control** on your search resource is set to **Both** (previous task), wait two minutes, and try the upload again.

1. Select **Save** (or **Create**) to save the knowledge base. The knowledge base page opens, showing `expenses-documentation` with the `expenses-policy` source.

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

*Source: Microsoft Learning exercise [07-foundry-iq](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/07-foundry-iq.html), used under the MIT License (see [LICENSE-MICROSOFT](../../LICENSE-MICROSOFT.md)). For this course, the resource and project names are changed, the Anton helper is removed, and the clean-up section is replaced by what to keep for later activities. The expenses policy file is a copy of Microsoft's, the role name is corrected to the one the portal shows, notes are added for accounts with limited permissions, the Azure portal access settings (API access control set to Both, and the role) are moved before the knowledge base is created, and the file upload steps are written out in full.*
