---
title: 在Dynamic Media中优化图像质量的最佳实践
description: 了解在Dynamic Media中优化图像质量的最佳实践
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
feature: Asset Management
role: User, Admin
solution: Experience Manager, Experience Manager Assets
exl-id: 30038003-e307-46d1-b5f9-624d98a672a7
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: 7d2b2ec8-499c-5434-9ffd-9218cd71f683
    internal-label: Asset Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 65d084d16fde8600a9561cd94c84c8a78d9b4258
workflow-type: tm+mt
source-wordcount: '1451'
ht-degree: 5%
---
# 在Dynamic Media中优化图像质量的最佳实践 {#best-practices-for-optimizing-the-quality-of-your-images}

由于影响渲染可接受结果的因素很多，因此优化图像质量可能是一个耗时的过程。 结果部分具有主观性，因为个人对图像质量的看法不同。 结构化测试至关重要。

Adobe Experience Manager包含100多条Dynamic Media图像投放命令，可用于调整和优化图像和渲染结果。 以下准则可帮助您使用一些基本命令和最佳实践来简化流程并快速获得良好结果。

## 图像格式(`&fmt=`)的最佳实践 {#best-practices-for-image-format-fmt}

* JPG或PNG是提供高品质且大小和重量可控的图像的最佳选择。
* 如果未在URL中提供任何格式命令，则Dynamic Media图像投放默认为JPG进行投放。
* JPG按10:1的比例压缩，通常生成的图像文件较小。 PNG压缩的比例约为2:1，除非图像有时具有白色背景。 但是，PNG文件通常比JPEG中的大。
* JPG使用有损压缩，这意味着压缩期间会丢弃图片元素（像素）。 另一方面，PNG使用无损压缩。
* JPG压缩照片图像时通常比具有锐边和对比度的合成图像更加逼真。
* 如果图像包含透明度，请使用PNG，因为JPG不支持透明度。

作为图像格式的最佳实践，请从最常见的设置`&fmt=JPG`开始。

## 图像大小的最佳实践 {#best-practices-for-image-size}

动态减小图像大小是最常见的任务之一。 它涉及指定大小，以及（可选）使用哪种缩减取样模式来缩减图像。

* 要调整图像大小，请使用`&wid=<value>`和`&hei=<value>`。 这些参数会根据纵横比自动设置图像宽度。
* 使用`&resMode=<value>`控制用于缩减像素采样的算法。 从`&resMode=sharp2`开始。 此值可提供最佳图像质量。 使用缩减像素采样`value=bilin`的速度较快，但通常会导致出现锯齿伪像。

作为调整图像大小的最佳实践，请使用`&wid=<value>&hei=<value>&resMode=sharp2`。`&hei=<value>&resMode=sharp2`

## 图像锐化的最佳实践 {#best-practices-for-image-sharpening}

图像锐化是控制网站上图像的最复杂方面，其中会发生许多问题。 要详细了解锐化和USM在Experience Manager中的工作方式，请参阅以下有用资源：

最佳实践白皮书[在Adobe Dynamic Media Classic中锐化图像](/help/assets/assets/sharpening_images.pdf)也适用于Experience Manager。

