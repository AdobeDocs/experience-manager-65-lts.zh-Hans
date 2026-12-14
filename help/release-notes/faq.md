---
title: 常见问题解答（FAQ）
description: 有关 AEM 6.5 LTS 的常见问题解答。
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
exl-id: d18c9dc3-fdcc-4558-b9b6-ecf1ce61048a
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 82ce00b2fc8e8cb0acef68aa1485e91e2936f018
workflow-type: tm+mt
source-wordcount: '547'
ht-degree: 60%
---
# AEM 6.5 LTS 常见问题解答（FAQ） {#faq}

本页旨在解答有关 AEM 6.5 LTS 的一些常见问题。

## AEM 6.5 LTS版本的用途是什么？

Adobe致力于维护其提供的应用程序的安全性和稳定性。 AEM 6.5长期支持(LTS)为AEM 6.5的未来更新奠定了基础。 特别要注意的是， AEM 6.5 LTS包括对Oracle Java 17和Java 21的支持，并且是AEM分支，接收新的AEM功能和创新。

## 我是内部部署客户，如果不升级到AEM 6.5 LTS，会发生什么？

AEM 6.5 LTS包括重要的安全和稳定性更新，包括对Oracle Java 17和Java 21的支持。 建议组织计划升级到6.5 LTS。 Adobe将继续支持AEM 6.5，直到2027年2月28日。 有关详细信息，请参阅[路线图](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-release-information/aem-release-updates/update-releases-roadmap#aem65)。

## 如果升级到AEM 6.5 LTS，我现有的自定义和集成是否会受到影响？

虽然 AEM 6.5 LTS 努力保持向后兼容性，但一些旧版功能和工件已被移除。
请务必查看[发行说明](/help/release-notes/release-notes.md#deprecated-and-removed-features)，并使用 [AEM 分析工具](/help/sites-deploying/aem-analyzer.md)评估您的自定义功能和集成受到的影响。

## 如何确保成功过渡到AEM 6.5 LTS？

为确保成功过渡，建议执行以下操作：

* 查看[发行说明](/help/release-notes/release-notes.md)，并进行完整的记录。
* 使用 [AEM 分析工具](/help/sites-deploying/aem-analyzer.md)评估升级的复杂性。
* 为升级过程计划并分配足够的时间和资源。
* 参加 Adobe 支持和赋能会议，以获得指导和帮助。

## 什么是 AEM 6.5 LTS 服务包？

AEM 6.5 LTS 服务包是累积更新，包含自 AEM 6.5 LTS 首次发布以来所做的所有修复和改进。 建议应用最新的服务包，以确保您的 AEM 实例具有最新的功能和安全补丁。

## 我目前使用的是 AEM 6.5，可以直接升级到 AEM 6.5 LTS 服务包，而无需升级到 AEM 6.5 LTS GA 版本吗？

是的，您可以直接从 AEM 6.5 升级到任何 AEM 6.5 LTS 服务包。 建议查看[发行说明](/help/release-notes/release-notes.md)和[升级到 AEM 6.5 LTS](/help/sites-deploying/upgrade.md) 部分。

## 我目前使用的是 AEM 6.5 LTS GA，是否需要进行任何代码更改才能升级到 AEM 6.5 LTS 服务包？

不用，您不需要进行任何代码更改即可从 AEM 6.5 LTS 升级到 AEM 6.5 LTS 服务包。 不过，我们始终建议在将服务包应用到生产实例之前先查看[发行说明](/help/release-notes/release-notes.md)，并在暂存环境中测试您的自定义和集成。

## 我要创建一个新的AEM 6.5 LTS设置，能否直接使用AEM 6.5 LTS Service Pack启动？

能，您无需设置AEM 6.5 LTS GA内部版本，即可直接设置新的AEM 6.5 LTS Service Pack。 建议查看[发行说明](/help/release-notes/release-notes.md)和[自定义独立安装](/help/sites-deploying/custom-standalone-install.md)部分以了解更多详细信息。
