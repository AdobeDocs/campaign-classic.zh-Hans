---
product: campaign
title: 升级入门
description: 详细了解 Campaign Classic 升级
feature: Release Notes
role: User
level: Beginner
exl-id: 7a05fdff-8f9d-4e8d-812e-0f1509db5499
TQID: 'https://experienceleague.adobe.com/xs5sqsIqs9u-a9TrKo5EgFIpNTtxhy8y0-YIlDyUxp0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: e737155048b50f18207ab7d2f3dfd4a4b0d48557
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 99%
---
# 版本更新 {#rn-overview}

Adobe Campaign Classic 会定期发布产品更新，这些更新包括新增功能、错误修复、性能改进、安全性提升及可用性增强。 这些更新会作为&#x200B;**产品内部版本**&#x200B;发布。 有关每个新的内部版本的详细信息，请参阅[发行说明](latest-release.md)。

<!--
## Product versions

For Campaign, the version naming is the following:

1. Campaign Major version are v7 and v8.
1. A Minor version is a sub-version of a Major version. For example: v7.3, v7.4.
1. A Patch version is a post-release fix. For example: v7.3.2, v7.3.3.


Aligned with this naming, Campaign has 3 types of upgrades:

1. Major Upgrades - A major upgrade is an upgrade to a new version of Adobe Campaign (ex: v7 to v8)
1. Minor Upgrades - A minor upgrade brings new features, enhancements and fixes (ex: 7.4.X to 7.5.X)
1. Patch Upgrades - A patch upgrade includes fixes only (ex: 8.5.1 to 8.5.2)
-->

## 版本状态 {#rn-statuses}

在[发行说明](latest-release.md)中，每个新的内部版本都带有一个以颜色来分辨的状态。

| 状态 | 说明 |
|---|---|
| [!BADGE 正式发布版]{type=Positive} | 最新稳定版本，已在生产中验证并受到 Adobe 推荐。 |
| [!BADGE 有限发布版]{type=Informative} | 仅限按需部署。 |
| [!BADGE 已弃用]{type=negative} | 无部署。 无错误修复。 必须升级现有实施。 |

## 发行周期 {#rn-cycle}

Adobe Campaign 会定期更新。 这种定期更新旨在让您掌握最新、最充分的信息，保持环境的安全，并改进您对我们产品的体验。

这就是为什么&#x200B;**运行稳定的最新版本的** Adobe Campaign 至关重要的原因。 它还可确保您获得更好的支持体验，因为识别、再现和修复较新的内部版本中的问题通常要快得多。 此外，许多您可能会遇到的问题已在最新内部版本中得到修复。

>[!NOTE]
>
> 每个版本都是累积的：除了自身的变更之外，此内部版本还包含同一版本的早期内部版本中提供的所有功能、改进和修复。 您无需安装每个中间版本即可从以前的修复中获益 — 安装最新版本会使用以前的版本中包含的所有内容保持最新。

