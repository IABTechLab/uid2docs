---
title: Databricks integration
sidebar_label: Databricks
pagination_label: Databricks integration
description: Information about integrating with UID2 through Databricks. 
hide_table_of_contents: false
displayed_sidebar: docs
---

import Link from '@docusaurus/Link';
import SnptPreparingEmailsAndPhoneNumbers from '../snippets/_snpt-preparing-emails-and-phone-numbers.mdx';

# Databricks Clean Rooms integration guide

This guide is for advertisers and data providers who want to convert their user data to raw UID2s in a Databricks environment.

## Integration overview

This solution enables you to securely share consumer identifier data without exposing sensitive <Link href="../ref-info/glossary-uid#gl-dii">directly identifying information (DII)</Link>, by processing your data in an instance of the [Databricks Clean Rooms](https://docs.databricks.com/aws/en/clean-rooms/) feature. This feature provides a secure and privacy-protecting environment for working on sensitive data.

When you've set up the Databricks Clean Rooms environment, you establish a trust relationship with the UID2 service and allow the service to convert your data, which you share in the clean room, to raw UID2s. 

<!-- 
## Databricks partner network listing

[**GWH__EE or MC for listing update when available. https://www.databricks.com/company/partners/technology?**] 
-->

:::note
**Sending audience data to The Trade Desk?** If you onboard data, including first-party, third-party, offline conversions, or optouts from Python or Databricks, the `ttd-data` and `ttd-databricks` SDKs can convert emails and phone numbers to UID2s and send them to The Trade Desk in one call. You can use the UID2 public operator or your own private operator. For details, see [UID2 support in the Data API SDK](https://open.thetradedesk.com/advertiser/docsApp/GuidesAdvertiser/data/doc/DataAPISDK).
:::

## Functionality

The following table summarizes the functionality available with the UID2 Databricks integration.

| Encrypt raw UID2 to UID2 token for sharing | Decrypt UID2 token to raw UID2 | Generate UID2 token from DII | Refresh UID2 token | Map DII to raw UID2s |
| :--- | :--- | :--- | :--- | :--- |
| &#8212; | &#8212; | &#8212; | &#8212; | &#9989; |

## Key benefits

Here are some key benefits of integrating with Databricks for your UID2 processing:

- Native support for managing UID2 workflows within a Databricks data clean room.
- Secure identity interoperability between partner datasets.
- Direct lineage and observability for all UID2-related transformations and joins, for auditing and traceability.
- Streamlined integration between UID2 identifiers and The Trade Desk activation ecosystem.
- Self-service support for marketers and advertisers through Databricks.

## Preparing DII for processing

<SnptPreparingEmailsAndPhoneNumbers />

## Integration steps

To set up the Databricks integration and process your data, follow these steps:

1. [Create a clean room for UID2 collaboration](#create-a-clean-room-for-uid2-collaboration).
1. [Send your Databricks sharing identifier to your UID2 contact](#send-sharing-identifier-to-uid2-contact).
1. [Add data to the clean room](#add-data-to-the-clean-room).
1. [Map DII](#map-dii) by running the clean room notebook.

### Create a clean room for UID2 collaboration

Create a clean room in Databricks Clean Rooms. A clean room is a secure environment where you collaborate with UID2 to process your data.

Follow the steps in [Create clean rooms](https://docs.databricks.com/aws/en/clean-rooms/create-clean-room) in the Databricks documentation. Use the correct sharing identifier based on the [UID2 environment](../getting-started/gs-environments) you want to connect to: see [UID2 sharing identifiers](#uid2-sharing-identifiers).

:::important
Create the clean room from a Databricks workspace that has no compliance security profile (CSP). A clean room created from a workspace with a CSP might not work with this integration.
:::

You can't change a clean room's collaborators after you create it. The clean room must use the alias `creator` for your collaborator and the alias `collaborator` for the UID2 collaborator. These are the default values. If the method you use to create the clean room lets you set aliases, make sure you set them to these values.

### Send sharing identifier to UID2 contact

Before you can use the clean room notebook, you'll need to send your Databricks sharing identifier to your UID2 contact.

The sharing identifier is a string in this format: `<cloud>:<region>:<uuid>`.

Follow these steps:

1. Find the sharing identifier for the Unity Catalog metastore that is attached to the Databricks workspace where you’ll work with the clean room.

   For information on how to find this value, see [Finding a sharing identifier](#finding-a-sharing-identifier).
1. Send the sharing identifier to your UID2 contact.

### Add data to the clean room

Add one or more tables or views to the clean room. You can use any names for the schema, tables, and views. Tables and views must follow the schema detailed in [Input table](#input-table ).

### Map DII

Run the `identity_map_v3` Databricks Clean Rooms [notebook](https://docs.databricks.com/aws/en/notebooks/) to map email addresses, phone numbers, or their respective hashes to raw UID2s.

A successful notebook run results in raw UID2s populated in the output table. For details, see [Output table](#output-table).

## Running the clean rooms notebook

This section provides details to help you use your Databricks Clean Rooms environment to process your DII into raw UID2s, including the following:

- [Notebook parameters](#notebook-parameters)
- [Input table](#input-table)
- [DII format and normalization](#dii-format-and-normalization)
- [Output table](#output-table)
- [Output table schema](#output-table-schema)

### Notebook parameters

You can use the `identity_map_v3` notebook to map DII in any table or view that you've added to the `creator` catalog of the clean room.

The notebook has two parameters, `input_schema` and `input_table`. Together, these two parameters identify the table or view in the clean room that contains the DII to be mapped.

For example, to map DII in the clean room table named `creator.default.emails`, set `input_schema` to `default` and `input_table` to `emails`.

| Parameter name | Description |
| :--- | :--- |
| `input_schema` | The schema containing the table or view. |
| `input_table` | The name you specify for the table or view containing the DII to be mapped. |

### Input table

The input table or view must have the two columns shown in the following table. The table or view can have additional columns, but the notebook doesn't use any additional columns, only these two.

| Column name | Data type | Description |
| :--- | :--- | :--- |
| `INPUT` | string | The DII to map. |
| `INPUT_TYPE` | string | The type of DII to map. Allowed values: `email`, `email_hash`, `phone`, and `phone_hash`. |

### DII format and normalization

The normalization requirements depend on the type of DII you're processing, as follows:

- **Email address**: The notebook automatically normalizes the data using the UID2 [Email address normalization](../getting-started/gs-normalization-encoding#email-address-normalization) rules.
- **Phone number**: You must normalize the phone number before mapping it with the notebook, using the UID2 [Phone number normalization](../getting-started/gs-normalization-encoding#phone-number-normalization) rules.

### Output table

If the clean room has an output catalog, the mapped DII is written to a table in the output catalog. Output tables are stored for 30 days.

For details, see [Overview of output tables](https://docs.databricks.com/aws/en/clean-rooms/output-tables#overview-of-output-tables) in the Databricks documentation.

### Output table schema

The following table provides information about the structure of the output data, including field names and values.

| Column name | Data type | Description |
| :--- | :--- | :--- |
| `INPUT` | string | The original DII, copied from the `INPUT` column of the input table or view. |
| `INPUT_TYPE` | string | The type of DII, copied from the `INPUT_TYPE` column of the input table or view. |
| `UID` | string | The value is one of the following:<ul><li>**DII was successfully mapped**: The UID2 associated with the DII.</li><li>**Otherwise**: `NULL`.</li></ul> |
| `PREV_UID` | string | The value is one of the following:<ul><li>**DII was successfully mapped and the current raw UID2 was rotated in the last 90 days**: the previous raw UID2.</li><li>**Otherwise**: `NULL`.</li></ul> |
| `REFRESH_FROM` | timestamp | The value is one of the following:<ul><li>**DII was successfully mapped**: The timestamp indicating when this UID2 should be refreshed.</li><li>**Otherwise**: `NULL`.</li></ul> |
| `UNMAPPED` | string | The value is one of the following:<ul><li>**DII was successfully mapped**: `NULL`.</li><li>**Otherwise**: The reason why the identifier was not mapped: `OPTOUT`, `INVALID IDENTIFIER`, or `INVALID INPUT TYPE`.<br/>For details, see [Values for the UNMAPPED column](#values-for-the-unmapped-column).</li></ul> |

:::note
The raw UID2 does not change before the refresh timestamp. After the refresh timestamp, remapping the DII returns a new refresh timestamp, but the raw UID2 might or might not change. It is possible for the raw UID2 to remain unchanged for multiple refresh intervals.
:::

#### Values for the UNMAPPED column

The following table shows possible values for the `UNMAPPED` column in the output table schema.

| Value | Meaning |
| :--- | :--- |
| `NULL` | The DII was successfully mapped. |
| `OPTOUT` | The user has opted out. |
| `INVALID IDENTIFIER` | The email address or phone number is invalid. |
| `INVALID INPUT TYPE` | The value of `INPUT_TYPE` is invalid. Valid values for `INPUT_TYPE` are: `email`, `email_hash`, `phone`, `phone_hash`. |

## Testing in the integ environment

If you'd like to test the Databricks Clean Rooms implementation before signing a UID2 POC, you can ask your UID2 contact for access in the integ (integration) environment. This environment is for testing only, and has no production data.

In the request, include your sharing identifier.

While you're waiting to hear back, you can complete the following actions:
- Create the clean room, using the UID2 sharing identifier for the integration environment.
- Put your assets into the clean room.

For details, see [Integration steps](#integration-steps).

When your access is ready, your UID2 contact notifies you.

## Reference

This section includes the following reference information:

- [UID2 sharing identifiers](#uid2-sharing-identifiers)
- [Finding a sharing identifier](#finding-a-sharing-identifier)

### UID2 sharing identifiers

UID2 sharing identifiers can change. Before creating a new clean room, check this section to make sure you have the latest sharing identifier.

| Environment | UID2 sharing identifier |
| :--- | :--- |
| Production | `aws:us-east-2:21149de7-a9e9-4463-b4e0-066f4b033e5d:673872910525611:010d98a6-8cf2-4011-8bf7-ca45940bc329` |
| Integration | `aws:us-east-2:4651b4ea-b29c-42ec-aecb-2377de70bbd4:2366823546528067:c15e03bf-a348-4189-92e5-68b9a7fb4018` |

### Finding a sharing identifier

To find the sharing identifier for your UID2 contact, follow these steps:

In your Databricks workspace, in the Catalog Explorer, click **Catalog**.

At the top, click the gear icon and select **Delta Sharing**.

On the **Shared with me** tab, in the upper right, click your Databricks sharing organization and then select **Copy sharing identifier**.

For details, see [Request the recipient's sharing identifier](https://docs.databricks.com/aws/en/delta-sharing/create-recipient#step-1-request-the-recipients-sharing-identifier) in the Databricks documentation.
