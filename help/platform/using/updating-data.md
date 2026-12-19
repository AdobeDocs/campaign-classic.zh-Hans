---
product: campaign
title: 更新数据
description: 更新数据
feature: Data Management
audience: platform
content-type: reference
topic-tags: profile-management
exl-id: f7dfbc22-4ac3-4b61-927f-34ecc4e35154
TQID: 'https://experienceleague.adobe.com/Ao7kTRz1lHY0sDhOLoWIZNkHEXnL2wIv-0BU0e-2cOs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '778'
ht-degree: 23%
---
# 更新数据{#updating-data}

>[!NOTE]
>
>此页面仅适用于使用本机身份验证连接到Campaign的操作员。

可以手动或自动更新已链接至收件人用户档案的数据。

## 设置自动更新 {#setting-up-an-automatic-update}

可以通过工作流配置自动更新。 有关更多信息，请参阅 [Campaign v8 文档](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/update-data.html?lang=zh-Hans){target="_blank"}。

## 执行批量更新 {#performing-a-mass-update}

若要执行手动更新，请右键单击选定的收件人以使用&#x200B;**[!UICONTROL Actions]**&#x200B;快捷菜单，或使用&#x200B;**[!UICONTROL Actions]**&#x200B;图标。

![](assets/s_ncs_user_action_icon.png)

有两种类型的更新：对一组收件人进行批量更新，以及在两个用户档案之间合并数据。 对于每个操作，都可使用助手配置更新。

### 大量更新 {#mass-update}

若要进行批量更新，请使用&#x200B;**[!UICONTROL Action > Mass update of selected lines...]**。 助手可帮助您配置和运行更新。

助理的第一步是指定要更新的字段。

助理的左侧部分显示可用字段列表。 使用&#x200B;**[!UICONTROL Find]**&#x200B;字段对这些字段进行搜索。 按&#x200B;**Enter**&#x200B;键浏览列表。 符合您所输入条件的字段名称会以粗体显示，如下所示。

双击要更新的字段以在助理的右侧部分显示它们。

![](assets/s_ncs_user_update_wizard01_1.png)

发生错误时，使用&#x200B;**[!UICONTROL Delete]**&#x200B;按钮从要更新的字段列表中删除字段。

选择或输入值，从而将其应用到需更新的用户档案。

![](assets/s_ncs_user_update_wizard01_12.png)

您可以单击&#x200B;**[!UICONTROL Distribution of values]**&#x200B;以显示当前文件夹中存在的收件人（不仅包括受更新影响的收件人）的选定字段值的分布情况。

![](assets/s_ncs_user_update_wizard01_2.png)

您可以定义筛选器以显示此窗口中的值分布，或修改当前文件夹以显示另一个文件夹中的值分布。 这些操作都是只读的，不会影响所定义更新的配置。

![](assets/s_ncs_user_update_wizard01_3.png)

关闭此窗口并单击&#x200B;**[!UICONTROL Next]**&#x200B;以显示第二个更新助理步骤。 在此步骤中，您可以通过单击&#x200B;**[!UICONTROL Start]**&#x200B;来启动更新。

![](assets/s_ncs_user_update_wizard01_4.png)

有关更新执行的信息显示在助理的上部。

**[!UICONTROL Stop]**&#x200B;允许您取消更新，但某些记录可能已更新，停止进程将不会取消这些更新。 进度条会显示目前操作的进度。

### 合并数据 {#merge-data}

Select **[!UICONTROL Merge selected lines...]**&#x200B;启动两个收件人配置文件的合并。 在选择选项之前，必须选择要合并的配置文件。 可使用助手配置和启动合并。

该助理显示要检索的用于在一个或其它源配置文件中完成的每个字段的值。 如果要合并的用户档案中的一个或多个字段具有不同的值，则它们将显示在&#x200B;**[!UICONTROL List of conflicts]**&#x200B;部分中。 您可使用列表下方的单选按钮来选择默认的用户档案，如以下示例所示：

![](assets/s_ncs_user_merge_wizard01_1.png)

单击&#x200B;**[!UICONTROL Compute]**&#x200B;显示您选择的结果。

![](assets/s_ncs_user_merge_wizard01_2.png)

检查窗口两个部分的&#x200B;**[!UICONTROL Result]**&#x200B;列，然后单击&#x200B;**[!UICONTROL Finish]**&#x200B;运行合并。

## 导出数据 {#exporting-data}

列表的内容可以导出。 要配置并执行导出：

1. 选择要导出的记录。
1. 右键单击并选择&#x200B;**[!UICONTROL Export...]**。

   ![](assets/s_ncs_user_export_list.png)

1. 然后选择要提取的数据。 默认情况下，会将显示的所有列都添加到输出列中。

   ![](assets/s_ncs_user_export_list_start.png)

   有关如何配置导出助理的详细信息，请参阅[此部分](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/data/import-export/import){target="_blank"}（Campaign v8文档）。

## 订阅服务 {#subscribing-to-a-service}

大多数情况下，收件人会通过专用的登陆页面订阅新闻稿，如[此部分](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/subscriptions-and-referrals/managing-subscriptions){target="_blank"}中所述。 但是，可以手动订阅服务（新闻稿或病毒式服务）的已过滤收件人的用户档案。 操作步骤：

1. 选择您想要订阅的收件人，然后单击鼠标右键。
1. 选择 **[!UICONTROL Actions > Subscribe selection to a service]**。

   ![](assets/s_ncs_user_selection_subscribe_service.png)

1. Select所需的服务，然后单击&#x200B;**[!UICONTROL Next]**：

   ![](assets/s_ncs_user_selection_subscribe_service_2.png)

   >[!NOTE]
   >
   >此编辑器允许您创建新服务：单击&#x200B;**[!UICONTROL Create]**&#x200B;按钮。

1. 您可以&#x200B;**[!UICONTROL Send a confirmation message]**&#x200B;给收件人。 可在链接到所选服务的订阅场景中配置此消息的內容。
1. 单击&#x200B;**[!UICONTROL Start]**&#x200B;按钮以运行订阅进程。

   ![](assets/s_ncs_user_selection_subscribe_service_3.png)

通过窗口的上半部分，您可以监视执行过程。 使用&#x200B;**[!UICONTROL Stop]**&#x200B;按钮可停止该进程。 但是，已处理的收件人将被订阅。

如果取消选中&#x200B;**[!UICONTROL Do not keep a trace of this job in the database]**&#x200B;选项，则可以选择（或创建）将存储此进程信息的执行文件夹。

要检查该流程，请转到此操作涉及的收件人配置文件上的&#x200B;**[!UICONTROL Subscriptions]**&#x200B;选项卡，或转到通过&#x200B;**[!UICONTROL Profiles and Targets > Services and Subscriptions]**&#x200B;节点访问的&#x200B;**[!UICONTROL Subscriptions]**&#x200B;选项卡。

![](assets/s_ncs_user_selection_subscribe_service_4.png)

>[!NOTE]
>
>如需有关创建和配置信息服务的详细信息，请参阅[此页面](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/send/subscriptions-and-referrals/managing-subscriptions){target="_blank"}。
