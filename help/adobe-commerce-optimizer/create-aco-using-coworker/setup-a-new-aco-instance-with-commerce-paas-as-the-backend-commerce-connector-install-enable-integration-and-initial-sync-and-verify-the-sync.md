---
title: Commerce Optimizer コネクタをインストールし、同期を確認する
description: Adobe CX Enterprise Coworkerを使用して、Commerce PaaSにCommerce Optimizer コネクタをインストールし、統合を有効にして、最初のカタログ同期を検証します。
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
source-git-commit: 784cb93358e13c078cb3b29ebcf723c2cc0e10d6
workflow-type: tm+mt
source-wordcount: '229'
ht-degree: 0%
---
# Commerce Optimizer コネクタをインストールし、同期を確認する

Adobe CX Enterprise Coworkerが、Adobe Commerce on cloud infrastructure （PaaS）へのAdobe Commerce Optimizer コネクタのインストール、統合の有効化、最初のカタログ同期の検証をサポートする方法について説明します。 このセッションは、接続の詳細とAPI資格情報を収集した後、シリーズを続行します。

## この動画は誰のためのものでしょうか？

* Adobe Commerce管理者
* Commerce バックエンドと共同作業者が支援するCommerce Optimizer統合を設定するユーザー

## ビデオコンテンツ

* VS CodeでCoworkerのComposer コマンドとCopilotを使用して、コネクタをインストールし、ローカルの変更を検証し、Commerce Cloud環境にデプロイします。
* 組織ID、テナント ID、クライアント ID、および接続のために収集されたクライアント シークレットを使用して、`bin/magento aco:config:init`との統合を有効にします。 テナント IDは、Commerce Optimizer インスタンス IDです。
* Commerce管理者の&#x200B;**システム/データ転送/データフィードの同期ステータス**&#x200B;とCommerce Optimizerの&#x200B;**データシンク**&#x200B;で初期同期を確認します。

API資格情報、特にクライアントの秘密鍵を保持します。 このコネクターのチュートリアルは、Adobe Commerce cloudまたはセルフホストのCommerce バックエンドに適用されます。別のコマースバックエンドを使用する場合はスキップしてください。

コネクタがインストールされ、カタログの同期が検証されたら、Coworkerに戻って実装の次の手順を行います。

>[!VIDEO](https://video.tv.adobe.com/v/3510540?captions=jpn&learn=on)
