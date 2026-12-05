---
product: campaign
title: 报告快速入门
description: 了解Campaign Classic v7中的报表功能，并找到Campaign v7和v8的通用页面
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 64e07f44352a5e0f6463e61cd3352c2193e553f3
workflow-type: tm+mt
source-wordcount: '616'
ht-degree: 6%
---
# 报告快速入门 {#reporting-overview}

>[!NOTE]
>
>作为从Campaign v7过渡到v8的一部分，Campaign Classic文档集已得到简化和重新组织。 现在，Campaign v8文档集中专门提供了常用功能。 要了解有关报告的更多信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}。
>
>[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

Adobe Campaign允许您使用内置的报告、描述性分析、自定义报告和多维数据集生成有关数据库数据的统计信息。 这些功能中的大多数对Campaign v7和v8都是通用的：它们在Campaign v8文档中都有介绍。 本页列出了他们。 它还展示了Campaign Classic v7的特定功能。

## Campaign v7和v8中的报表 {#v8-documentation}

* [开始使用报告](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}：报告工具和内置报告。
* [内置报告](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"}：如何访问这些报告，以及[全局报告](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"}和[投放报告](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}。
* [报告最佳实践](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"}：分析您的需求并优化报告设计。
* [分析群体](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"}：使用助理创建描述性分析报告，管理这些报告和使用案例。
* [创建新报告](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"}：创建自定义报告的关键步骤，然后[创建新报告](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}，收集数据、表格、图表、布局、条件内容、高级功能、属性、访问和操作。
* [多维数据集入门](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"}：创建多维数据集和指示器，并使用透视表浏览数据。

## Campaign v7中的报告详情 {#v7-specificities}

### 卷 {#volumes}

* 使用Marketing Analytics模块时，报表数据不能超过1000万行。
* 基于多维数据集的报告只能用作500万条事实线以下的数据量的标准。

>[!CAUTION]
>
>**Marketing Analytics**&#x200B;是一个Adobe Campaign模块。 它需要安装在实例上，以便您能够使用多维数据集和透视表。

### 电子邮件投放率 {#delivery-rates}

在Campaign v7中，电子邮件投放的&#x200B;**成功**&#x200B;率将按如下方式发展：

* 将消息中继到MTA时，速率开始为100%，日志为&#x200B;**已发送**。
* 当报告硬退回时，比率会降低，日志为&#x200B;**失败**。
* 报告临时退回时，比率不会立即更改，日志为&#x200B;**已发送**。
* 当临时退回重试成功时，速率不会更改，并且日志为&#x200B;**已发送**。
* 重试失败时，速率会降低，日志为&#x200B;**失败**。

在Campaign v8中，当电子邮件反馈由电子邮件反馈服务(EFS)处理时，计算会有所不同。 了解有关[数据新鲜度和电子邮件投放率](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}的更多信息。

### 数据新鲜度 {#data-freshness}

在Campaign v7中，投放在营销实例上执行，这允许更快地返回MTA反馈。 在Campaign v8中，每小时会将投放日志从中间源实例复制到营销实例，并且每10分钟更新一次计数器。
