---
title: Advertiser/data provider integration to HTTP endpoints
sidebar_label: HTTP endpoints
description: ユーザーデータを収集し、他の参加者にプッシュする組織向けのインテグレーション。SDK や Snowflake ではなく、HTTP エンドポイントへのコーディングを行います。
hide_table_of_contents: false
displayed_sidebar: sidebarAdvertisers
---

import Link from '@docusaurus/Link';
import SnptPreparingEmailsAndPhoneNumbers from '../snippets/_snpt-preparing-emails-and-phone-numbers.mdx';

# Advertiser/data provider integration to HTTP endpoints

このガイドでは、広告主やデータプロバイダーが UID2 HTTP エンドポイントを呼び出すコードを記述して、SDK、Snowflake、Databricks、または AWS Entity Resolution などの他の実装オプションを使用するのではなく、UID2 とインテグレーションする手順について説明します。

:::tip
広告主及びデータプロバイダー向けのインテグレーションオプションと手順の概要は、[Advertiser/data provider integration overview](integration-advertiser-dataprovider-overview.md) を参照してください。
:::

## Complete UID2 account setup and configure account

UID2 とインテグレーションするには、UID2 アカウントが必要です。まだアカウントを作成していない場合は、まず [Account setup](../getting-started/gs-account-setup.md) ページに記載されている手順に従ってください。

初期アカウント設定が完了すると、[UID2 Portal](../portal/portal-overview.md) にアクセスするための指示とリンクが送信されます。ここで、[credentials](../getting-started/gs-credentials.md) を作成し、必要に応じて追加の値を構成できます。詳細は、[Getting started with the UID2 Portal](../portal/portal-getting-started.md) を参照してください。

UID2 Portal の [API keys](../portal/api-keys.md) ページで、次の値を設定する必要があります:

- <Link href="../ref-info/glossary-uid#gl-api-key">API Key</Link> (Client Key とも呼ばれます)
- <Link href="../ref-info/glossary-uid#gl-client-secret">Client Secret</Link> (参加者と UID2 Service のみが知る値です)

