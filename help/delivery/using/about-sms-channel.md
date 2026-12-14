---
product: campaign
title: 关于短信消息
description: 了解Campaign Classic v7中的短信消息，并找到Campaign v7和v8的常见页面
feature: SMS
role: User
exl-id: 17c41870-f88a-45a8-8384-fe7c1caab5fa
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '505'
ht-degree: 5%
---
# 关于短信消息{#about-sms-channel}

使用Adobe Campaign创建短信投放，向受众发送个性化的短信。

>[!NOTE]
>
>作为从Campaign v7过渡到v8的一部分，Campaign Classic文档集已得到简化和重新组织。 现在，Campaign v8文档集中专门提供了常用功能。

>[!BEGINTABS]

>[!TAB 短信渠道文档]

要了解有关短信渠道的更多信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/zh-Hans/docs/campaign/campaign-v8/send/sms/sms){target=_blank}。


[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/zh-Hans/docs/campaign/campaign-v8/send/sms/sms){target="_blank"}


>[!TAB 短信投放创建]

请参阅Campaign v8文档&#x200B;**以了解创建和发送短信投放**&#x200B;的关键步骤：

* [创建短信投放](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/create-sms){target="_blank"}：了解如何创建短信投放。
* [定义内容](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/sms-content){target="_blank"}：了解如何定义和个性化短信投放的内容。
* [Select受众](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/sms-audience){target="_blank"}：了解如何设置短信投放的受众。
* [发送短信校样](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/sms-proofs){target="_blank"}：了解如何发送短信投放的校样。
* [发送给受众](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/sms-send){target="_blank"}：了解如何向受众发送短信投放。


>[!TAB 短信渠道配置]

请参阅Campaign v8文档&#x200B;**中的这些页面，了解如何配置短信渠道**：

* [短信投放设置](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/config-sms/sms-delivery-settings){target="_blank"}：了解如何设置短信投放。
* [SMPP外部帐户设置](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/config-sms/smpp-external-account){target="_blank"}：了解如何配置SMPP外部帐户。
* [验证SMPP连接](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connection){target="_blank"}：了解如何验证SMPP连接。
* [中间源基础架构](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/config-sms/sms-mid-sourcing){target="_blank"}：了解如何在中间源基础架构中配置SMS投放。
* [SMPP连接器描述](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connector-delivery){target="_blank"}：了解投放中SMPP连接器的设置。


>[!ENDTABS]

## 特定于Campaign Classic的配置 {#v7-specificities}

以下页面描述了特定于Campaign Classic v7的短信渠道配置和操作：

* [在独立实例上配置短信](sms-set-up.md)：创建SMPP外部帐户，设置字符音译、文本编码和自动回复。
* [在中间源基础架构上配置SMS](sms-set-up-mid.md)：在中间源和营销服务器上创建SMS运算符和外部帐户。
* [SMS连接器协议和设置](sms-protocol.md)： SMPP协议、PDU和连接器设置。
* [其他配置](sms-send.md)：高级发送参数、入站消息、inSMS架构和自动回复。
* [SMS疑难解答](troubleshooting-sms.md)：诊断外部帐户、提供商和消息发送的最常见问题。
