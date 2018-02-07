## FPN笔记

### 背景
这篇论文出现的最近的模型没有使用金字塔feature map中的所有feature，因为这样计算量比较大，文中提出了对feature map的最大应用，这篇文章将FPN作为Faster-RCNN的基础模块在COCO上取得了第一的成绩。
在一个大的范围内识别物体是一个较难的事情（因为有些物体是较大的，有些物体是较小的），这样在每一层的不同尺寸feature map上扫描每一个位置进行物体检测是很有必要的。
### 几种金字塔结构

![pyramid structure](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/several_pyramid_structure.png?raw=true)

 - Featurized image pyramids 将一张图片缩放到不同的尺寸，在每一个尺寸上进行检测，是传统的解决思路，具有一定意义的尺度不变性。
 - Single feature map 传统的CNN，利用最高层的feature map进行检测
 - Pyramidal feature heiarchy CNN中利用不同层级的feature map进行检测
  - Feature Pyramid NetWork FPN利用了不同层级的feature map，并且从高层携带信息到底层，再分层进行预测。
 - 所有的金字塔结构都有的优势是其产生的特征每一层都是语义信息加强的，包括高分辨率的底层。
 
对图像金字塔每一层都进行处理的话有很大的局限性，运算耗时增加，内存也会不够，几乎无法训练，因此Faster RCNN没有使用featurized image pyramids

当然，CNN计算的时候本身就存在多级特征feature map，且不同层的特征图的尺寸不同，形似金字塔结构。结构上虽然不错，但是前后层之间由于不同深度的影响，语义信息差距太大，主要是高分辨率的底层很难有代表性的检测能力（学习到的特征比较基础，比如只是简单的边缘等）。

### 应用
论文中先是在Faster RCNN中使用，当然也可以用在instance segmentation proposals

### 自下而上 Bottom-up pathway
特征图经过卷积运算，通常是越来越小的，也有一些特征层的输出和原来一样，成为相同网络阶段（same network stage）。作者在CNN前馈的时候使用的是ResNet，使用每一个阶段的最后一个残差块结构的特征激活输出。将这些残差块模块输出表示为{C2, C3, C4, C5}，对应于conv2 conv3 conv4 conv5的输出，conv1因为内存占用没有包含在内，他们具有{4, 8, 16, 32}的像素步长（一个像素对应原来图片的区域的边长）

### 自下而上与横向连接 Top-down pathway and lateral connections

![top-down]()



### 参考
参考了 [Feature Pyramid Networks for Object Detection 论文笔记 ](http://blog.csdn.net/jesse_mx/article/details/54588085)

[论文地址](https://arxiv.org/pdf/1612.03144.pdf)