:::important
これらの値を安全に保管することが非常に重要です。詳細は、[Security of API key and client secret](../getting-started/gs-credentials.md#security-of-api-key-and-client-secret) を参照してください。
:::

## Preparing DII for processing

<SnptPreparingEmailsAndPhoneNumbers />

## High-level steps

UID2 とインテグレーションするための広告主やデータプロバイダー向けの手順は、以下のとおりです:

1. [Generate raw UID2s from DII](#1-generate-raw-uid2s-from-dii)

2. [Store raw UID2s and refresh timestamps](#2-store-raw-uid2s-and-refresh-timestamps)

3. [Manipulate or combine raw UID2s](#3-manipulate-or-combine-raw-uid2s)

4. [Send stored raw UID2s to DSPs to create audiences or conversions](#4-send-stored-raw-uid2s-to-dsps-to-create-audiences-or-conversions)

5. [Monitor for raw UID2 refresh](#5-monitor-for-raw-uid2-refresh)

6. [Monitor for opt-out status](#6-monitor-for-opt-out-status)

## Integration diagram

次の図は、オーディエンスの構築とターゲティングのために、DII を raw UID2 にマッピングするためにデータ収集者が行わなければならない手順です。

DII は、ユーザーの正規化されたメールアドレスまたは電話番号、または正規化および SHA-256 ハッシュ化されたメールアドレスまたは電話番号を指します。

![Advertiser flow](images/advertiser-flow-endpoints-mermaid-v3.png)

<!-- diagram source: resource/advertiser-flow-endpoints-v3-mermaid.mermaid -->

### 1: Generate raw UID2s from DII

| Step | Endpoint | Description |
| --- | --- | --- |
| 1-a | [POST&nbsp;/v3/identity/map](../endpoints/post-identity-map.md) request | DII を含むリクエストを Identity Map エンドポイントに送信します。 |
| 1-b | [POST&nbsp;/v3/identity/map](../endpoints/post-identity-map.md) response | レスポンスで返される raw UID2 (`u` フィールド) は、関連する DSP でオーディエンスをターゲティングするために使用できます。<br/>レスポンスは、ユーザーの raw UID2 (`u`)、リフレッシュタイムスタンプ (`r`)、およびオプションで、現在の UID2 が過去 90 日以内にローテーションされた場合の以前の raw UID2 (`p`) を返します。リフレッシュタイムスタンプを使用して、UID2 を更新するタイミングを判断します。詳細は、[5: Monitor for raw UID2 refresh](#5-monitor-for-raw-uid2-refresh) を参照してください。 |

### 2: Store raw UID2s and refresh timestamps

Step 1、[Generate raw UID2s from DII](#1-generate-raw-uid2s-from-dii) のレスポンスには、マッピング情報が含まれています。以下の情報を保存することを推奨します:

- DII と raw UID2 (`u` フィールド) のマッピングをキャッシュします。
- raw UID2 がいつリフレッシュされるかを知るために、リフレッシュタイムスタンプ (`r` フィールド) を保存します。
- 過去 90 日以内にローテーションされた場合の以前の raw UID2 (`p` フィールド) をオプションで保存します。

### 3: Manipulate or combine raw UID2s

Step 1 で受け取った UID2 を使用します。例えば、以下のような操作を行うことができます:

- いくつかの操作を行います:たとえば、DII から生成した raw UID2 と、広告主やデータプロバイダーなどの別の参加者から受け取った raw UID2 を結合します。
- 新しい raw UID2 を既存のオーディエンスに追加します。

### 4: Send stored raw UID2s to DSPs to create audiences or conversions

raw UID2 は、以下のような目的で使用できます:

   - 保存されている raw UID2 を DSP に送信して、オーディエンスやコンバージョンを作成します。
   - 測定（アトリビューション）のために raw UID2 を使用します。

例えば、Step 1-b で返された (<Link href="../ref-info/glossary-uid#gl-raw-uid2">raw UID2</Link>) (`u` フィールド) を DSP に送信して、オーディエンスを構築することができます。各 DSP には、オーディエンスを構築するための独自のインテグレーションプロセスがあります。DSP が提供するインテグレーションガイダンスに従って、raw UID2 を送信してオーディエンスを構築してください。

API またはピクセルを介してコンバージョン情報を送信し、測定（アトリビューション）やリターゲティングに使用することもできます。

### 5: Monitor for raw UID2 refresh

raw UID2 は、特定の時点でのユーザーの識別子です。特定のユーザーの raw UID2 は、UID2 リフレッシュプロセスの一環として、およそ 1 年に 1 回変更されます。

v3 Identity Map API のレスポンスには、各 raw UID2 がいつリフレッシュされるかを示すリフレッシュタイムスタンプ (`r` フィールド) が含まれています。このタイムスタンプを使用して、保存されたデータの raw UID2 を再生成するタイミングを判断します。このタイムスタンプ以降に raw UID2 がリフレッシュされることは保証されています。

raw UID2 は、更新タイムスタンプ以降の時間には変更されません。更新タイムスタンプ以降、DII を再マッピングすると、新しい更新タイムスタンプが返されます。しかし、raw UID2 は変更される可能性もあります。複数の更新間隔で raw UID2 が変更されない可能性もあります。

リフレッシュの機会を毎日確認することを推奨します。以下の表は、raw UID2 のリフレッシュを監視する手順を示しています。

| Step | Action | Description |
| :--- | :--- | :--- |
| 5-a | ローカルでのタイムスタンプチェック | 現在の時刻と、以前に [POST&nbsp;/v3/identity/map](../endpoints/post-identity-map.md) レスポンスから保存したリフレッシュタイムスタンプ (`r` フィールド) を比較します。 |
| 5-b | [POST&nbsp;/v3/identity/map](../endpoints/post-identity-map.md) | 現在の時刻がリフレッシュタイムスタンプ以降である場合、同じ DII で Identity Map エンドポイントを再度呼び出して raw UID2 を再生成します。 |
| 5-c | ローカルストレージの更新 | レスポンスから返された新しい raw UID2 (`u` フィールド)、リフレッシュタイムスタンプ (`r` フィールド)、およびオプションで前の UID2 (`p` フィールド) を保存します。 |

#### Determine whether to refresh a raw UID2

raw UID2 をリフレッシュする必要があるかを判断するには、以下の手順に従います:

1.  現在の時刻と、[POST&nbsp;/v3/identity/map](../endpoints/post-identity-map.md) のレスポンスから保存したリフレッシュタイムスタンプ（`r` フィールド）を比較します。

2. 現在の時刻がリフレッシュタイムスタンプ以降である場合、同じ DII で [POST&nbsp;/v3/identity/map](../endpoints/post-identity-map.md) を再度呼び出して raw UID2 を再生成します。

このアプローチにより、raw UID2 が最新の状態で、オーディエンスターゲティングや測定に有効であることが保証されます。

### 6: Monitor for opt-out status

ユーザーのオプトアウトステータスを受け入れることは重要です。定期的にオプトアウトステータスを監視し、最近オプトアウトしたユーザーの raw UID2 を引き続き使用しないようにすることが重要です。

UID2 <Link href="../ref-info/glossary-uid#gl-operator-service">Operator Service</Link> を使用して、最新のオプトアウト情報を取得する方法は 2 つあります:

- [POST&nbsp;/v3/identity/map](../endpoints/post-identity-map.md) エンドポイントを呼び出してオプトアウトを確認します。DII がオプトアウトされている場合、raw UID2 は生成されません。

- [POST&nbsp;/optout/status](../endpoints/post-optout-status.md) エンドポイントを使用して raw UID2 のオプトアウトステータスを確認します。

UID2 のオプトアウト手順の詳細と、ユーザーがどのようにオプトアウトできるかは、[User opt-out](../getting-started/gs-opt-out.md) を参照してください。
