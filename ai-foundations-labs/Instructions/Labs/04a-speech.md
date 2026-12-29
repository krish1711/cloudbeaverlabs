---
lab:
  module: 'Module 4'
  title: Get started with speech in Microsoft Foundry
  description: Use Microsoft Foundry to try out Azure Speech - Voice Live, and give an agent Azure Speech tools through MCP.
  level: 200
  duration: 45 minutes
  islab: true
  primarytopics:
    - Azure
    - Microsoft Foundry
---

# Get started with speech in Microsoft Foundry

In this lab, you'll use Azure Speech in Microsoft Foundry Tools to create a speech-capable agent. Then you'll see a second way to use Azure Speech: as a tool that an agent calls through a *Model Context Protocol (MCP)* server, to turn text into an audio file and audio files into text.

This exercise takes approximately **45** minutes.

## Create a Microsoft Foundry project

Microsoft Foundry uses projects to organize models, resources, data, and other assets used to develop an AI solution.

1. In a web browser, open [Microsoft Foundry](https://ai.azure.com){:target="_blank"} at `https://ai.azure.com` and sign in using your Azure credentials. Close any tips or quick start panes that are opened the first time you sign in, and if necessary use the **Foundry** logo at the top left to navigate to the home page.
1. If you already have your `clientops-<yourname>` project from Module 1, select it and go to the next step. If you do not have any existing projects, you may be prompted to create one. If so, create a new project named `clientops-<yourname>` (for example, `clientops-priyas`); expanding the  **Advanced options** area to specify the following settings for your project:
    - **Foundry resource**: `clientops-<yourname>-resource`
    - **Subscription**: *Your Azure subscription*
    - **Resource group**: `rg-clientops-<yourname>` *(or the resource group your facilitator gives you)*
    - **Region**: Select any of the **AI Foundry recommended** regions in [this list](https://learn.microsoft.com/azure/foundry/openai/how-to/responses#supported-regions){:target="_blank"}

    > **Tip**: Depending on your permissions in the Azure subscription, you may need to clear the option to set up recommended resources.

1. Wait for your project to be created, and close any welcome dialogs that are displayed. It may take a few minutes. After creating or selecting a project in the new Foundry portal, it should open in a page similar to the following image:

    ![Screenshot of the Foundry project home page.](./media/foundry-portal-home.png)

## Create an agent

Now let's create an agent.

1. On the **Home** page, in the **Build an agent** tile, select **Create an agent** (or on the **Build** page, select the **Agents** tab); and create a new agent named `speech-agent`. If prompted, set the **Interaction mode** to **Text**.

     When ready, your agent opens in the agent playground.

    ![Screenshot of the agent playground.](./media/speech-agent.png)

1. In the model drop-down list, ensure that a model has been deployed and selected for your agent.
1. Assign your agent the following **Instructions**:

    ```
   You are an AI agent that provides information about AI and related topics. You answer questions concisely and precisely.
    ```

1. Use the **Save** button to save the changes.
1. Test the agent by entering the following prompt in the **Chat** pane:

    ```
   What can you help me with?
    ```

    The agent should respond with an appropriate answer based on its instructions.

    > **TIP**: If an error occurs due to instant reference quota still being initialized, in the **Model** list, select **Browse more models** and then search for and deploy any available gpt-5 or later model.

## Configure Azure Speech Voice live

Enabling speech mode for a Foundry agent integrates Azure Speech Voice Live - adding speech capabilities to the agent.

1. In the pane on the left, under the model selection list, enable **Voice mode**.

    If the **Configuration** pane doesn't open automatically, use the "cog" icon above the chat interface to open it.

1. In the **Configuration** pane, under **Voice mode**, review the default speech input and output configuration. You can try different voices, previewing them until you decide which one to use.
1. Close the **Configuration** pane and use the **Save** button to save the agent.

## Use speech to interact with the agent

Now you're ready to chat with the agent.

> **Tip**: Speech input works best in a quiet environment with a microphone or headset.

1. In the Chat pane, use the **Start** button to start a conversation with the agent. If prompted, allow access to the system microphone.

    The agent will start a speech session, and listen for your prompt.

1. When the app status is **Listening…**, say something like `"How does speech recognition work?"` and wait for a response.

    ![Screenshot of a speech session.](./media/speech-session.png).

1. When the status changes to **Speaking…**, the app uses text-to-speech to vocalize the response from the model. To see the original prompt and the response as text, select the **cc** button on the bottom of the chat screen.
1. To continue the conversation, just ask another question, such as `"How does speech synthesis work?"`, and review the response.
1. When you have finished chatting with the agent, use the **X** icon to end the session. A transcript of the conversation will be displayed.

## View client code

To use your agent in a custom application, you need to write code that uses the Azure Speech Voice Live SDK to handle streaming audio input and output.

1. Select **Continue in code** at the top of the chat screen to view sample code for an agent client.
1. Review the code; noting that it handles:
    - Connectivity to your project to access the agent.
    - Audio streaming for input and output.
    - Use of audio devices, such as microphones and speakers.

## Give an agent Azure Speech tools with MCP

Voice mode lets you *talk* with an agent in real time. Azure Speech can also be a *tool* that an agent calls when a task needs it, through the **Azure Speech MCP Server**. The agent can then:

- turn text into speech, and save the result as an audio file
- turn an audio file, such as a recorded call, into text

The tool saves the audio files it creates in an Azure storage container that you own, so you create that first.

> **Note**: Some of the technologies in this part are in preview. You may see unexpected behavior, warnings or errors. If you can't complete a step (for example, the **Azure Speech MCP Server** isn't in the catalog, or a policy blocks key access), tell your facilitator and read the rest of this section to see what the tool does.

### Create a storage account and container

1. In a new browser tab, open the [Azure portal](https://portal.azure.com){:target="_blank"} at `https://portal.azure.com`, and sign in.
1. Select **Create a resource**, search for `Storage account`, select **Storage account**, and select **Create**. Use these settings:
    - **Subscription**: your subscription
    - **Resource group**: `rg-clientops-<yourname>` *(or the resource group your facilitator gives you)*
    - **Storage account name**: `stclientops<yourname>` (only lowercase letters and numbers are allowed, and the name must be unique in Azure: if it's taken, add a number, such as `stclientopspriyas1`)
    - **Region**: the same region as your Foundry project
    - **Preferred storage type** (or **Primary service**): **Azure Blob Storage or Azure Data Lake Storage Gen 2**
    - **Performance**: **Standard**
    - **Redundancy**: **Locally-redundant storage (LRS)**
1. Select **Review + create**, then **Create**, and wait for the deployment to finish. Then select **Go to resource**.
1. In the navigation pane of the storage account, expand **Data storage**, and select **Containers**. Select **+ Add container** (or **+ Container**), name it `files`, and select **Create**. This is where the agent saves the audio files it creates.
1. In the **...** menu at the end of the `files` row, select **Generate SAS**. Make sure you generate the SAS on the `files` *container*, not on the storage account's **Shared access signature** page. Use these settings:
    - **Signing method**: **Account key**
    - **Signing key**: **Key 1**
    - **Stored access policy**: **None**
    - **Permissions**: open the list and select **every permission** in it (for example **Read**, **Add**, **Create**, **Write**, **Delete**, **List** and any others shown). The tool fails with a "missing required permissions" error if any are left out. This is safe here because the container is only for this lab and the SAS expires tomorrow.
    - **Start**: now. **Expiry**: 11:59 PM tomorrow
    - **Allowed IP addresses**: leave blank
    - **Allowed protocols**: **HTTPS only**
1. Select **Generate SAS token and URL**, and copy the **Blob SAS URL**. Keep this tab open.

    A *SAS URL* (shared access signature) is a link that gives limited access to the container, for a limited time. The agent's tool uses it to save audio files.

    > **Important**: Treat the SAS URL and your project API key like passwords. Paste them only into the Foundry dialog in the next steps. Don't save them in a file, a chat or your project record. If you lose one, generate it again.

### Create an agent for the speech tool

1. In Foundry, on the **Build** page, select the **Agents** tab, and create a new agent named `speech-tool-agent`. If prompted, set the **Interaction mode** to **Text**. Make sure `gpt-5.4-mini` is selected as the model.
1. Assign the agent the following **Instructions**:

    ```text
    You are an AI agent for the Client X customer-service team. Use the Azure Speech tool to turn text into speech and to transcribe audio files. After each tool call, give the link or the text that the tool returned.
    ```

1. Select **Save**.
1. Open your project's home page (select the Foundry logo, then your project), and copy the **API key**.

### Connect the Azure Speech MCP Server

1. In the navigation pane on the left, select **Tools**. On the **Tools** tab, connect a tool: on the **Catalog** tab, search for `Azure Speech`, select **Azure Speech MCP Server**, and connect it with these settings:
    - **Name**: `speech-tool`
    - **Remote MCP Server endpoint**: `https://{foundry-resource-name}.cognitiveservices.azure.com/speech/mcp?api-version=2025-11-15-preview`
    - **Parameters** - **foundry-resource-name**: `clientops-<yourname>-resource` (your Foundry resource name)
    - **Authentication**: **Key-based**
    - **Ocp-Apim-Subscription-Key**: paste your project API key
    - **X-Blob-Container-Url**: paste the **Blob SAS URL** of your `files` container
1. Wait for the connection to be created, and view its details page.
1. On the details page, select **Use in an agent**, and select `speech-tool-agent`.

    The agent opens in the playground. Check that the Azure Speech tool appears in its **Tools** list. If it doesn't, under **Tools**, select **Add**, and add it from the tools you've connected. Then select **Save**.

### Test the speech tool

1. In the agent playground, select **New chat**, and enter:

    ```text
    Generate this as speech: "Hello, this is Client X customer service. Your refund for order ORD-7744 has been approved."
    ```

1. When prompted, approve the tool: select **Always approve all Azure Speech MCP Server tools**.

    > **Note**: If an error occurs when the tool is called, refresh the page and try the same prompt again.

    > **Tip**: If you see an error that the SAS token is missing required permissions, or the audio link doesn't work, the SAS is wrong or has expired. Generate a new SAS on the `files` container with every permission in the list selected. Then, on the **Tools** page, open `speech-tool` and replace the **X-Blob-Container-Url** value with the new Blob SAS URL (if you can't edit it, delete the connection and connect it again). Select **Save** on the agent, then **New chat**, and try again.

1. Select the audio link in the response to hear the speech.
1. In the Azure portal tab, open the `files` container, and select **Refresh**. The audio file the agent created is there: the tool saved it in your storage.
1. In the agent playground, enter:

    ```text
    Transcribe the audio file you just generated.
    ```

    The agent passes the file's link to the tool, and gets back the text. Compare it with the text you started with.
1. Enter this prompt to transcribe a sample recording:

    ```text
    Transcribe the file at https://labs.mycloudbeaver.com/ai-foundations-labs/Instructions/Labs/data/speech-sample.wav and summarize it in one sentence.
    ```

    The tool turns the speech into text, and the model writes the summary: two different jobs, done by the service and by the model.

    > **Note**: If you see a message that a Foundry guardrail blocked the interaction, the content safety checks flagged the transcribed text. Try the first transcription prompt again instead.

Voice mode and the speech tool both use Azure Speech, in different ways:

| | Voice mode | Azure Speech MCP tool |
|---|---|---|
| How you use it | Talk with the agent in real time | The agent calls the tool when a task needs it |
| Input | Your microphone | Text, or a link to an audio file |
| Output | Spoken replies | An audio file in your storage, or text |
| Client X example | A caller talks to the returns agent | Transcribing recorded calls, or creating a spoken message |

## Summary

In this exercise, you explored the Azure Speech Voice Live tool in Microsoft Foundry, and how to use it to build a conversational agent. You also connected the Azure Speech MCP Server to an agent as a tool, to create audio files from text and transcribe audio files, with a storage container to hold the results. Azure Speech includes multiple speech capabilities that you can use to build AI applications and agents that transcribe speech, or generate spoken output from text.

## Keep your resources

Keep your project and the `gpt-5.4-mini` deployment for the next labs and capstones.

The `speech-agent` and `speech-tool-agent` agents, the `speech-tool` connection and the `stclientops<yourname>` storage account are only for practice, and no later activity uses them. You can keep them, or delete them one by one: the agents from the **Agents** tab on the **Build** page, and the storage account from the Azure portal. The SAS URL stops working when it expires.

> **Important**: Don't delete your `clientops-<yourname>` project, its Foundry resource or the resource group: the next labs and capstones use them. You delete everything at the end of the course, in the final capstone.

---

*Source: Microsoft Learning exercise [04a-speech](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/04a-speech.html), used under the MIT License (see [LICENSE-MICROSOFT](../../LICENSE-MICROSOFT.md)). For this course, the resource and project names are changed, the Anton helper is removed, and the clean-up section is replaced by what to keep for later activities. The section "Give an agent Azure Speech tools with MCP" is adapted from the Microsoft Learning exercise [Use Azure Speech in an agent](https://microsoftlearning.github.io/mslearn-ai-language/Instructions/Exercises/05-azure-speech-mcp.html) (MIT License), without its code part; `speech-sample.wav` is that exercise's `speech_2.wav`.*
