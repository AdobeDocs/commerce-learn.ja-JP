---
title: バナーを編集
description: 特定のエディションに適用する機能やページに注意するために、ビジュアル要素を再利用
source-git-commit: 180bfd303df77d95c88fa518253ddff6a67c76d4
workflow-type: tm+mt
source-wordcount: '199'
ht-degree: 0%
---
# バナーを編集

## EEのみの機能 {#ee-feature}

<table style="border:1px solid red">
<tr><td><img alt="Adobe Commerceの機能" src="../assets/adobe-logo.svg" width="20" height="20" /> Adobe Commerceの排他的機能のみ（<a href="https://experienceleague.adobe.com/docs/commerce-admin/user-guides/home.html?lang=ja#product-editions">詳細情報</a>）</td></tr>
</table>

## B2Bのみの機能 {#b2b-feature}

<table style="border:1px solid green">
<tr><td><img alt="Adobe Commerceの機能" src="../assets/b2b.svg" width="20" height="20" /> Adobe Commerce</a>の<a href="https://experienceleague.adobe.com/docs/commerce-admin/b2b/guide-overview.html?lang=ja">B2Bでのみ使用できる排他的機能</td></tr>
</table>

## 400問題 {#avoid-400-error}

>[!CAUTION]
>
>API呼び出しを実行する場合は、何らかのsearchCriteriaが使用されていることを確認します。 ページネーションの利用も検討してください。 Adobe Commerceの結果が大きすぎると、Adobe Developer App Builderの容量が満たされ、ファイルが予期しない終了する可能性があります。 結果は、400 エラーとして応答の結果が正しくありません。\
> 例えば、現在のすべての商品をAdobe Commerceからリクエストする必要があるとします。 結果のURLは`{{base_url}}rest/V1/products?searchCriteria=all`に似ています。 返されるカタログのサイズによっては、jsonが大きすぎてApp Builderが使用できない場合があります。 代わりに、ページネーションを使用し、`Response is not valid 'message/http'.`を避けるために、いくつかのリクエストを行います

## PaaSおよびCommerce Cloudのみ {#only-for-on-prem-commerce-cloud}


**この情報は次に適用されます：**

| オンプレミス | Adobe Commerce Cloud | Adobe Commerce as a Cloud Service | Adobe Commerce Optimizer |
| --- | --- | --- | --- |
| はい | はい | いいえ | いいえ |
