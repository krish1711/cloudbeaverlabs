---
lab:
  module: 'Module 5'
  title: Get started with computer vision in Microsoft Foundry
  description: Use generative AI models to interpret and generate visual data.
  level: 200
  duration: 30 minutes
  islab: true
  primarytopics:
    - Microsoft Foundry
---

# Get started with computer vision in Microsoft Foundry

In this lab, you'll use generative AI models in Microsoft Foundry to work with visual data.

This exercise should take approximately **30** minutes to complete.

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

## Use a generative AI model to analyze images

Computer vision models enable AI systems to interpret image-based data, such as photographs, videos, and other visual elements. In this exercise, you'll explore how the computer vision can be used in an agent to help identify vintage computer hardware.

1. Download **[images.zip](data/images.zip)** to your local computer.
1. Extract the downloaded archive in a local folder to see the files it contains. These files are the images you'll use AI to analyze.
1. Return to the browser tab containing your Microsoft Foundry project.
In the Navigation pane, select the **Catalog** page.

    Microsoft Foundry provides a large catalog of models, services, tools, and other assets that you can use in your AI apps and agents.

    ![Screenshot of the AI Foundry model catalog.](./media/discover_page.png)

1. On the **Models** tab, search the catalog for the `gpt-5.4-mini` model, and view the page for this model, which describes its features and capabilities.

    ![Screenshot of the gpt-5-mini model page.](./media/gpt-5-mini_page.png)

    
    > **Tip**: If you already have a *gpt* model deployment, you can use it instead of deploying a new one. Model availability in a project is subject to regional quotas. If you don't have enough quota to deploy the model in your project's region, you can use a different chat-enabled *gpt* model that supports chat completion. Alternatively, you can create a new project in a different region.

1. Use the **Deploy** button to deploy the model using the default settings. Deployment may take a minute or so. If deployment with the default settings fails, you can try using custom settings.

1. When the model has been deployed, view the model playground page that is opened, in which you can chat with the model.

    ![Screenshot of the model playground.](./media/model-playground.png)

1. Use the button at the bottom of the left navigation pane to hide it and give yourself more room to work with.
1. In the pane on the left, set the **Instructions** to `You are an AI assistant that helps people identify vintage computer hardware.`
1. In the chat pane, use the **Upload image** button to select one of the images you extracted on your computer. The image is added to the prompt area.

1. Enter prompt text like `What can you tell me about this?` and submit the prompt, which contains both the uploaded image and the text.
1. Review the response, which should include relevant information about the image you uploaded.

    You can select the image you have added to view it.

   ![Screenshot of a chat with an image in a prompt.](./media/image_prompt.png)

    > **TIP**: If an error occurs due to instant reference quota still being initialized, in the **Model** list, select **Browse more models** and then search for and deploy any available gpt-5 or later model.

1. Submit prompts that include the other images, such as `What is this?` or `Tell me about this.`

### View code

To develop a client app or agent that can use the model to interpret images, you can use the **OpenAI Responses** API.

