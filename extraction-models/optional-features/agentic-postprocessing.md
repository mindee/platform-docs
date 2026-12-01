---
description: >-
  Define post-processing tasks in natural language and execute them
  automatically.
hidden: true
noIndex: true
icon: brain-circuit
---

# Agentic Postprocessing

## Overview

Agentic Postprocessing enables you to create additional fields in your response. The value of these fields is computed based on instructions you provide.

Using these instructions, we generate computer code that will run after the extraction step is completed. Since the code is generated only once, the output stays deterministic across all runs.

Non-exhaustive list of building blocks available:

* compare fields to each other
* perform mathematical operations
* perform textual operations (join, split, find, change case, ...)
* use logic conditions (if, unless, when, ...)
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
* etc etc

## Add Postprocessing

Access the section by clicking on the "Agentic Postproceesing" link in your model's main page.

From there, click on the "Add postprocessing" button.

Next, write your instructions in the provided text box:

<figure><img src="../../.gitbook/assets/agentic-postprocessing-write.png" alt="Add postprocessing write instructions" width="489"><figcaption></figcaption></figure>

Finally, click on the "Generate" button.

The system will now transform your instructions into code.

At this point, the postprocessing will have a "Generating" tag. Generation can take up to a minute, depending on the complexity of your instructions.

### Activating the Postprocessing

After the generation completes, the postprocessing will have a "Waiting for activation" tag.

Open the postprocessing by clicking on it. You'll want to look over a few things before activating it.

You can directly change the field's name as it will appear in the response. Names must be in 'snake\_case'.

Like regular fields, the computed field has a type.

Check that the type, text description, and diagram match your instructions.

If they don't, you can change the instructions and click on the "Regenerate" button.

If you have some documents in your [Live Test](../../models/live-test.md) history, you can use them to test that the prostprocessing is working as expected. Select a file from the dropdown list and click on the "Run preview" button.

If everything is OK, click the "Activate" button to enable the postprocessing. It will now run every time a file is sent.

### Generation Failure

In some cases, the system is not able to create the code, and the postprocessing with have a "Generation failed" tag.

When this happens, opening the postprocessing will contain a detailed explanation of what went wrong.

Some common failure reasons:

* Fields specified in the instructions are not found in the model's [Data Schema](../data-schema.md).\
  To fix, use the field's name (not title) in quotes, i.e. `'total_amount'`.
* The system could not understand the instructions.
* An invalid operation is requested.

## Frequently Asked Questions

<details>

<summary><strong>Can I use data from the Internet?</strong></summary>

For security reasons, the code is executed in a restricted environment with no network access.

</details>
