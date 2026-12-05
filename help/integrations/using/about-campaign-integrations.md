---
product: campaign
title: 关于 Campaign 集成
description: 使用其他 Adobe 解决方案，并将其各种功能与 Campaign 相结合
feature: Overview
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: ceb584da-bc97-4b71-9499-59df5e6d10c3
TQID: 'https://experienceleague.adobe.com/PUFoWjnwax8oHM3dH-FJDH7b26p4qNBMaJfm2qWGNz0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 503b0c03759c7ca69626252699555a1c7724c324
workflow-type: tm+mt
source-wordcount: '921'
ht-degree: 4%
---
# Adobe Campaign集成快速入门 {#about-campaign-integrations}

[!DNL Adobe CX Enterprise]是一套业内最佳的综合性集成解决方案，它基于通用数据平台而构建，提供了一组功能强大的通用解决方案和应用程序。

在[此页面](https://experienceleague.adobe.com/zh-hans/docs/core-services/interface/administration/integrations){_blank}中了解有关Adobe Campaign与[!DNL CX Enterprise]解决方案之间可用功能集成的更多信息。

[此部分](#experience-cloud-integrations)中提供了可与Adobe集成的Adobe Campaign解决方案和应用程序服务的完整列表以及相关文档。

>[!NOTE]
>
>作为从Campaign v7过渡到v8的一部分，Campaign Classic文档集已得到简化和重新组织。 现在，Campaign v8文档集中专门提供了常用功能。 要了解有关将Campaign与您的解决方案连接的更多信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/integration){target=_blank}。
>
>[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/integration){target="_blank"}

>[!CAUTION]
>
>这些集成需要实施Adobe Identity Management System (IMS)，以通过Adobe ID登录。 [请参阅此页面](../../integrations/using/about-adobe-id.md)以了解详情。
>

## 关联您的解决方案 {#working-with-experience-cloud-solutions}

多个解决方案可以链接到[!DNL CX Enterprise]。 **组织**&#x200B;是一个客户实体，它允许管理员配置组和用户，并控制[!DNL CX Enterprise]中的单点登录(SSO)。 组织的作用类似于跨所有[!DNL CX Enterprise]产品和解决方案的登录公司。 大多数情况下，组织是您的公司名称。 但是，公司可以有许多组织。

[Adobe Experience Cloud帮助门户](https://experienceleague.adobe.com/zh-hans/docs/core-services/interface/administration/organizations){_blank}中详细介绍了组织管理和关联[!DNL CX Enterprise]帐户。

## 身份和Cookie管理 {#id-and-cookies}

在安装Adobe Campaign或将现有安装与[!DNL CX Enterprise]集成时，将启用[Adobe Experience Cloud Identity服务](https://experienceleague.adobe.com/zh-hans/docs/id-service/using/home){_blank}。 此服务取代了Adobe Campaign首先用于跟踪功能的永久Cookie。

Adobe Experience Cloud Identity服务（ID服务）提供了一个通用的永久性ID，用于在[!DNL CX Enterprise]的所有解决方案中标识您的访客。

独特访客ID将分配给生成跟踪日志的收件人。 此ID将保存在&#x200B;**[!UICONTROL nms:trackingLogRcp]**&#x200B;表的&#x200B;**[!UICONTROL Requester UUID (@sourceID)]**&#x200B;字段中。 **在实施访客ID服务之前存在的收件人的跟踪数据将不再可用**。

随后，该ID将被具有相同CNAME的其他[!DNL CX Enterprise]解决方案识别。 [了解详情](https://experienceleague.adobe.com/zh-hans/docs/id-service/using/reference/analytics-reference/cname){_blank}。

## [!DNL CX Enterprise]集成 {#experience-cloud-integrations}

下表提供了对可用[!DNL CX Enterprise]集成文档的访问权限。

### v7和v8的常见集成 {#v8-documentation}

这些集成在Campaign v7和v8中是通用的。 这些规则仅在Campaign v8文档中记录。 仅适用于内部部署和混合部署的信息在表中链接的页面中提供。

<table> 
 <thead> 
  <tr> 
   <th> 解决方案和应用程序<br /> </th> 
   <th> 用例<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Experience Manager</strong><br /> </td> 
   <td> 配置此集成以直接在<strong>Adobe Experience Manager</strong>.<br />中创建映射到Adobe Campaign数据库的电子邮件内容或表单 <p><a href="https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">了解有关Adobe Campaign - Adobe Experience Manager集成的更多信息</a>。 另请参阅<a href="other-v7-specificities.md#aem">内部部署和混合详细信息</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Target</strong><br /> </td> 
   <td> 配置此集成，以便在打开由Adobe Target创建和发送的电子邮件时插入由<strong>Adobe Campaign</strong>动态计算的图像。<br /> <p><a href="https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/ac-at" target="_blank">了解有关Adobe Campaign - Adobe Target集成的更多信息</a>。 另请参阅<a href="other-v7-specificities.md#target">内部部署和混合详细信息</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Audience Manager</strong><br /> </td> 
   <td> 配置此集成，以便在CX Enterprise解决方案和您使用的应用程序之间共享受众。<br /> <p><a href="https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">了解有关Adobe Campaign - Adobe Audience Manager集成的更多信息</a>。 另请参阅<a href="other-v7-specificities.md#audience-sharing">内部部署和混合详细信息</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Assets</strong><br /> </td> 
   <td> 配置此集成，将您的CX Enterprise库中的资源插入到在Adobe Campaign中创建的电子邮件和登陆页中。<br /> <p><a href="https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">了解有关Adobe Campaign - Assets集成的更多信息</a>。 另请参阅<a href="other-v7-specificities.md#assets">内部部署和混合详细信息</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>AEM Assets</strong><br /> </td> 
   <td> 配置此集成，将您的<strong>AEM Assets</strong>库中的资源插入到在Adobe Campaign中创建的电子邮件和登陆页中。<br /> <p><a href="https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">了解有关Adobe Campaign - AEM Assets集成的更多信息</a>。 另请参阅<a href="other-v7-specificities.md#assets">内部部署和混合详细信息</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Experience Cloud触发器</strong><br /> </td> 
   <td> 配置<strong>Adobe Experience Cloud Triggers</strong>与Adobe Campaign之间的集成，以根据Adobe Analytics对网站上特定行为的跟踪，向客户发送个性化电子邮件作为回应。<br /> <p><a href="https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/ac-triggers" target="_blank">了解有关Adobe Campaign - Experience Cloud Triggers集成的更多信息</a>。 另请参阅<a href="other-v7-specificities.md#triggers">内部部署和混合详细信息</a>。</p><br /> </td> 
  </tr> 
 </tbody> 
</table>

### V7集成 {#v7-documentation}

<table> 
 <thead> 
  <tr> 
   <th> 解决方案和应用程序<br /> </th> 
   <th> 用例<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Real-time Customer Data Platform (RTCDP)</strong><br /> </td> 
   <td> 配置Adobe Campaign与Adobe Real-time Customer Data Platform (RTCDP)之间的集成，以共享区段数据并将受众导入到Adobe Campaign。<br /> <p><a href="../../integrations/using/get-started-sources-destinations.md">了解有关Campaign - Adobe Real-time Customer Data Platform集成的更多信息</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Identity Management System (IMS) - Adobe ID</strong><br /> </td> 
   <td> 将Adobe IMS配置为使用与其他Adobe Campaign解决方案相同的Adobe ID连接到CX Enterprise。<br /> 要使用Adobe ID集成所关联的特定功能，必须使用CX Enterprise登录。<br /> <p><a href="../../integrations/using/about-adobe-id.md">了解有关Adobe Campaign实施Adobe ID的更多信息</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Analytics连接器</strong><br /> </td> 
   <td> 配置此集成，以允许Adobe Campaign和Adobe Analytics在电子邮件营销活动后，通过有关用户行为的区段进行交互。 反过来，它会将Adobe Campaign投放的电子邮件营销活动的指标和属性发送到Adobe Analytics。<br /> <p><a href="../../integrations/using/gs-aa.md">了解有关Campaign - Analytics Connectors集成的更多信息</a>。</p><br /> </td> 
  </tr> 
 </tbody> 
</table>