<!--
To be reviewed and updated: Broken link.
See also [Sharpening an image with unsharp mask](https://helpx.adobe.com/photoshop/atv/cs6-tutorials/sharpening-an-image-with-unsharp-mask.html).
-->

使用Experience Manager，您可以在摄取和/或交付过程中锐化图像。 但是，通常您应仅使用一种方法来锐化图像，而不是同时使用这两种方法来锐化。 使用URL在投放时锐化图像通常可提供最佳结果。

可以使用两种图像锐化方法：

* 使用`&op_sharpen`进行简单锐化。 它会在动态调整大小后对图像的最终视图应用基本锐化。 但是，此方法不可由用户配置。 仅在必要时使用&amp;op_sharpen。
* 使用`&op_USM`进行钝化蒙版。 它应用了行业标准锐化滤镜USM。 遵循以下准则，使用钝化蒙版来锐化图像。 USM锐化允许您控制以下三个参数：

  * `&op_sharpen=amount,radius,threshold`

    * **[!UICONTROL *数量&#x200B;*]**（0-5，效果强度。）
    * **[!UICONTROL *半径&#x200B;*]**（0-250，围绕锐化对象绘制的“锐化线”的宽度，以像素为单位。）

    请注意，参数`radius`和`amount`具有相反的效果。 您可以通过增加`amount`来补偿减少`radius`。 半径允许更细的控制，因为较低的值仅锐化边缘像素，而较高的值锐化较宽范围的像素。

    * **[!UICONTROL *阈值&#x200B;*]**（0-255，效果敏感度。）

          此参数确定锐化的像素与周围区域必须有多大的不同，才会被视为边缘像素，而滤镜会锐化这些像素。 **[!UICONTROL threshold]**&#x200B;参数有助于避免过度锐化颜色相似的区域，如肤色。 例如，阈值为12时，会忽略肤色亮度的细微变化，以避免添加“杂色”，同时仍会为高对比度区域添加边缘对比度，如睫毛与皮肤相遇的地方。
      
      有关如何设置这三个参数的更多信息（包括要与过滤器一起使用的最佳实践），请参阅以下资源：

      有关锐化图像的Experience Manager帮助主题。

      最佳实践白皮书[在Adobe Dynamic Media Classic中锐化图像](/help/assets/assets/sharpening_images.pdf)。

    * Experience Manager还允许您控制第四个参数：单色(0,1)。 此参数确定是使用值0分别将钝化蒙版应用于每个颜色组件，还是使用值1将钝化蒙版应用于图像亮度/强度。

作为最佳实践，请从钝化蒙版半径参数开始。 可以开始使用的Radius设置如下：

* **[!UICONTROL 网站]** - 0.2-0.3像素
* **[!UICONTROL 照片打印(250-300 ppi)]** - 0.3-0.5像素
* **[!UICONTROL 胶印打印(266-300 ppi)]** - 0.7-1.0像素
* **[!UICONTROL 画布打印(150 ppi)]** - 1.5-2.0像素

逐渐将数量从1.75增加到4。 如果锐化仍不是所需的结果，请以小数增量增加半径，然后再次将数量从1.75设置为4。 根据需要重复执行上述步骤。

将单色参数设置保留为0。

### JPEG压缩的最佳实践(`&qlt=`) {#best-practices-for-jpeg-compression-qlt}

* 此参数可控制JPG编码质量。 较高的值意味着较高质量的图像但文件大小较大；或者，较低的值意味着较低质量的图像但文件大小较小。 此参数的范围为0至100。
* 要优化质量，请勿将参数值设置为100。 设置90或95与100之间的差异几乎不可感知，但100却不必要地增加了图像文件的大小。 因此，要优化质量但避免图像文件过大，请将`qlt=`值设置为90或95。
* 若要针对较小的图像文件大小进行优化，但使图像质量保持在可接受的级别，请将`qlt=`值设置为80。 值低于70到75会导致图像质量显着下降。
* 最佳做法是将`qlt=`值设置为85。
* 正在将色度标志与`qlt=`一起使用。

  * `qlt=`参数具有第二个设置，允许您使用值`,1`打开RGB色度缩减像素采样，或使用值`,0`关闭。
  * 在关闭RGB色度缩减像素采样(`,0`)后开始。 此设置通常可以获得更好的图像质量，尤其是对于具有大量锐边和对比度的合成图像。

作为JPG压缩的最佳实践，请使用`&qlt=85,0`。

## JPEG大小调整的最佳实践(`&jpegSize=`) {#best-practices-for-jpeg-sizing-jpegsize}

jpegSize是一个非常有用的参数。 使用它可保证图像不超过特定大小。 此参数用于交付给内存有限的设备。

* 此参数设置为千字节(`jpegSize=&lt;size_in_kilobytes&gt;`)。 它定义图像投放允许的最大大小。
* 使用`&jpegSize=`与JPG压缩参数`&qlt=`交互。 如果具有指定JPG压缩参数(`&qlt=`)的JPG响应未超过jpegSize值，则图像将按定义返回`&qlt=`。 否则，`&qlt=`将逐渐减小，直到图像符合允许的最大尺寸，或者直到系统确定它不能符合并返回错误。

如果您要将JPG图像传送到内存有限的设备，最佳做法是设置`&jpegSize=`并添加参数`&qlt=`。

## 最佳实践摘要 {#best-practices-summary}

为了达到较高的图像质量和较小的文件大小，最好从以下参数组合开始：

`fmt=jpg&qlt=85,0&resMode=sharp2&op_usm=1.75,0.3,2,0`

在大多数情况下，这种设置组合会产生卓越的结果。

如果图像需要进一步优化，请从设置为0.2或0.3的半径开始逐步微调锐化（钝化蒙版）参数。 然后，逐渐将数量从1.75增加到最大值4（相当于Adobe Photoshop中的400%）。 检查是否达到了预期效果。

如果锐化结果仍然不令人满意，请以小数增量增加半径。 对于每增加一个小数，将数量重新调整为1.75，然后逐渐增加到4。 重复此过程，直到获得所需的结果。 虽然上述价值是创意工作室已经验证的方法，但您可以从其他价值开始，并遵循其他方法。 评价结果是否满意是一个主观问题，需要进行结构化的评价。

在实验过程中，以下一般建议有助于进一步优化您的工作流：

* 直接使用URL实时测试不同的参数。
* 作为最佳实践，请记住，您可以将Dynamic Media图像服务命令分组到图像预设中。 图像预设是一组具有自定义预设名称（如`$thumb_low$`和`&product_high$`）的URL命令宏。 URL路径中的自定义预设名称将调用这些预设。 此功能可帮助您管理网站上图像不同使用模式的命令和质量设置，并缩短URL的总长度。
* Experience Manager还提供了更高级的方法来调整图像质量，例如在摄取时应用锐化。 对于有选项可调整和优化渲染结果的高级用例，[Adobe Professional Services](https://business.adobe.com/cn/customers/consulting-services/main.html)可以帮助您使用自定义的insight和最佳实践。
