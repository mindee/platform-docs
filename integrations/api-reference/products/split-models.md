---
description: >-
  Help for manually integrating Split models: API reference, test client, and
  cURL samples.
icon: table-columns
---

# Split

{% include "../../../.gitbook/includes/manual-integration-warning.md" %}

{% openapi-operation spec="Mindee-V2-API" path="/v2/products/split/enqueue" method="post" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="Mindee-V2-API" path="/v2/jobs/{job_id}" method="get" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="Mindee-V2-API" path="/v2/products/split/results/{inference_id}" method="get" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-operation %}

{% openapi-webhook spec="Mindee-V2-API" name="split-utility-processed" method="post" %}
[OpenAPI Mindee-V2-API](https://api-v2.mindee.net/openapi.json)
{% endopenapi-webhook %}
