---
title: 360/VR视频
description: 了解如何在Dynamic Media中使用和使用360和虚拟现实(VR)视频。
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
docset: aem65
feature: 360 VR Video
role: User, Admin
solution: Experience Manager, Experience Manager Assets
exl-id: 17e45464-3de4-40a8-b102-ccc9eaba92a3
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: d4b6216b-4a89-4ff0-8ac0-5a699ba23100
    internal-label: Images and videos
subfeature_v2:
  - id: b1c2c8dc-d13a-43c3-9c5b-efc536a708ca
    internal-label: 360 VR Video
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 5d7cffcc64b1f1d3ada2b96354c575e20b92766c
workflow-type: tm+mt
source-wordcount: '1175'
ht-degree: 0%
---
# 360/VR视频 {#vr-video}

360度视频同时记录每个方向的视图。 它们使用全方位相机或一系列相机来拍摄。 在平面显示器上播放期间，用户可控制视角；在移动设备上播放通常使用内置的陀螺仪控制。

Dynamic Media - Scene7模式包括对交付360个视频资产的本机支持。 默认情况下，查看或播放无需其他配置。 您可以使用标准视频扩展名(如.mp4、.mkv和.mov)来交付360视频。 最常见的编解码器是H.264。

本节介绍如何使用360/VR视频查看器渲染等矩形视频，以获得房间、属性、位置、景观、医疗程序等的沉浸式观看体验。

当前不支持空间音频；如果音频混入立体声，则平衡(L/R)不会随着用户改变相机视角而改变。

另请参阅[管理查看器预设](/help/assets/managing-viewer-presets.md)。

## 360视频概述 {#video-in-action}

