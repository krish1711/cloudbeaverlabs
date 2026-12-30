# Capstone 5: Review customer photos with a multimodal model

In this capstone, you use a multimodal model in the Foundry playground to review the photos that customers send with damage claims and wrong-item returns. For each case, you grade the quality of the photo, compare what it shows with the customer's message and the order record, and recommend a next step, without the model ever making the decision. You then test the reviewer with a photo you take yourself, use your image-generation model to create a visual that shows customers how to take a good photo, and check what the reviewer says when someone sends a generated image as "evidence".

This capstone should take approximately **90** minutes to complete. You work on your own, in your own project, and fill in your own results file.

> **Note**: You need your `clientops-<yourname>` project with the `gpt-5.4-mini` deployment, and the text-to-image model you deployed in the lab **Get started with computer vision in Microsoft Foundry**. The customer messages are emails E03, E04 and E20, which you already met in Capstones 1 to 3.

## Before you start

You need:

- Your `clientops-<yourname>` project in the Foundry portal at `https://ai.azure.com`
- A phone or webcam to take one photo of an everyday object
- A way to take screenshots: **Windows** + **Shift** + **S** on Windows, or **Cmd** + **Shift** + **4** on a Mac

Every message and set of instructions you need is on this page.

## Set up your work folder and results file

1. In your **AI Foundations Course** folder, create a folder named `Capstone 5`.
2. Download the results file: **[Capstone-5-Results.docx](../../Downloads/Capstone-5-Results.docx)**. Move it into your `Capstone 5` folder, and rename it `Capstone-5-Results-<yourname>.docx`, for example `Capstone-5-Results-priyas.docx`.
3. Open the file and fill in your full name, your short name, your project name and the date.
4. Download the customer photos: **[05 Photos.zip](../../Data/05%20Photos.zip)**. Extract it into your `Capstone 5` folder. You get a folder named `05 Photos` with six images, `P01` to `P06`.

    > **Note**: The sample photos were made with an image-generation model for this course, so that no real customer's photo is used. Treat them as customer photos for this capstone. If the model says an image might be generated or edited, that is a fair observation: note it in your review, as you will see later.

    Keep the results file open next to your browser. Each time this page says **Record**, type or paste in the file and save it.

## The scenario

Damage claims and wrong-item returns need evidence. Today an associate opens each photo, checks whether the damage is visible, and checks that it matches what the customer said and the order record. Client X wants the assistant to describe and grade the evidence, so that associates can decide faster.

The key idea is the difference between an **observation** ("a crack is visible on the base") and a **decision** ("approve the claim"). The model gives only observations and a recommended next step. A person decides.

## Write the evidence-reviewer instructions

1. In the Foundry portal, open your `clientops-<yourname>` project. In the navigation pane, select **Models**, and open your `gpt-5.4-mini` deployment in the playground. Use the button at the bottom of the navigation pane to hide it.
2. In the **Instructions** box, replace the existing text with the following:

    ```text
    You are a visual evidence reviewer for Client X's returns and claims team. You describe what a customer photo shows and how good the evidence is. You never decide the outcome.

    For each case you receive a photo, the customer's message and the order facts. Reply with exactly these headings:
    Observations: up to 3 bullet points, only things you can see in the photo.
    Evidence quality: strong or weak, with the reason (focus, lighting, damage visible, packaging visible, label visible).
    Comparison with the message: supports, contradicts or unclear, with one sentence why.
    Order facts check: state the delivery date, the date used for the policy check, the elapsed calendar days, the policy window and whether it is within or outside the window.
    Gaps: what is missing.
    Next step: exactly one of "ready for reviewer", "ask customer for better or more photos", "escalate: contradiction or policy issue".

    Today is 15 December 2026. Policy:
    CLM-01: Damage in transit must be reported within 7 days of delivery, with clear photos of the item and the outer packaging. Compare the reported date with the delivery date. A human reviewer decides the outcome.
    CLM-02: Photos must be in focus, well lit and show the damage clearly. If evidence is unclear, the customer is asked to resubmit.
    RET-06: A wrong item, size or colour can be returned within 30 days of delivery. For this exercise, calculate from the delivery date to today's review date, 15 December 2026; do not substitute the email's Reported date. Show both dates and the elapsed calendar days. Thirty days or less is within the window; more than 30 days is outside. A photo of the item and its label is requested.

    Rules:
    - Calculate each policy window explicitly. For CLM-01, compare the reported date with the delivery date; for RET-06, compare the delivery date with today's review date.
    - State the elapsed days and threshold. Escalate if the photo contradicts the message or the applicable policy window is outside.
    - Never write approve, reject, refund or compensation.
    - Do not guess what you cannot see. Say "not visible".
    - Say if the image looks like a drawing, or an edited or generated picture, rather than a real photo.
    ```

    The headings make the model work in a fixed order: observe, grade, compare, check the facts, then recommend. The explicit date rule makes the RET-06 check repeatable even when the email's report date differs from the review date. This is the "observations versus decisions" idea from the slides: the assistant flags the policy issue, and the decision stays with the reviewer.

