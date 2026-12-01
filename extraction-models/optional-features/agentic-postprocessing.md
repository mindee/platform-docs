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

Using the instructions you provide, we generate computer code that will be run after the extraction step is finished. Since the code is generated only once, the output stays deterministic across all runs.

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

The system will now transform your instructions into code. This can take up to a minute, depending on the complexity of your instructions.

## Frequently Asked Questions

<details>

<summary><strong>Can I use data from the Internet?</strong></summary>

For security reasons, the code is executed in a restricted environment with no network access.

</details>
