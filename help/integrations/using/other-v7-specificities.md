---
product: campaign
title: 其他v7集成特性
description: 了解仅适用于Campaign v7内部部署和混合部署的Campaign v8中提供的集成
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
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
source-git-commit: 130c4ff598cebc007b35158b6f85310c3fc54609
workflow-type: tm+mt
source-wordcount: '984'
ht-degree: 1%
---
# 其他v7集成特性 {#other-v7-specificities}

以下集成是Campaign v7和v8的常见集成。 这些规则在[Campaign v8文档](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/integration){target="_blank"}中有记录。 本页介绍仅适用于内部部署和混合部署的内容。

## Experience Cloud触发器 {#triggers}

有关如何使用此功能的更多信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}。

以下是内部部署和混合部署的特性：

* 要实施Experience Cloud触发器，请将身份验证类型更新到配置文件&#x200B;**config-&lt;实例名称>.xml**&#x200B;中的开发人员控制台项目，然后运行`config -reload`并重新启动管道化进程：

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* 配置管道选项后，请重新启动管道流程以使更改生效：

  ```
  nlserver restart pipelined@instance
  ```

* 如果管道化进程失败，并出现错误“没有任务与掩码pipelined@instance相对应”，则您的Adobe Campaign版本不支持该管道。 检查管道元素是否在配置文件中。 如果没有，请升级到Campaign 20.3 / Gold Standard 11或更高版本。
* 如果管道化进程失败，并出现错误“主题必须是有效的组织或客户端”，请检查&#x200B;**serverConf.xml**&#x200B;文件中是否设置了组织ID (ImsOrgId)。 同时检查实例配置文件中的空组织ID是否覆盖默认组织ID。 如果是，请删除它。

## Adobe Experience Manager {#aem}

有关如何使用此功能的更多信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}。

以下是内部部署和混合部署的特性：

我们强烈建议创建一个专用于AEM的安全区域。 有关详细信息，请参阅[安装指南](../../installation/using/security-zones.md)。 要允许Adobe Experience Manager通过登录名和密码连接到Adobe Campaign，请打开&#x200B;**serverConf.xml**&#x200B;配置文件，访问所选安全区域的&#x200B;**allowUserPassword**&#x200B;属性，并将其设置为&#x200B;**true**。

## 资产 {#assets}

有关如何使用此功能的更多信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}。

以下是内部部署和混合部署的特性：

在Adobe Campaign内部部署环境的上下文中，除非也在内部部署AEM Assets，否则与Assets的集成不可用。

从Adobe Experience Cloud共享的Assets可用于您的电子邮件和登陆页，如下所示：

1. 创建新电子邮件或新登陆页面。

   如果使用Adobe Experience Manager资源库中的资源，请使用在[配置集成](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"}时创建的投放模板（Campaign v8文档）。

   如果您没有此特定模板，请确保在投放&#x200B;**Properties**&#x200B;中将&#x200B;**[!UICONTROL Content editing mode]** （**[!UICONTROL Advanced]**&#x200B;选项卡）设置为&#x200B;**DCE**，并且提供了要用于访问AEM Assets资源库的AEM外部帐户。

1. 在编辑窗口中，选择要添加图像的选项：

   * 如果您使用[标准编辑模式](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html?lang=zh-Hans#adding-images){target="_blank"}，请选择&#x200B;**[!UICONTROL Image]** > **[!UICONTROL Select a shared asset]**。

     ![](assets/dam_insert_image_standard.png)

   * 如果您使用[高级编辑模式](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"} （Campaign v8文档） (DCE)，请转到图像块，然后通过上下文菜单选择&#x200B;**[!UICONTROL Select a shared asset]**。

     ![](assets/dam_insert_image_dce.png)

     >[!NOTE]
     >
     >使用DCE时，无法在[Web访问](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"}（Campaign v8文档）中插入来自Adobe Campaign的共享图像。

1. 在打开的选择窗口中，选择一个图像，然后进行确认。

   可用的图像来自您的Adobe Experience Cloud库或AEM Assets库，具体取决于您的Adobe Campaign实例的配置方式。 请参阅[配置对Assets的访问权限](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}（Campaign v8文档）一节。

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>如果与Adobe Target集成，则可以将共享图像用作默认图像。 请参阅[此页面](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}（Campaign v8文档）。

## Adobe Target {#target}

有关如何使用此功能的更多信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}。

以下是内部部署和混合部署的特性：

作为托管或混合型客户，请联系Adobe代表以配置与Adobe Target的集成。 以下步骤仅适用于内部部署客户。

此集成需要：

* [!DNL Adobe CX Enterprise]和Adobe Target组织
* 为与Adobe Campaign建立连接而指定的Adobe Target rawbox

要在Adobe Campaign中配置此集成，请执行以下步骤：

1. 安装&#x200B;**[!UICONTROL Integration with the Adobe Experience Cloud]**&#x200B;内置包。 [了解详情](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

   通过此包，您可以通过Digital Asset Manager访问共享资产。

1. 启用通过IMS（Adobe ID连接服务）的连接，以在您的电子邮件中使用通过Adobe Experience Cloud共享的图像。 [了解详情](../../integrations/using/about-adobe-id.md)
1. 浏览到&#x200B;**[!UICONTROL Administration > Platform > Options]**&#x200B;以配置Adobe Target的服务器和组织（租户）选项：

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]**：用于集成的Adobe Target服务器。 默认情况下已选中此选项。 此值对应于Adobe Target **[!UICONTROL Domain Server]**，后跟值&#x200B;**/m2**。 例如： **tt.omtrdc.net/m2**。
   * **[!UICONTROL TNT_TenantName]**： Adobe Target组织名称。 此值对应于Adobe Target **[!UICONTROL Client]**&#x200B;的名称。

>[!CAUTION]
>
>对于混合和托管架构，必须在所有服务器上设置这些选项，包括[中间源服务器](../../installation/using/mid-sourcing-server.md)和[执行实例](../../message-center/using/configuring-instances.md#execution-instance)。

## 受众共享 {#audience-sharing}

有关如何使用此功能的更多信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}。

以下是内部部署和混合部署的特性：

在向Adobe提交受众共享集成的请求之前，请确保在您的系统上启用了Adobe Identity Management System (IMS)。 [了解详情](../../integrations/using/about-adobe-id.md)。