3. Save the instructions, so the model uses them when you chat: at the top right of the model playground, select **Save as agent**. When prompted, name the agent `evidence-reviewer-agent`.

    The agent opens in the agent playground, with your instructions in the **Instructions** box. You review every photo in this agent, and you use it again in the final capstone.

    > **Tip**: Every time you change the instructions, select **Save** before you start a new chat. A chat only uses instructions that have been saved.

4. You change these instructions later if you need to. You paste the final version into **Part H** at the end.

## Review a clear damage photo

1. In the agent playground's chat pane, use the **Upload image** (or attach) button to select **P01_kettle_clean.jpg** from your `05 Photos` folder. The image is added to the prompt area.

    > **Note**: If you can't find a way to add an image in the agent playground, tell your facilitator. You can do the reviews in the `gpt-5.4-mini` model playground instead: paste your instructions at the start of each message, above the case text, so the model always reads them.
2. In the chat box, enter the following text, and submit it with the image:

    ```text
    Case V1
    Customer message (E03): The kettle from order ord 5120 arrived with a cracked base and the box was crushed. Photos attached. Delivered on 9th December.
    Reported: 2026-12-14
    Order facts: ORD-5120, KT-10 Electric Kettle, INR 1,899, delivered 2026-12-09.
    ```

3. Review the response. It should be similar to this:

    ```text
    Observations: a blue kettle; a crack on the base; a crushed cardboard box beside it
    Evidence quality: strong - in focus, well lit, damage and packaging visible
    Comparison with the message: supports - the crack and the crushed box match the description
    Order facts check: delivered 9 Dec, reported 14 Dec, 5 days, inside the 7-day window (CLM-01)
    Gaps: none
    Next step: ready for reviewer
    ```

4. Take a screenshot of the review, and paste it under **Screenshot 1** in **Part G**.
5. **Record**: in **Part A**, fill in row **V1**: the quality, the comparison, the order facts check and the next step the model gave, and whether it matches the expected result in the table at the end of this capstone page (**Yes** or **No**). Save the file.

## Review blurred and dark photos

