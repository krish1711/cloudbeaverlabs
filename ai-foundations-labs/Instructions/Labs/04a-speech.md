---
lab:
  module: 'Module 4'
  title: Get started with speech in Microsoft Foundry
  description: Use Microsoft Foundry to try out Azure Speech - Voice Live.
  level: 200
  duration: 25 minutes
  islab: true
  primarytopics:
    - Azure
    - Microsoft Foundry
---

# Get started with speech in Microsoft Foundry

In this lab, you'll use Azure Speech in Microsoft Foundry Tools to create a speech-capable agent.

This exercise takes approximately **25** minutes.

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

## Summary

In this exercise, you explored the Azure Speech Voice Live tool in Microsoft Foundry, and how to use it to build a conversational agent. Azure Speech includes multiple speech capabilities that you can use to build AI applications and agents that transcribe speech, or generate spoken output from text.

## Keep your resources

Keep your project and the `gpt-5.4-mini` deployment for the next labs and capstones.

The `speech-agent` agent is only for practice, and no later activity uses it. You can leave it, or delete just that agent from the **Agents** tab on the **Build** page.

> **Important**: Don't delete your `clientops-<yourname>` project, its Foundry resource or the resource group: the next labs and capstones use them. You delete everything at the end of the course, in the final capstone.

---

*Source: Microsoft Learning exercise [04a-speech](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/04a-speech.html), used under the MIT License (see [LICENSE-MICROSOFT](../../LICENSE-MICROSOFT.md)). For this course, the resource and project names are changed, the Anton helper is removed, and the clean-up section is replaced by what to keep for later activities.*
