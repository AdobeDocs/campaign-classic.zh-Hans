---
product: campaign
title: 最新版本
description: 最新 Campaign Classic v7 发行说明
feature: Release Notes
role: User
level: Beginner
exl-id: d65869ca-a785-4327-8e8d-791c28e4696c
TQID: 'https://experienceleague.adobe.com/Xq9y8r6xU-hypq1Eeo9ijaiGng7qqkWVqiCXW5fYx2c'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8d0251fca564105652db7015893d93c5429e0c43
workflow-type: tm+mt
source-wordcount: '1643'
ht-degree: 100%
---
# 最新版本 {#latest-release}

此页面列出了 **Campaign v7 最新版本**&#x200B;中的新增功能、改进和修复。 每个新的内部版本都带有一个以颜色突出显示的状态。 在[此页面](rn-overview.md)中了解有关 Campaign Classic v7 内部版本状态的更多信息。

## 版本 7.4.5 {#release-7-4-5}

### 内部版本 9421 {#build-9421}

[!BADGE 正式发布版]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="正式发布版"}

_2026 年 11 月 18 日_

#### 安全性改进 {#security-7-4-5-9421}

Adobe 已发布了针对 Adobe Campaign Classic 的安全更新，以解决重要漏洞。 我们鼓励内部部署和混合部署的客户尽快安装更新。 Adobe 托管的实例已得到修复，无需客户执行任何操作。

需要重新启动 Adobe Campaign 服务器 (nlserver) 才能加载内部版本并完成部署。 此修复在重新启动后默认生效。

### 内部版本 9420 {#build-9420}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

_2026 年 10 月 15 日_

#### 修复 {#fixes-7-4-5}

* 修复了 Analytics 外部帐户可能失败并出现“Gone”(410) 错误的问题。 (NEO-99019)
* 修复了部分投放即使对应消息已成功发送，仍可能卡在“个性化待处理”状态的问题。 (NEO-94471)
* 修复了内部锁定机制可能进入重试循环并导致服务器 CPU 占用过高的问题。 (NEO-94845)
* 修复了数据模型更新可能间歇性失败的问题。 (NEO-84347, NEO-84824)
* 修复了在创建或编辑投放时可能错误地显示“垃圾邮件检查失败”错误的问题。 (NEO-53888)
* 修复了在反复发生软退回后收件人未按预期隔离的问题。 (NEO-94422)

## 版本 7.4.4 {#release-7-4-4}

### 内部版本 9404 {#build-9404}

[!BADGE 正式发布版]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="正式发布版"}

_2026 年 11 月 18 日_

#### 安全性改进 {#security-7-4-4-9404}

Adobe 已发布了针对 Adobe Campaign Classic 的安全更新，以解决重要漏洞。 我们鼓励内部部署和混合部署的客户尽快安装更新。 Adobe 托管的实例已得到修复，无需客户执行任何操作。

需要重新启动 Adobe Campaign 服务器 (nlserver) 才能加载内部版本并完成部署。 此修复在重新启动后默认生效。

### 内部版本 9403 {#build-9403}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

_2026 年 10 月 15 日_

#### 安全性改进 {#security-7-4-4-9403}