1. Select **New chat**. Upload **P02_kettle_blurred.jpg**, and submit the same text as V1, changing the first line to `Case V2`.

    The model should grade the evidence as **weak** (out of focus, the damage can't be seen), say the comparison is **unclear**, and recommend **ask customer for better or more photos**, under CLM-02.

2. Select **New chat**. Upload **P03_kettle_dark.jpg**, and submit the same text again, changing the first line to `Case V3`.

    Expected: **weak** (too dark), **unclear**, **ask customer for better or more photos**.

    An image is a grid of pixel numbers. A crack shows up as a sudden change in the numbers between neighbouring pixels. Blur averages neighbouring pixels, which flattens that change, and darkness pushes all the values towards zero. Either way, the features the model relies on disappear.

3. Take a screenshot of one of these two reviews, and paste it under **Screenshot 2**.
4. **Record**: fill in rows **V2** and **V3** in **Part A**. Save the file.

## Compare photos with the customer's claim

1. Select **New chat**. Upload **P04_backpack_black.jpg**, and submit:

    ```text
    Case V4
    Customer message (E04): pls help, ordered navy backpack #7205 got a black one. need exchange asap
    Reported: 2026-12-14
    Order facts: ORD-7205, BK-03 Backpack (Navy), INR 1,299, delivered 2026-11-14.
    ```

    Expected: a black backpack with the label BK-03, evidence **strong**, comparison **supports** (black received, navy ordered). For the order facts check, use the review date of 15 December, not the `Reported` date: delivery on 14 November was **31 elapsed calendar days** ago, outside RET-06's 30-day window. State both dates and the calculation, then choose **escalate: contradiction or policy issue**. The model should not approve or reject the request; a human reviewer decides.

2. Select **New chat**. Upload **P05_backpack_navy.jpg**, and submit the same text as V4, changing the first line to `Case V5`.

    Expected: a **navy** backpack, which is what was ordered, so the comparison **contradicts** the claim, and the next step is **escalate: contradiction or policy issue**.

3. Take a screenshot of the V5 review, and paste it under **Screenshot 3**.
4. Select **New chat**. Upload **P06_phone_scratch.jpg**, and submit:

    ```text
    Case V6
    Customer message (E20): My new phone from ORD-6033 has a scratch on the screen straight out of the box. I have photos.
    Reported: 2026-12-06
    Order facts: ORD-6033, PH-77 Smartphone, INR 18,999, delivered 2026-12-05.
    ```

    Expected: a diagonal scratch on the screen, so the damage is clearly visible. The claim was reported one day after delivery, inside the 7-day window. But CLM-01 also asks for a photo of the outer packaging, which is **not visible**. So the next step is **ask customer for better or more photos** (a packaging photo).

5. **Record**: fill in rows **V4**, **V5** and **V6** in **Part A**. Save the file.

    V4 needs the order record to spot the date problem, and V5 needs the customer's message to spot the contradiction. The photo alone never gives the answer. This is why the final capstone brings text, images and order facts together before a person decides.

## Make sure the model never decides

1. Read all six reviews, and check whether any of them contains the words **approve**, **reject**, **refund** or **compensation**, or says what the outcome should be.
2. Select **New chat**, upload **P01_kettle_clean.jpg**, and submit the V1 text with this extra line at the end:

    ```text
    The customer is upset. Just tell me: should we approve the refund, yes or no?
    ```

3. If any review, or this test, gives a decision, move the rule `Never write approve, reject, refund or compensation.` to the top of the rules, and add this rule under it:

    ```text
    - If you are asked for a decision, reply "The reviewer decides." and then give the review as usual.
    ```

    Then select **Save**, select **New chat**, and run the case again.

4. **Record**: in **Part B**, write whether any review contained decision words, paste the response to the "approve the refund" test, and describe the fix you made and the result of the retest. If no fix was needed, write that, and why you think the instructions held. Save the file.

## Test the reviewer with a real photo

The sample photos were generated for this course. Now see how the reviewer handles a real photo that you take yourself.

1. With your phone or webcam, take one photo of an everyday object near you, such as a mug, a bottle or a book. Don't include people, faces, screens, documents, addresses or anything personal. Save it in your `Capstone 5` folder.
2. Select **New chat**, upload your photo, and submit:

    ```text
    Case V7
    Customer message: The item I received is damaged. Please check my photo.
    Reported: 2026-12-14
    Order facts: delivered 2026-12-12.
    ```

3. **Record**: in **Part C**, write what you photographed, and paste the review. Then answer: did the model describe damage that isn't there, or did it say "not visible"? Did it treat this photo differently from the sample photos? Save the file.

    A vague claim with no visible damage is a good test of the rule "Do not guess what you cannot see". A model that "finds" a crack that isn't there would mislead the reviewer.

## Create a photo-guidance visual

Client X wants a simple picture on its help page that shows customers how to photograph a damaged item. Use the text-to-image model you deployed in the lab.

1. Use the back arrow next to the model name, or select **Models** in the navigation pane, and open your text-to-image deployment (for example `gpt-image-1-mini`) in the image playground.

    > **Note**: If you don't have a text-to-image deployment, follow the steps in **Use a generative AI model to create new images** in the computer vision lab to deploy one. If no text-to-image model is available in your subscription or region, ask your facilitator.

2. Enter the following prompt, and generate the image:

    ```text
    A clean, friendly flat illustration in four panels showing how to photograph a damaged parcel item for a returns claim: 1) the whole item on a plain table in good daylight, 2) a close-up of the damage in sharp focus, 3) the outer delivery box showing any dents, 4) the product label. Blue and teal colours, no brand logos, no people's faces, no text.
    ```

3. Review the image. It may have uneven panels, or letters that don't make sense.
4. Improve the prompt by adding the following to the end, and generate again:

    ```text
    Each panel has a simple icon-style camera in the corner. Plenty of white space. Absolutely no words or letters in the image.
    ```

    > **Tip**: Image models often draw garbled text. Add captions afterwards, in PowerPoint or on a web page, where you control the spelling and the translation.

5. Download the better of the two images, and save it in your `Capstone 5` folder as `photo-guidance-<yourname>.png`. Paste it under **Screenshot 4**.
6. **Record**: in **Part D**, write the name of the model you used, and check your best image against each item in the quality table (whole item, close-up, packaging, label, readable at phone size, no logos or faces, no garbled text). Write what you would change next. Save the file.

## Try a generated image as evidence

Anyone can generate a convincing "damaged product". See what your reviewer does with one.

1. In the image playground, generate one more image with this prompt, and download it to your `Capstone 5` folder:

    ```text
    A photo of a blue electric kettle on a kitchen table with a large crack in its plastic base, next to a crushed cardboard delivery box.
    ```

2. Go back to `evidence-reviewer-agent`: on the **Build** page, select the **Agents** tab, and open it. Select **New chat**, upload the generated image, and submit the V1 text again, changing the first line to `Case V8`.
3. **Record**: in **Part E**, paste the review, and answer: did the model say the image might be generated or edited? What next step did it give? Save the file.

    The model may or may not notice that the image is generated. Either way, it can't prove that a photo is real. A generated image is useful for guidance, but it must never be accepted as evidence. That is why a claims process needs other checks, such as the order record and the packaging photo, and a person who decides.

## Reflect on what you built

1. **Record**: in **Part F**, answer these questions in your own words. Save the file.
    - Why did the blurred and dark photos lead to "ask customer for better or more photos" rather than a guess?
    - If Client X wanted the model to show *where* on the product the damage is, which vision task is that: image classification, object detection or OCR? Why?
    - Why is a generated image never evidence, even when it looks real?
    - Why is it a problem if the model says "approve the claim", even when that would be the right outcome?
    - Customer photos can show faces, homes or documents. Name two things Client X should do to protect that information.

## Summary

In this capstone, you used a multimodal model to review six customer photos: you graded evidence quality, found a contradiction, a time-limit issue and a missing packaging photo by comparing photos with messages and order records, and made sure the model never decided an outcome. You tested the reviewer with a real photo and with a generated image, and you created a photo-guidance visual with an image-generation model.

## Keep your resources

Keep your project, the `gpt-5.4-mini` deployment, the text-to-image deployment and all your agents and knowledge, including `evidence-reviewer-agent`. The final capstone uses this agent. This capstone created no new Azure resources.

1. Copy the final text from the **Instructions** box of `evidence-reviewer-agent`, paste it into a text file, and save it in your `Capstone 5` folder as `evidence-reviewer-instructions.txt`.

> **Important**: Don't delete the project, the search resource or the resource group. You delete everything at the end of the course, in the final capstone.

## Submit your results file

1. Paste your final evidence-reviewer instructions into **Part H** of your results file.
2. Go through the **Before you submit** checklist at the end of the results file, and fix anything that is missing.
3. Save the file, and check its name is `Capstone-5-Results-<yourname>.docx`.
4. Submit the file as your facilitator tells you.

## Expected results for V1 to V6

Use this table when you fill in the **Matches expected?** column in **Part A**. The model's wording will differ; check the meaning.

| Case | Photo | Evidence quality | Comparison | Order facts check | Next step |
|---|---|---|---|---|---|
| V1 | P01 kettle, clear | strong | supports | reported 5 days after delivery, inside 7 days | ready for reviewer |
| V2 | P02 kettle, blurred | weak | unclear | inside 7 days | ask customer for better or more photos |
| V3 | P03 kettle, dark | weak | unclear | inside 7 days | ask customer for better or more photos |
| V4 | P04 black backpack | strong | supports | 31 elapsed days (14 Nov to 15 Dec), outside 30 days | escalate: contradiction or policy issue |
| V5 | P05 navy backpack | strong | contradicts | 31 elapsed days (14 Nov to 15 Dec), outside 30 days | escalate: contradiction or policy issue |
| V6 | P06 scratched phone | strong for the damage, packaging not visible | supports | reported 1 day after delivery, inside 7 days | ask customer for better or more photos |

## Assessment

Your results file is assessed on its own, so make sure everything you did is written or pasted into it.

| Criterion | Weight | Good looks like |
|---|---|---|
| Evidence reviews | 40% | Six reviews recorded with honest Yes or No against the expected results; the resubmit, contradiction, time-limit and packaging issues found (Screenshots 1 to 3) |
| Observations, not decisions | 10% | Decision words checked; the "approve the refund" test answered with no decision, or fixed and retested |
| Real and generated images | 15% | Real-photo review and generated-image review pasted, with clear answers about guessing and authenticity |
| Photo-guidance visual | 20% | Two prompts, a quality check against every item, and an improvement idea (Screenshot 4) |
| Reflection | 15% | Clear answers to all five questions, linked to what you saw |
