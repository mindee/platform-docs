---
description: >-
  Define tasks in natural language and run them automatically after extracting
  data.
icon: brain-circuit
---

# Agentic Postprocessing

## Overview

Agentic Postprocessing enables you to create additional fields in your response. The value of these fields is computed based on instructions you provide.

Using these instructions, we generate computer code that runs after the extraction step is completed. Since the code is generated only once, the output stays deterministic across all runs.

Non-exhaustive list of building blocks available:

* calculate values (add, subtract, multiply, divide, ...)
* manipulate text (join, split, find, change case, ...)
* apply conditional logic (if/else, and, or, unless, ...)
* compare fields to each other
* compare fields to static values
* compare fields to the current date

Any field from the model's [Data Schema](../data-schema.md) can be used.

## Use Cases

Many different common operations can be performed as a postprocessing.

Some examples include:

* Verify that line item totals match the invoice total amount
* Determine if an ID document is expired
* Flag receipts over a certain amount
* Join the first and last names together in a specific order
* Limit suppliers to a list of postal codes
* ...

## Add Postprocessing

Access the section by clicking on the "Agentic Postprocessing" link in your model's main page.

From there, click on the "Add postprocessing" button.

Next, write your instructions in the provided text box:

<figure><img src="../../.gitbook/assets/agentic-postprocessing-write.png" alt="Add postprocessing write instructions" width="489"><figcaption></figcaption></figure>

Finally, click on the "Generate" button.

The system will now transform your instructions into code.

At this point, the postprocessing will have a "Generating" tag. Generation can take up to a minute, depending on the complexity of your instructions.

### Activate the Postprocessing

After the generation completes, the postprocessing will have a "Waiting for activation" tag.

Open the postprocessing by clicking on it. You'll want to look over a few things before activating it.

You can directly change the field's name as it will appear in the response. Names must be in 'snake\_case'.

Like regular fields, the computed field has a type.

The "Explanation" text describes what the postprocessing does, in natural language.

The "Decision diagram" also describes the postprocessing, using a standard flow chart diagram.

Check that the type, "Explanation" text, and "Decision diagram" are correct. These are generated from your instructions and cannot be modified directly.

If you have some documents in your [Live Test](../../models/live-test.md) history, you can use them to test that the postprocessing is working as expected. Select a file from the dropdown list and click on the "Run preview" button. The "Postprocessing" tab is shown by default, it will include the result even if the postprocessing is not yet active.

If you need to make changes, update the instructions and click on the "Regenerate" button. You can repeat this process any number of times.

When everything is OK, click the "Activate" button to enable the postprocessing. It will now run every time a file is sent.

### Generation Failure

In some cases, the system is not able to create the code, and the postprocessing will have a "Generation failed" tag.

When this happens, opening the postprocessing will contain a detailed explanation of what went wrong.

Some common failure reasons and how to correct them:

* Fields specified in the instructions are not found in the model's [Data Schema](../data-schema.md):\
  Use the field [Name](../data-schema.md#fields-overview) (not Title) in quotes, i.e. `'total_amount'`.
* The system could not understand the instructions:\
  Ask the Mindee Agent for guidance.
* An invalid operation is requested:\
  For security and stability reasons, certain operations are not allowed. Open a [feature request](https://feedback.mindee.com/?b=682f69c9e2404756e7e68d1c) to tell us about your requirement.

## Frequently Asked Questions

<details>

<summary><strong>Can I use data from the Internet?</strong></summary>

For security reasons, the code is executed in a restricted environment with no network access.

</details>

<details>

<summary><strong>How is my data protected?</strong></summary>

The code is run in a dedicated sandbox which is destroyed after the task completes.

Only users belonging to your organization may access the postprocessing configuration and data.

</details>
