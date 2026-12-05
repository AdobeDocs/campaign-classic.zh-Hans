---
product: campaign
title: 导入和导出数据
description: 查找描述导入和导出的Campaign v8页面，以及特定于内部部署和混合部署的信息
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 5%
---

# 导入和导出数据 {#import-and-export-data}

通过Campaign，可将数据从文件加载到数据库中并从数据库中提取数据。 您可以使用导入和导出助理运行一次性作业，或在工作流中自动执行这些作业。

>[!NOTE]
>
>作为从Campaign v7过渡到v8的一部分，Campaign Classic文档集已得到简化和重新组织。 现在，Campaign v8文档集中专门提供了常用功能。 此页面列出了这些页面，并说明了特定于内部部署和混合部署的信息。
>
>[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## 在Campaign v8文档中导入和导出 {#v8-documentation}

* [导入和导出数据](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}（Campaign v8文档）：所有导入和导出页面的概述。
* [使用导入和导出助理](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/import){target="_blank"}（Campaign v8文档）：分步配置导入或导出，映射字段，协调数据并处理错误。
* [导入示例](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"}（Campaign v8文档）：用于导入收件人列表、添加新记录、更新、插入和扩充数据的通用示例。
* [监视作业执行](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"}（Campaign v8文档）：跟踪导入和导出作业，读取其日志和拒绝内容，并了解其状态。
* [压缩并加密文件](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"}（Campaign v8文档）：压缩并加密您导出的文件，解压缩并解密您导入的文件。
* [SFTP服务器最佳实践](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"}（Campaign v8文档）：安全使用SFTP服务器并解决连接问题。
* [导入和导出最佳实践](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"}（Campaign v8文档）：保持数据一致并避免常见错误。

## 特定于内部部署和混合部署 {#on-premise-hybrid}

### 安装压缩和加密实用程序 {#install-utilities}

如果内部部署了Adobe Campaign，请在应用程序服务器上安装要使用的实用程序（例如GPG或GZIP）以及必需的密钥（加密密钥）。 然后按照[压缩并加密文件](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"}（Campaign v8文档）中所述的步骤操作。

### 配置预处理命令 {#preprocessing-commands}

如果使用混合部署，则可以配置用于直接从服务器配置文件(serverConf.xml)解压缩或解密文件的预处理命令。 [了解如何在服务器配置文件](../../installation/using/the-server-configuration-file.md#preprocesscommand)中配置预处理命令。

### 控制面板要求 {#control-panel}

若要使用控制面板管理GPG密钥或监视SFTP服务器存储，必须使用[最新GA内部版本](../../rn/using/rn-overview.md)升级您的实例。 在[本节](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)中了解如何确认您的版本。

要使用在控制面板中生成的密钥解密文件，您的实例还必须托管在AWS上。 要检查您的实例是否托管在 AWS 上，请按照[此页面](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=zh-Hans){target="_blank"}中详述的步骤操作。

### 解决“无法解析主机名”错误 {#resolve-host-name}

当文件传输失败并出现“无法解析主机名”错误时，[SFTP服务器最佳实践](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"}（Campaign v8文档）中介绍了会话日志和检查。 此外，如果您可以访问Adobe Campaign服务器，请检查以下各项：

1. 检查服务器名称是否已添加到本地DNS服务器。
1. 如果是，请在Adobe Campaign服务器上运行以下命令以获取IP地址：

   `nslookup <server domain name>`

   这可以确认FTP服务器是否工作以及是否可从Adobe Campaign应用程序服务器访问。

1. 从Adobe Campaign服务器到SFTP服务器运行tracert和telnet命令，以查看是否存在任何连接问题。
