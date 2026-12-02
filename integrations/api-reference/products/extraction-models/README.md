---
description: >-
  Help for manually integrating Extraction models: API reference, test client,
  and cURL samples.
icon: file-export
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Extraction

{% include "../../../../.gitbook/includes/manual-integration-warning.md" %}

{% openapi-operation spec="mindee-api" path="/v2/products/extraction/enqueue" method="post" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="mindee-api" path="/v2/jobs/{job_id}" method="get" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="mindee-api" path="/v2/products/extraction/results/{inference_id}" method="get" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-operation %}

{% openapi-webhook spec="mindee-api" name="extraction-processed" method="post" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-webhook %}
