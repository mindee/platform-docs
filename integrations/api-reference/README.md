---
description: API reference including a test client and cURL samples.
icon: rectangle-api
---

# API Reference

In this section you can find the complete documentation of all routes, including cURL samples and a built-in testing tool.

{% include "../../.gitbook/includes/manual-integration-warning.md" %}

The Mindee HTTP API is RESTful, and returns data in a JSON format.

{% hint style="info" %}
If you would like to download the OpenAPI specification directly, it is available here:\
[https://api-v2.mindee.net/openapi.json](https://api-v2.mindee.net/openapi.json)
{% endhint %}

## Client Example

Here is a working example of the built-in test client for an Extraction Model. Other models are similar.

<figure><img src="../../.gitbook/assets/api-example_post-inference.png" alt=""><figcaption></figcaption></figure>

## Structure

The documentation is organized following the API routes:

* [Products](products/)
  * [Extraction](products/extraction-models/)
    * [RAG Documents](products/extraction-models/rag-documents.md)
  * [Split](products/split-models.md)
  * [Crop](products/crop-models.md)
  * [Classification](products/classification-models.md)
  * [Raw Text (OCR)](products/ocr-models.md)
* [Search](search.md)
