---
product: campaign
title: Campaign本地、混合和托管功能矩阵
description: 了解托管部署和内部部署之间的主要差异
feature: Installation, Architecture
exl-id: a2c425a8-9bde-4259-9140-5ada5397ed5f
TQID: 'https://experienceleague.adobe.com/kHWVPyk02eyH47xBzGgik3fq6BSHGKpDXPMrEuVaYM8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e656c701-3899-4db3-989c-de0980ddfffa
    internal-label: Installation
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '337'
ht-degree: 37%
---
# 每个模型的功能矩阵{#capability-matrix-per-model}



Adobe Campaign Classic 随附了一组模块和选项。 这些模块的可用性及其使用取决于安装的部署类型。 本文详细介绍了完全托管(Managed Services)部署与内部部署之间在某些功能上存在的主要差异。

本页显示托管(Managed Services)部署与内部部署之间的主要差异。 混合部署的具体情况取决于Adobe托管并在您的场所中托管的元素。

在此部分[&#128279;](../../installation/using/hosting-models.md)中引入了不同的托管模型。

## 每个部署模型的可用性 {#capability-matrix}

| 功能 | 托管 | 混合 | 内部部署 | 详细信息 |
|-----------------------------------------------|------------------|-----------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 配置Campaign服务器 | 按需 | 可用 | 可用 | [了解详情](../../installation/using/the-server-configuration-file.md) |
| 电子邮件密件抄送 | 按需 | 按需 | 可用 | [了解详情](../../installation/using/email-archiving.md) |
| 管理消息中心执行实例 | 按需 | 按需 | 可用 | [了解详情](../../message-center/using/about-transactional-messaging.md) |
| 管理中间源平台 | 按需 | 按需 | 可用 | [了解详情](../../installation/using/mid-sourcing-server.md) |
| 通过Litmus呈现收件箱 | 按需 | 按需 | 可用 | [了解详情](../../delivery/using/inbox-rendering.md) |
| 与IMS集成(Adobe ID) | 按需 | 按需 | 按需 | [了解详情](../../integrations/using/about-adobe-id.md) |
| 加密/解密用于文件传输的数据 | 按需 | 可用 | 可用 | [了解详情](../../platform/using/import-and-export-data.md) |
| 压缩/解压缩文件 | 按需 | 可用 | 可用 | [了解详情](../../platform/using/import-and-export-data.md) |
| 域名委派 | 按需 | 按需 | 不可用 | [了解详情](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=zh-Hans) |
| 安装SpamAssassin | 按需 | 可用 | 可用 | [了解详情](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/deliverability-management/spamassassin){target="_blank"}（Campaign v8 文档） |
| 访问可投放性报告 | 可用 | 按需 | 可用 | [了解详情](../../delivery/using/about-delivery-monitoring.md#deliverability-monitoring) |
| 配置LDAP身份验证 | 不可用 | 可用 | 可用 | [了解详情](../../installation/using/connecting-through-ldap.md) |


## 联合数据访问{#fda}

Adobe Campaign提供了&#x200B;**联合数据访问** (FDA)选项，以便处理存储在一个或多个外部数据库中的信息：无需更改Adobe Campaign数据的结构即可访问外部数据。 [了解详情](../../installation/using/about-fda.md)

>[!CAUTION]
>
>兼容的外部数据库系统取决于您的托管模型。 请参阅[Campaign兼容性矩阵](../../rn/using/compatibility-matrix.md)以了解详情。
>

**另请参阅**

* [兼容性矩阵](../../rn/using/compatibility-matrix.md)
* [发行说明](../../rn/using/latest-release.md)
* [Campaign Classic升级](../../rn/using/rn-overview.md)
* [已弃用和已移除的功能](../../rn/using/deprecated-features.md)
* [[!DNL Gold Standard] 版](../../rn/using/rn-overview.md)