1. In the **Chat** pane, select the **Call model** tab to view sample code.
1. Select the following code options:
    - **Language**: Python
    - **Authentication**: Key authentication

    The default sample code includes only a text-based prompt. To submit a prompt that analyzes an image, you can modify the **input** parameter to include both text and image content, as shown here:

    ```python
    from openai import OpenAI
    
    endpoint = "https://your-project-resource.openai.azure.com/openai/v1/"
    deployment_name = "gpt-5-mini"
    api_key = "<your-api-key>"
    
    client = OpenAI(
        base_url=endpoint,
        api_key=api_key
    )
    
    response = client.responses.create(
        model=deployment_name,
        input=[{
            "role": "user",
            "content": [
                {"type": "input_text", "text": "what's in this image?"},
                {"type": "input_image", "image_url": "https://an-online-image.jpg"},
            ],
        }],
    )
    
    print(f"answer: {response.output_text}")
    ```

    > **Tip**: If you are using a work or school account to sign into Azure, and you have sufficient permissions in the Azure subscription, you can open the sample code in VS Code for Web to experiment with image-based input content. You can obtain the **key** for your service in the **Code** tab of the model playground (above the sample code) and you can use the image **[joystick.png](data/joystick.png)** at `https://labs.mycloudbeaver.com/ai-foundations-labs/Instructions/Labs/data/joystick.png`. To learn more about using the OpenAI API to analyze images, see the [OpenAI documentation](https://platform.openai.com/docs/guides/images-vision#analyze-images).

## Use a generative AI model to create new images

So far you've explored the ability of a generative AI model to process visual input. Now let's suppose we want some appropriate images on a web site to support the computing history agent. Let's see how a model can generate visual output.

> **Tip**: This task requires a subscription that has access to image-generation models.

1. Use the "back" arrow next to the **gpt-5.4-mini** header (or select the **Models** page in the navigation pane) to view the model deployments in your project (don't save the model configuration if prompted).
1. Select **Deploy a base model** to open the model catalog.
1. In the **Collections** drop-down list, select **Direct from Azure**, and in the **Inference tasks** drop-down list, select **Text to image**. Then view the available models for image generation.

   ![Screenshot of image-generation models in the model catalog.](./media/0-image-generation-models.png)

    > **Tip**: The available models in your subscription may vary. Additionally, the ability to deploy models depends on regional availability and quota.

1. Select an available text-to-image model, such as **MAI-Image-2.7**, **gpt-image-2**, **gpt-image-1-mini** or **FLUX.2-pro**, and deploy it.

    *If one of these models is unavailable in your subscription or region, deploy another text-to-image model that's available.*

1. When the model has been deployed, it opens in the image playground.
1. Enter a prompt describing a desired image; for example, `A vintage PC with a CRT monitor.` Then review the generated image.

   ![Screenshot of the image playground with a generated image.](./media/generated_image.png)

### View code

If you want to develop a client app or agent that generates images using your model, you can use the OpenAI API.

> **Tip**: Model availability and playground features can vary. Some image-generation models might not show a **View code** or equivalent option. If your selected model doesn't include code samples, you can still complete the exercise by generating an image in the playground, or use another deployed text-to-image model that does expose code samples.

1. If your deployed model includes code samples, in the **Chat** pane, select **View code** to view sample code.
1. Select the following code options:
    - **Language**: Python
    - **SDK**: OpenAI SDK
    - **Authentication**: Key authentication

    The default sample code should look similar to this:

    ```python
    import base64
    from openai import OpenAI
    
    endpoint = "https://your-project-resource.openai.azure.com/openai/v1/"
    deployment_name = "your-text-to-image-model-deployment"
    api_key = "<your-api-key>"
    
    client = OpenAI(
        base_url=endpoint,
        api_key=api_key
    )
    
    img = client.images.generate(
        model=deployment_name,
        prompt="A cute baby polar bear",
        n=1,
        size="1024x1024",
    )
    
    image_bytes = base64.b64decode(img.data[0].b64_json)
    with open("output.png", "wb") as f:
        f.write(image_bytes)
    ```

## Summary

in this exercise, you explored the use of vision-enabled models in Microsoft Foundry, including models that can accept vision data as input and models that can generate images based on text descriptions.

## Keep your resources

Keep your project, the `gpt-5.4-mini` deployment and the text-to-image model deployment you created. **Capstone 5** uses an image-generation model, so you don't need to deploy another one there.

> **Important**: Don't delete your `clientops-<yourname>` project, its Foundry resource or the resource group: the next labs and capstones use them. You delete everything at the end of the course, in the final capstone.

---

*Source: Microsoft Learning exercise [05a-image-analysis](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/05a-image-analysis.html), used under the MIT License (see [LICENSE-MICROSOFT](../../LICENSE-MICROSOFT.md)). For this course, the resource and project names are changed, the Anton helper is removed, the image files are hosted in this course's repository, and the clean-up section is replaced by what to keep for later activities.*