Select [空间站360](https://s7d1.scene7.com/s7viewers/html5/Video360Viewer.html?asset=Viewers/space_station_360-AVS)打开浏览器窗口并观看360度视频。 要在视频播放过程中更改视角，请将鼠标指针拖动到新位置。

![360 — 视频样本，国际空间站漂浮在外太空及其后面的地球和太阳上。](assets/6_5_360videoiss_simplified.png)
来自空间站360*的*&#x200B;视频帧

## 360/VR视频和Adobe Premiere Pro {#vr-video-and-adobe-premiere-pro}

您可以使用Adobe Premiere Pro查看和编辑360/VR素材。 例如，可以添加徽标、文本、效果或过渡。

查看[编辑360/VR视频](https://helpx.adobe.com/cn/premiere/desktop/edit-projects/edit-vr-content/vr-editing-in-premiere.html)。

## 上传资产以用于360视频查看器 {#uploading-assets-for-use-with-the-video-viewer}

上传到Adobe Experience Manager的360个视频资源在资源页面上标记为&#x200B;**多媒体**，与普通视频资源类似。

![6_5_360video-selecttopreview](assets/6_5_360video-selecttopreview.png)
*在卡片视图中看到的已上传360视频资产。 该资产标记为多媒体。*

**上传资源以用于360视频查看器：**

1. 创建一个专用于您的360视频资产的文件夹。
1. [将自适应视频配置文件应用到文件夹](/help/assets/video-profiles.md#applying-a-video-profile-to-folders)。

   渲染360视频内容需要比标准非360视频内容更高的源视频和编码的呈现版本分辨率。

   您可以使用随Dynamic Media提供的标准自适应视频配置文件。 但是，它导致360视频质量比使用相同设置进行编码并使用非360视频查看器呈现的非360视频质量低。 因此，如果需要高品质360视频，请执行以下操作：

   * 理想情况下，您的原始的360视频内容应该具有以下分辨率之一：

     * 1080p - 1920 x 1080，称为全高清或全高清分辨率或
     * 2160p - 3840 x 2160，称为4k、UHD或超高清分辨率。 这种大屏幕分辨率通常出现在高端电视机和计算机显示器上。 2160p分辨率称为“4k”，因为宽度约为4000像素。 具体来说，它提供1080p像素的四倍。

   * [创建具有更高演绎版的自定义自适应视频配置文件](/help/assets/video-profiles.md#creating-a-video-encoding-profile-for-adaptive-streaming)。 例如，创建包含以下三个设置的自适应视频配置文件：

     * 宽度=自动；高度=720；比特率=2500 kbps
     * 宽度=自动；高度=1080；比特率=5000 kbps
     * 宽度=自动；高度=1440；比特率=6600 kbps

   * 在专门用于360个视频资产的文件夹中处理360个视频内容。

   这种做法对最终用户的网络和CPU提出了更高的要求。

1. [将视频上传到文件夹](/help/assets/managing-video-assets.md#upload-and-preview-video-assets)。

## 覆盖360个视频的默认纵横比  {#overriding-the-default-aspect-ratio-of-videos}

对于已上传的资产，要使其符合与360视频查看器一起使用的360视频资格，该资产的长宽比必须为2。

默认情况下，如果视频的长宽比（宽度/高度）为2.0，则Experience Manager会将视频检测为“360”。 如果您是管理员，可以通过在CRXDE Lite中设置可选的`s7video360AR`属性来覆盖默认纵横比设置2，具体方法如下：

* `/conf/global/settings/cloudconfigs/dmscene7/jcr:content`

  * **属性类型** — 双精度
  * **值** — 浮点宽高比，默认为2.0。

设置此属性后，它会在现有视频和新上传的视频中立即生效。

长宽比适用于资源详细信息页面和[Video 360 Media WCM组件](/help/assets/adding-dynamic-media-assets-to-pages.md#dynamic-media-components)的360个视频资源。

首先上传360个视频。

## 预览360视频 {#previewing-video}

您可以使用“预览”来查看向客户展示的360视频的外观。 这可以确保它按预期运行。

另请参阅[编辑查看器预设](/help/assets/managing-viewer-presets.md#editing-viewer-presets)。

如果对360视频满意，则可发布该视频。

请参阅[在网页上嵌入视频查看器或图像查看器](/help/assets/embed-code.md)。
查看[将URL链接到您的Web应用程序](/help/assets/linking-urls-to-yourwebapplication.md)。 如果您的交互式内容具有带相对URL的链接（例如指向Experience Manager Sites页面的链接），则基于URL的链接方法不可用。
请参阅[将Dynamic Media Assets添加到页面](/help/assets/adding-dynamic-media-assets-to-pages.md)。

**预览360视频：**

1. 在&#x200B;**[!UICONTROL Assets]**&#x200B;中，导航到您创建的现有360视频。 Select 360视频资源，以便您可以在预览模式下将其打开。

   ![6_5_360video-selecttopreview-1](assets/6_5_360video-selecttopreview-1.png)

   Select360视频资源，以便预览视频。

1. 在预览页面左上角附近，选择下拉列表，然后选择&#x200B;**[!UICONTROL 查看器]**。

   ![6_5_360video-preview-viewers](assets/6_5_360video-preview-viewers.png)

   从“查看器”列表中，选择&#x200B;**[!UICONTROL Video360_social]**，然后执行以下操作之一：

   * 如果要更改静态场景的视角，请将鼠标指针拖动到视频上。
   * 如果要开始播放，请Select视频的&#x200B;**[!UICONTROL 播放]**&#x200B;按钮。 要在播放视频时改变视角，请将鼠标指针拖动到视频上。

   ![在外层空间浮动的国际空间站屏幕截图，背景为地球和太阳&#x200B;](assets/6_5_360video-preview-video360-social.png)*360度视频截图。*

   * 从查看器列表中，选择&#x200B;**[!UICONTROL Video360VR]**。

     虚拟现实(VR)视频是用户使用虚拟现实头戴式耳机访问的沉浸式视频内容。 与普通视频一样，当视频使用360度摄像机进行录制或捕获时，您首先会创建VR视频。

   ![在外层空间浮动的国际空间站特写屏幕截图，背景中部分可见地球和太阳](assets/6_5_360video-preview-video360vr.png)
   *一个360 VR视频截图。*

1. 在预览页面的右上角附近，选择&#x200B;**[!UICONTROL 关闭]**。

## 发布360视频 {#publishing-video}

发布360视频以便使用。 发布360视频将激活URL和嵌入代码。 它还将360视频发布到Dynamic Media云，该云与CDN集成以实现可扩展的高性能交付。

有关如何发布360视频的详细信息，请参阅[发布Dynamic Media Assets](/help/assets/publishing-dynamicmedia-assets.md)。
另请参阅[在网页上嵌入视频查看器或图像查看器](/help/assets/embed-code.md)。
另请参阅[将URL链接到您的Web应用程序](/help/assets/linking-urls-to-yourwebapplication.md)。 如果您的交互式内容具有带相对URL的链接（例如指向Experience Manager Sites页面的链接），则基于URL的链接方法不可用。
另请参阅[将Dynamic Media Assets添加到页面](/help/assets/adding-dynamic-media-assets-to-pages.md)。