Adobe 已发布了针对 Adobe Campaign Classic 的安全更新，以解决重要漏洞。 我们鼓励内部部署和混合部署的客户尽快安装更新。 Adobe 托管的实例已得到修复，无需客户执行任何操作。 您可以在[安全公告](https://www.adobe.com/trust/security/products/campaign/apsb26-162.html){target="_blank"}中找到更多信息。

需要重新启动 Adobe Campaign 服务器 (nlserver) 才能加载内部版本并完成部署。 此修复在重新启动后默认生效。


### 内部版本 9402 {#build-9402}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

_2026 年 9 月 11 日_

#### 安全性改进 {#security-7-4-4-9402}

Adobe 已发布了针对 Adobe Campaign Classic 的安全更新，以解决重要漏洞。 我们鼓励内部部署和混合部署的客户尽快安装更新。 Adobe 托管的实例已得到修复，无需客户执行任何操作。 您可以在[安全公告](https://helpx.adobe.com/cn/security/products/campaign/apsb26-142.html){target="_blank"}中找到更多信息。

需要重新启动 Adobe Campaign 服务器 (nlserver) 才能加载内部版本并完成部署。 此修复在重新启动后默认生效。

### 内部版本 9401 {#build-9401}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

_2026 年 8 月 25 日_

#### 安全性改进 {#security-7-4-4-9401}

Adobe 已发布了针对 Adobe Campaign Classic 的安全更新，以解决重要漏洞。 我们鼓励内部部署和混合部署的客户尽快安装更新。 Adobe 托管的实例已得到修复，无需客户执行任何操作。 您可以在[安全公告](https://helpx.adobe.com/cn/security/products/campaign/apsb26-134.html){target="_blank"}中找到更多信息。

需要重新启动 Adobe Campaign 服务器 (nlserver) 才能加载内部版本并完成部署。 此修复在重新启动后默认生效。

#### 外部 URL 允许列表更新 {#security-enhancement-url-validation-9401}

此版本包括了对用于投放内容和附件的外部 URL 允许列表的更新。 请确保将您当前引用的所有域添加到实例的已批准允许列表中。

作为 Campaign 管理员，使用控制面板将当前在投放中使用的外部 URL 添加到允许列表，并对今后的任何新外部 URL 遵循相同的流程。 请在 2026 年 9 月 5 日之前完成此活动，以避免对相关投放造成影响。 有关步骤，请参阅[添加 URL 权限](https://experienceleague.adobe.com/zh-hans/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}。

### 内部版本 9400 {#build-9400}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

_2026 年 8 月 11 日_

此内部版本包括若干产品改进、安全修复，并将 Adobe Analytics 连接器升级至 Adobe Analytics 2.0 API。

#### 安全性改进 {#security-7-4-4-9400}

Adobe 已发布了针对 Adobe Campaign Classic 的安全更新，以解决重要漏洞。 我们鼓励内部部署和混合部署的客户尽快安装更新。 Adobe 托管的实例已得到修复，无需客户执行任何操作。 您可以在[安全公告](https://helpx.adobe.com/cn/security/products/campaign/apsb26-123.html){target="_blank"}中找到更多信息。

需要重新启动 Adobe Campaign 服务器 (nlserver) 才能加载内部版本并完成部署。 此修复在重新启动后默认生效。

#### Adobe Analytics 2.0 升级 {#analytics-2-0-7-4-4}

Adobe Analytics 1.4 API 的生命周期即将终止。 如果您使用 Adobe Analytics 连接器，则必须升级到此内部版本，并根据您的部署和用例完成一些迁移步骤。 [了解如何迁移到 Adobe Analytics 2.0 API](../../technotes/using/analytics-2-migration.md)。

## 版本 7.4.3 {#release-7-4-3}

### 内部版本 9399 {#build-9399}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

_2026 年 8 月 3 日_

#### 安全性改进 {#security-7-4-3-9399}

Adobe 已发布了针对 Adobe Campaign Classic 的安全更新，以解决重要漏洞。 我们鼓励内部部署和混合部署的客户尽快安装更新。 Adobe 托管的实例已得到修复，无需客户执行任何操作。 您可以在[安全公告](https://helpx.adobe.com/cn/security/products/campaign/apsb26-120.html){target="_blank"}中找到更多信息。

需要[重新启动 Adobe Campaign 服务器 (nlserver)](../../production/using/usual-commands.md#restart-services) 才能加载内部版本并完成部署。 此修复在重新启动后默认生效。

### 内部版本 9398 {#build-9398}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

_2026 年 7 月 29 日_

#### 安全性改进 {#security-7-4-3-9398}

Adobe 已发布了针对 Adobe Campaign Classic 的安全更新，以解决重要漏洞。 我们鼓励内部部署和混合部署的客户尽快安装更新。 Adobe 托管的实例已得到修复，无需客户执行任何操作。 您可以在[安全公告](https://helpx.adobe.com/cn/security/products/campaign/apsb26-114.html){target="_blank"}中找到更多信息。

需要[重新启动 Adobe Campaign 服务器 (nlserver)](../../production/using/usual-commands.md#restart-services) 才能加载内部版本并完成部署。 此修复在重新启动后默认生效。

### 内部版本 9397 {#build-9397}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

_2026 年 6 月 30 日_

#### 安全性改进 {#security-7-4-3-9397}

此内部版本包括安全修复并取代之前的 Campaign Classic v7 内部版本。 内部部署和混合部署现已弃用此内部版本；我们鼓励这些部署模式中的客户升级到[内部版本 9398](#build-9398) 或更高版本，以尽快安装更新。

#### 其他变更 {#changes-7-4-3-9397}

默认情况下，webForm.jsp 现在会忽略客户端提供的 `ctx` 参数。 这由默认设置为“true”的 `disableCtxInWebForm` 参数控制。

如果您的 WebForm 请求当前在中传递了 `ctx` 参数，则可以通过将以下内容添加到 <web> 配置元素<instance>.xml 文件。 计划逐步停用此用法。

```
<web>
  ...
  <jsp disableCtxInWebForm="false" />
  ...
</web>
```

### 内部版本 9396 {#build-9396}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

_2026 年 6 月 9 日_

此内部版本包含安全修复。

### 内部版本 9394 {#build-9394}

[!BADGE 已弃用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hans#rn-statuses" tooltip="已弃用"}

>[!CAUTION]
>
> 必须升级客户端控制台。

_2026 年 3 月 31 日_

#### 安全性改进 {#security-7-4-3}

* 为了保持最佳的安全性、稳定性和合规性，Debian 已升级到版本13，PostgreSQL 已升级到版本 17。 请参阅[兼容性矩阵](compatibility-matrix.md)。

#### 修复 {#fixes-7-4-3}

>[!NOTE]
>
> 以下列出的修复已在后续的 7.4.3 内部版本中逐步推出。 导航到&#x200B;**[!UICONTROL Help > About...]**[&#x200B;菜单](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)以检查您是否拥有最新的 9394@28aaec9 内部版本。 有关更多信息，请与 Adobe 代表联系。

* 修复了条形码组件允许使用无限制高度参数的问题，该问题可能导致安全漏洞。 (NEO-89984)
* 修复了通过工作流创建的列表中的枚举字段缺少临时名称属性，导致界面中显示不正确或空白枚举标签的问题。 (NEO-91158)
* 修复了在包含重复数据删除活动的工作流中使用 targetData 字段时投放准备失败并出现个性化错误的问题。 (NEO-87693)
* 修复了在 PostgreSQL 15 中，由于类型转换要求而使单字符字符串字段与其他字符串连接失败的问题。 (NEO-88028)
* 修复了由于父投放与子投放 ID 不匹配，分布式营销中的协作营销活动的跟踪日志未写入数据库的问题。 (NEO-86836)
* 修复了投放日志显示消息已取消的问题（即使消息已成功发送），尤其是影响具有波次调度的投放。 (NEO-78933)
* 修复了数据库清理工作流无法有效清除数据，从而可能影响性能的问题。 (NEO-76439)

<!-- BUILD 7.0.9394.28aaec9 -->

* 修复了未完全重新计算某些投放的投放统计信息的问题，尤其是会影响成功指标的问题。 (NEO-88106)<!-- moved from original 7.4.3 GA Fixes section -->
* 修复了客户端控制台在打开引用缺少的上游定位架构的特定工作流时可能会崩溃的问题。 (NEO-28727)
* 修复了在启动失败后无法识别客户端控制台版本的问题，因为安装包中缺少版本文件。 (NEO-94798)

<!--
other fixes - ommitted from release notes

Internal/non-customer-facing:

* Fixed an internal DevOps build race condition when copying the `teradata_timezones.txt` file during build packaging. (NEO-66532) — internal only; the Jira description states "No impact for customers: either it builds (99.9% of the time) or it does not."
* Fixed an internal CI/CD issue where AWS CodeBuild jobs could fail randomly on EC2 Docker containers when copying files during build. (NEO-90823) — internal CI/CD infrastructure only

Customer-specific hotfixes:

* Fixed an issue where coupon assignment could fail during delivery message preparation due to a SQL syntax error when looking up coupon codes. (NEO-92857) — Verizon only
* Fixed an issue where the error count and status in the `nms:address` table were not consistently updated on the marketing server after recurring soft bounces, causing recipients to not be quarantined as expected even though they were correctly flagged on the mid-sourcing server. (NEO-94422) — Walgreens only
-->

