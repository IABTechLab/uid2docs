---
title: Google Ad Manager Secure Signals integration
sidebar_label: GAM Secure Signals
pagination_label: Google Ad Manager Secure Signals integration
description: Covers integration steps for publishers using UID2 with the Google Ad ManagerSecure Signals feature.
hide_table_of_contents: false
displayed_sidebar: docs
---

import Link from '@docusaurus/Link';
import SnptIntegratingWithSSO from '../snippets/_snpt-integrating-with-sso.mdx';
import SnptPreparingEmailsAndPhoneNumbers from '../snippets/_snpt-preparing-emails-and-phone-numbers.mdx';
import SnptUidVerifyInspect from '../snippets/_snpt-uid-verify-inspect.mdx';

# Google Ad Manager Secure Signals integration guide

This guide covers integration steps for publishers using UID2 with the Google Ad Manager secure signals feature (previously known as Encrypted Signals for Publishers, ESP).

:::note
To use the UID2 Google Ad Manager secure signals integration, if you are using an SDK you must have your UID2 integration already set up. This does not apply if you are using server-side integration. For a summary of all the integration options available, see [Integration guides: Summary](summary-guides.md).
:::

## Overview

Google secure signals is a way for publishers to pass "encrypted" user IDs to bidders that are approved by Google, via [Google Ad Manager](https://admanager.google.com/home/) and the [Google Ad Manager Ad Exchange (AdX)](https://support.google.com/admanager/answer/6321605?hl=en). The framework is an optional part of the <a href="https://developers.google.com/publisher-tag/guides/get-started">Google Publisher Tag (GPT)</a> library commonly used by publishers.

With this framework, the following steps occur:

1. Publishers push user ID signals (advertising tokens) to the secure signals feature.
2. The secure signals feature caches them on the client side and then transparently passes them to Google Ad Manager.
3. Google Ad Manager uses the UID2 tokens to make bid requests, forwarding the tokens to approved bidders within Google AdX based on the publisher's preferences.

## Complete UID2 account setup and configure account

To integrate with UID2, you'll need to have a UID2 account. If you haven't yet created an account, first follow the steps described on the [Account setup](../getting-started/gs-account-setup.md) page.

When initial account setup is complete, you'll receive instructions and a link to access the [UID2 Portal](../portal/portal-overview.md), where you can create your [credentials](../getting-started/gs-credentials.md) for the production environment and configure additional values, if needed. For details, see [Getting started with the UID2 Portal](../portal/portal-getting-started.md).

The specific values you set up will depend on which of the [publisher integration options](#publisher-integration-options) you choose:

- For a client-server or server-side implementation, you'll need to set up these values, in the UID2 Portal on the [API keys](../portal/api-keys.md) page:
  - <Link href="../ref-info/glossary-uid#gl-api-key">API key</Link>, also called a client key
  - <Link href="../ref-info/glossary-uid#gl-client-secret">Client secret</Link>, a value known only to the participant and the UID2 service

    :::important
    It's very important that you keep these values secure. For details, see [Security of API key and client secret](../getting-started/gs-credentials.md#security-of-api-key-and-client-secret).
    :::
- For a client-side implementation, you'll need to set up these values, in the UID2 Portal on the [Client-side integration](../portal/client-side-integration.md) page:
  - Subscription ID and Public Key: See [Adding and managing key pairs](../portal/client-side-integration.md#adding-and-managing-key-pairs)
  - A list of **domain names** for any sites on which you'll be using this SDK: See [Adding and managing root-level domains](../portal/client-side-integration.md#adding-and-managing-root-level-domains)
  - Mobile App IDs (any that apply): See [Adding and managing mobile app IDs](../portal/client-side-integration.md#adding-and-managing-mobile-app-ids)

## Allow Secure Signals sharing

For your Google Ad Manager account to be eligible to receive encrypted UID2 tokens, you must make sure that encrypted signals are properly shared with third-party bidders on your Google Ad Manager account.

For details, see [Share encrypted signals with bidders](https://support.google.com/admanager/answer/10488752) in the Google documentation, and then follow the steps in [Use a third-party signal provider](https://developers.google.com/interactive-media-ads/docs/sdks/html5/client-side/securesignals) to switch on UID2 as your signal provider.

:::important
When you're following the steps, in [Select allowed secure signals](https://support.google.com/admanager/answer/10488752#select-signals), under **Web Signal Deploy Option**, choose one of the following:

- **Publisher deploy**: You add the UID2 secure signals script to your site. See [Load the UID2 secure signals script](#load-the-uid2-secure-signals-script).
- **Prebid User ID Module**: Prebid.js sends the signals. See [Optional: Enable Secure Signals in Prebid.js](#optional-enable-secure-signals-in-prebidjs).
:::

### Load the UID2 secure signals script

If you chose **Publisher deploy**, add the following script to each page where you want to send UID2s to Google:

```html
<script src="https://cdn.prod.uidapi.com/uid2SecureSignal.js"></script>
```

For testing in the integration environment, use `https://cdn.integ.uidapi.com/uid2SecureSignal.js` instead.

The script gets the advertising token in one of two ways, depending on your [publisher integration option](#publisher-integration-options):

- **SDK for JavaScript (client-side or client-server)**: Add the script to a page that uses the SDK. The script gets the token from the SDK when an identity is available.
- **Server-side**: Define the `window.getUid2AdvertisingToken` function before the script loads. See [Server-side integration](#server-side-integration).

For details about loading secure signals scripts, see [Secure signals](https://developers.google.com/interactive-media-ads/docs/sdks/html5/client-side/secure-signals) in the Google documentation.

### Optional: Enable Secure Signals in Prebid.js

If you want to use Secure Signals with Prebid.js, you must complete both these additional steps so that your UID2s are correctly processed:

1. In Google Ad Manager, when you're making sure that encrypted signals are properly shared with third-party bidders: Choose the **Prebid User ID Module**, and then also choose **Use your Prebid configuration to automatically configure your Secure signals settings**. Before saving your configuration, double-check that you've selected the correct option.

1. In your Prebid.js setup: update the `encryptedSignalSources` section in your Prebid configuration, as shown in the following code:

   ```
   "encryptedSignalSources": {
     "sources":[
       {
         "source":[
           "uidapi.com"
         ],
         "encrypt":false
       }
     ]
   }
   ```

   For details, see [ESP Configurations](https://docs.prebid.org/dev-docs/modules/userId.html#esp-configurations) in the Prebid documentation.

A sample implementation for Prebid.js with Secure Signals is also available. For details, see [Sample implementations](#sample-implementations).

## Integrating with single sign-on (SSO)

<SnptIntegratingWithSSO />

## Inspecting with UID Verify Chrome extension

<SnptUidVerifyInspect />

## Preparing DII for processing

<SnptPreparingEmailsAndPhoneNumbers />

## Publisher integration

When an encrypted signal is cached, the secure signals feature does not execute the handler to generate a new signal. Because of this, it is necessary to clear the cache before and after data capture.

Since the secure signals feature does not provide a way to delete or invalidate a specific ID, publishers must call the `window.googletag.secureSignalProviders.clearAllCache()` function to clear all shared encrypted signals as part of their data capture workflows.

The following is an example of calling the `window.googletag.secureSignalProviders.clearAllCache()` function:

```
window.googletag = window.googletag || { cmd: [] };
window.googletag.cmd.push(function () {
  window.googletag.secureSignalProviders =
    window.googletag.secureSignalProviders || [];
  window.googletag.secureSignalProviders.clearAllCache();
});
```

## Publisher integration options

There are three integration options for Google Secure Signals publisher integration with UID2:
- [Server-side integration](#server-side-integration)
- [SDK for JavaScript client-server integration](#sdk-for-javascript-client-server-integration)
- [SDK for JavaScript client-side integration](#sdk-for-javascript-client-side-integration)

### Server-side integration

So that it can share encrypted signals, the UID2 secure signals script must be able to make an asynchronous call to the `window.getUid2AdvertisingToken` function and, in response, receive `advertising_token` as a string. Define this function before you [load the script](#load-the-uid2-secure-signals-script); if the function doesn't exist when the script loads, the script doesn't send a token.

It's important to make sure that the identity token is fresh. For a server-side integration, we recommend making a call to the [POST&nbsp;/token/refresh](../endpoints/post-token-refresh.md) endpoint to get a fresh [advertising token](../endpoints/post-token-refresh.md#decrypted-json-response-format) from the JSON response.

The following code is an example of how you could do this.

```
window.getUid2AdvertisingToken = async () => {
  // Make a call to get a fresh identity token which could last for at least 12 hours.
  const identity = await getFreshIdentity()
  return JSON.parse(decodeURIComponent(identity)).advertising_token
}
```

For details, see [Publisher integration guide, server-side](integration-publisher-server-side.md).

A sample implementation is also available for server-side integration. See [Sample implementations](#sample-implementations).

### SDK for JavaScript client-server integration

If you're using the SDK for JavaScript version 3.0.0 or later, the UID2 secure signals script uses the `getAdvertisingTokenAsync` function provided in the SDK to get the fresh advertising token, and then pushes the token to Google Ad Manager.

This script is hosted on CDN. With **Publisher deploy**, you must [add it to your page](#load-the-uid2-secure-signals-script).

For details, see [Client-server integration guide for JavaScript](integration-javascript-client-server.md).

A sample implementation is also available for integration using the SDK for JavaScript. See [Sample implementations](#sample-implementations).

### SDK for JavaScript client-side integration

If you're using the SDK for JavaScript version 3.0.0 or later, the UID2 secure signals script uses the `getAdvertisingTokenAsync` function provided in the SDK to get the fresh advertising token, and then pushes the token to Google Ad Manager.

This script is hosted on CDN. With **Publisher deploy**, you must [add it to your page](#load-the-uid2-secure-signals-script).

For details, see [Client-side integration guide for JavaScript](integration-javascript-client-side.md).

<!--  A sample implementation is also available for integration using the SDK for JavaScript. See [Sample implementations](#sample-implementations). [sample integration to come Jan 2025-->

## Sample implementations

The following sample implementations are available to illustrate how to integrate with the Google Ad Manager secure signals feature:

- Client-side integration example using the UID2 JavaScript SDK with Google Secure Signals:
  - Site: [Client-Side UID2 Integration with Google Secure Signals](https://secure-signals-client-side.samples.uidapi.com/)
  - Code: [uid2-examples/web-integrations/google-secure-signals/client-side](https://github.com/IABTechLab/uid2-examples/tree/main/web-integrations/google-secure-signals/client-side)
- Client-server integration example using the UID2 JavaScript SDK with Google Secure Signals:
  - Site: [Client-Server UID2 SDK Integration Example with Google Secure Signals](https://secure-signals-client-server.samples.uidapi.com/)
  - Code: [uid2-examples/web-integrations/google-secure-signals/client-server](https://github.com/IABTechLab/uid2-examples/tree/main/web-integrations/google-secure-signals/client-server)
- Server-side integration example using the UID2 JavaScript SDK with Google Secure Signals:
  - Site: [Server-Side UID2 Integration with Google Secure Signals](https://secure-signals-server-side.samples.uidapi.com/)
  - Code: [uid2-examples/web-integrations/google-secure-signals/server-side](https://github.com/IABTechLab/uid2-examples/tree/main/web-integrations/google-secure-signals/server-side)
- Client-side integration example using React, the UID2 JavaScript SDK, and Google Secure Signals:
  - Site: [React Client-Side UID2 Integration with Google Secure Signals](https://secure-signals-react.samples.uidapi.com/)
  - Code: [uid2-examples/web-integrations/google-secure-signals/react-client-side](https://github.com/IABTechLab/uid2-examples/tree/main/web-integrations/google-secure-signals/react-client-side)
- Client-side integration example using Prebid.js with Google Secure Signals:
  - Site: [Client-Side UID2 Integration with Prebid.js (with Google Secure Signals)](https://prebid-secure-signals.samples.uidapi.com/)
  - Code: [uid2-examples/web-integrations/prebid-secure-signals](https://github.com/IABTechLab/uid2-examples/tree/main/web-integrations/prebid-secure-signals)

Each sample implementation has its own instructions.

## Troubleshooting

Here is some troubleshooting information that might help you in working with Google secure signals for your UID2 integration:

- [I enabled Secure Signals within Google Ad Manager, but UID2s are not being passed through Google](#i-enabled-secure-signals-within-google-ad-manager-but-uid2s-are-not-being-passed-through-google)

#### I enabled Secure Signals within Google Ad Manager, but UID2s are not being passed through Google

In some cases, after choosing Secure Signals within Google Ad Manager, successful UID2s were not being passed through Google because the participant had an incorrect **Web Signal Deploy Option** configuration.

If your UID2s are not being passed through Google, check the **Web Signal Deploy Option** selected for UID2 in Google Ad Manager, and make sure your site matches it:

- **Publisher deploy**: Your page must [load the UID2 secure signals script](#load-the-uid2-secure-signals-script).
- **Prebid User ID Module**: Your Prebid.js configuration must include the settings in [Optional: Enable Secure Signals in Prebid.js](#optional-enable-secure-signals-in-prebidjs).

For details, see the **Important** note in [Allow Secure Signals sharing](#allow-secure-signals-sharing).