作为托管客户，您无需采取任何操作即可通过稳定的最新版本自动从升级中受益。 在[年度升级部分](#yearly-upgrade)中了解详情。 如果您从旧版本进行迁移，Adobe 建议您先升级到此版本。

## 修补程序 {#hotfixes}

在特殊情况下，Adobe 可能会提供针对特定客户的热修复，以在标准版本提供修复之前解决问题。 热修复请求会逐案进行评估，且不属于标准发布周期。

应通过 Adobe 客户关怀部门提出热修复请求。 如果获得批准，将为受影响的客户和产品构建准备热修复。 热修复不是面向所有客户的通用版本；Adobe 在审阅后可能会批准与其他受影响的客户共享它。

交付热修复时，公开发行说明中可能不包含热修复的详细信息。 Adobe 随后可能会在适用版本的标准版本中包含热修复。 不保证纳入及具体时间。 有关每个标准版本中包含的更改，请参阅发行说明。

此针对特定客户的热修复流程独立于上文所述的重要安全修补程序策略，根据该策略，Adobe 可以在不事先通知的情况下将重要安全修补程序应用于托管环境。

### 托管环境的安全修补 {#security-patching}

为了保护托管环境的完整性，Adobe 保留随时应用重要安全修补程序的权利，以便尽快修复漏洞，而无需事先通知。 部署这些修补程序时不会中断服务。 这种做法符合 Adobe 的安全治理标准，根据该标准，修复重要漏洞的紧迫性高于提前通知。

## 推荐做法 {#rn-recommendations}

为确保配置稳定，Adobe 建议您在使用相同客户端配置运行的所有服务器上安装&#x200B;**相同的版本**。

此外，除[发行说明](latest-release.md)中另有提及外，客户端控制台必须与服务器实例&#x200B;**同属一个内部版本**。

要使您的实施保持为最新，请确保针对每个新版本阅读[已弃用和已删除的功能](../../rn/using/deprecated-features.md)和[兼容性矩阵](../../rn/using/compatibility-matrix.md)页面。

## 升级流程{#process-upgrade}

作为托管型 (Managed Services) 或混合型客户，请联系 Adobe 客户关怀团队以升级环境。

作为内部部署客户，您可以执行升级。 为此，请[下载最新的稳定版本 (GA)](https://experience.adobe.com/#/downloads/content/software-distribution/zh-hans/campaign.html) 并升级所有环境。

了解有关[升级过程](../../production/using/build-upgrade.md)的更多信息，并请参阅[内部版本升级常见问题](../../platform/using/faq-build-upgrade.md)。

## 年度升级 {#yearly-upgrade}

Adobe 致力于通过我们的软件解决方案为您提供出色的体验和价值。 公司致力于确保您能获取我们的解决方案用于执行任务的最新版相关技术。

Adobe Campaign Classic 专门使用一系列技术来为用户创造价值。 这一技术组合要求您定期升级 Campaign Classic 实例，以确保使用最新版本，从而获得出众的安全性、稳定性和性能。

作为托管用户，您无需执行任何操作，即可通过最新 GA 版本从升级中受益。 请通过以下常见问题解答了解详情。

### 我的组织为什么需要此升级？

作为托管客户，如果您的帐户被确定为需要升级 Campaign Classic 的一种或多种技术，并且需将基础架构升级到当前版本（例如从 v7.2.1 升级到 v7.3.3）和/或从 v7 版升级到 v8 版，Adobe 会直接通知您。

对于在旧版本上运行的内部部署或混合型客户，Adobe 建议您迁移到稳定的最新版本 (GA)。

这样可确保您的帐户免受漏洞攻击，并利用更新后的高性能技术。 此升级还会使您的帐户能够在以后更轻松地定期升级，而且无需过多的手动操作和干预。

### 此升级的流程和时间线是什么？

Adobe 团队将引导和指导您的组织完成这一过程。

一支由专职客户关怀代表、产品经理、工程师和技术运营专家以及产品顾问组成的团队将为您提供帮助并确保实现流畅的体验。

### 好处

<tr>
  <td>
      <img alt="安全性" src="assets/do-not-localize/security.png"/>
    <div>
    <strong>改进的安全性</strong>
    </div>
    <ul>
    <li>用于支持 Adobe Campaign Classic 的技术组合可共同实现价值。</li>
    <li>必须更新您的所有实例以确保安全性。</li>
    <li>需要持续关注和主动维护安全性。</li>
    <li>安全风险无处不在，不容忽视：Campaign Classic 的每次升级都会提高安全性。</li>
    </ul>
  </td>

<td>
      <img alt="支持" src="assets/do-not-localize/support.png" />
    <div>
    <strong>改进的支持</strong>
    </div>
    <ul>
    <li>大多数关键问题实际上都可以通过升级解决，并且可以避免。</li>
    <li>定期升级有助于减少面临的挑战，并通过消除这些挑战来提高效率。</li>
    <li>客户关怀工作量得以减少，从而可以加快解决速度并更多地关注与升级无关的问题。</li>
    </ul>
  </td>
</tr>

<tr>
  <td>
      <img alt="维护" src="assets/do-not-localize/maintenance.png"/>
    <div>
    <strong>增强的维护和稳定性</strong>
    </div>
    <ul>
    <li>随着时间的推移，Adobe Campaign 团队会找出提高产品稳定性和性能的方法，并修复已知问题。</li>
    <li>升级可使您的实例及时受益于这些改进，消除在 Campaign Classic 实例增长快速和/或复杂性增加的情况下组织所面对的常见挑战。</li>
    <li>您的营销和 IT 团队都能感受到为 Campaign Classic 提供支持的整个技术堆栈中的改进。</li>
    </ul>
  </td>

<td>
      <img alt="内部版本升级" src="assets/do-not-localize/upgrades.png" />
    <div>
    <strong>更轻松的升级</strong>
    </a>
    </div>
    <ul>
    <li>升级 Campaign Classic 实例的工作量和复杂性会随着两个版本之间的间隔而增加。</li>
    <li>您的组织等待的时间越长，升级就越复杂（您所面临的漏洞就越多）。</li>
    <li>定期更新可减少升级时的停机时间并降低回退风险。</li>
    </ul>
  </td>
</tr>
</table>

## 其他资源{#support}

* [查找您的 Campaign 版本](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)。
* [帮助与支持](../../campaign-classic-home.md)
* [控制面板版本](https://experienceleague.adobe.com/docs/control-panel/using/release-notes.html?lang=zh-Hans)
* [已弃用和已移除的功能](../../rn/using/deprecated-features.md)
* [内部版本升级常见问题解答](../../platform/using/faq-build-upgrade.md)

要获悉新的 [!DNL Adobe CX Enterprise] 解决方案版本，请订阅 [Adobe 优先产品更新](https://www.adobe.com/cn/subscription/priority-product-update.html)。
