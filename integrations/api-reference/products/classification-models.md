---
description: >-
  Help for manually integrating Classification models: API reference, test
  client, and cURL samples.
icon: tags
---

# Classification

{% include "../../../.gitbook/includes/manual-integration-warning.md" %}

{% openapi-operation spec="Mindee-V2-API" path="/v2/products/classification/enqueue" method="post" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="Mindee-V2-API" path="/v2/jobs/{job_id}" method="get" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-operation %}

{% openapi-webhook spec="Mindee-V2-API" name="classification-utility-processed" method="post" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-webhook %}
