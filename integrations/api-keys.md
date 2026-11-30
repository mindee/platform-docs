---
description: Managing and using Mindee API keys.
icon: key
---

# Create & Manage API Keys

## Overview

API keys are secure credentials that allow your applications to interact with Mindee’s services.

Each key is associated to an organization: usage and billing are tracked accordingly.

{% hint style="danger" %}
**Never expose your API keys in a location that is publicly viewable!**

Anyone with the key will be able to make API requests impersonating your organization.
{% endhint %}

An organization can have multiple API keys.

Each API Key grants access to all models within the organization.

Not all [members](../account-management/organizations.md#member-roles) of the organization have access to API key management.

API Keys are **not** tokens, they:

* have an unlimited lifetime and must be manually revoked.
* do not follow RFC 6750 / OAuth / JWT.

## Access the API Key Dashboard <a href="#h_5e7b745363" id="h_5e7b745363"></a>

1. Log in to [https://app.mindee.com](https://app.mindee.com)
2. On the left-hand menu, click "<i class="fa-gear">:gear:</i> **Settings**"
3. In the Settings page, click on the "**API Keys**" tab.

Or, click this button:\
<a href="https://app.mindee.com/settings?tab=api-keys" class="button primary">Go to API Keys</a>

## API Key Creation

Creating an API key is required to access the Mindee API.

To create an API Key on the Mindee Platform:

1. Access the [API Keys Dashboard](api-keys.md#h_5e7b745363)
2. Click on the "**+ Create API Key**" button
3. Give a name to the key.\
   Keys could be named by environment, i.e. `dev`, `staging`, `prod`, \&c
4. Click "**Create API Key**", the key is now created.
5. The new key will be displayed, click **Copy**, and store the key somewhere safe.\
   ![Copy the API key](../.gitbook/assets/api-key-copy.png)

{% hint style="warning" %}
As a security precaution, you will **not** be able to retrieve the key after creation!
{% endhint %}

Your key is now ready for use.

## API Key Revocation/Deletion

A key can be revoked at any time by deleting it.

Once a key is deleted, it can never be recovered.

Any calls to Mindee made using a deleted key will be rejected, resulting in a HTTP 401 error code.

To delete a key on the Mindee Platform:

1. Access the [API Keys Dashboard](api-keys.md#h_5e7b745363)
2. A list of all current API Keys is shown.
3. Next to each key is a "<i class="fa-trash-can">:trash-can:</i> **Delete**" button, click it.
4. A confirmation dialog will appear.
5. Click "**Delete**" in the confirmation dialog, that key is now deleted.

## Using an API Key

When creating an API key, **make sure to copy the key and store it somewhere safe**.

You can then to use it when making API calls using:

* [Mindee SDKs](client-libraries-sdk/configure-the-client.md)
* [No-code platforms](../extraction-models/no-code-integration/)
* [Manual integrations](api-reference/)

## Best practices for API keys

1. Keeping API keys in environment variables is a good and safe practice.
2. Don’t store API keys directly in code, and **never** in front-end code.
3. Avoid exposing API keys on GitHub, on the client-side, or in any other location that is open to the public.
4. If there is any doubt that an API Key has leaked, delete it and replace it as soon as possible.
5.  Periodically change API keys, we recommend changing them every 3 months.

    To do so:

    1. Create a new API key;
    2. Update your application to use the new API key;
    3. Delete the old API key.
