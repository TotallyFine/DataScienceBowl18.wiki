## 语义分割(semantic segmentaion)的感受域、特征整合、通道关联性

### 感受域 (receptive field) 
在卷积神经网络CNN中，决定某一层输出结果中一个元素所对应的输入层的区域的大小，也即卷积核的大小，被称作感受野(也称感受域 receptive field)，这里是输入的panel而不是对应的原图的区域。

目前流行的物体识别方法都是围绕感受域来做文章的，如SSD Faster RCNN。如果feature map较小的话经过几次的卷积，那么后面的feature map上的一个元素的感受域很可能已经比前面的feature map大。

大的卷积核有着较大的感受域，但是其参数较多，小的卷积核可以有效地降低参数个数，但是其感受域较小。很多的网络第一个卷积层使用的都是7X7的卷积核心，stride=2，padding=3，channel=64.

这里再附上经过卷积后的feature map的尺寸公式：
```
⌊(H + 2*padding - dilation(kernel_size - 1) - 1) / 2 + 1⌋ 
```
⌊⌋为向下取整符号
![receptivefield](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/receptive_field.png?raw=true)

#### 空洞卷积
虽然空洞卷积可以快速增大卷积核的感受野，但是在卷积的过程中仍然会有信息丢失。

DeepLab v3模型改进了空间维度上的金字塔空洞池化方法(ASPP)，级联了多个空洞卷积结构,有很好的效果。

#### 大内核(Large Kernel)
语义分割问题需要同时解决两个问题，classfication和localization，将图像中的每一个物体精确分割出来，同时对每个物体进行分类。对于分类和定位这两个任务，CNN的结构有不同的区别。对于分割任务来说模型应该对图像的形状变换很敏感，能够对图片上的每一个像素分割。而分类来只需要得到属于哪一类的概率即可。

![largekernel](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/largekernel.png?raw=true)

使用大内核构建全局卷积网络，来实现对分割目标进行分类的任务(在分割任务中不能使用全连接层)，采用大内核的另一个原因是尽管ResNet等多种深层网络具有很大的感受野，但是有研究发现网络倾向于在一个小的多的区域来获得信息。

![vrf](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/vrf.png?raw=true)

为了解决这个问题可以设计一个使用Large Kernel的Global Convolutional Network

![gcn](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/gcn.png?raw=true)

并且为了提升物体边缘分割精度，提出Boundary Refinement

### 特征整合(Features ensembling)

#### 多尺度整合(Mutil-scale ensembling)

语义分割中常见的问题
 - 关系不匹配(Mismatched Relationship)。常见中存在着可视模式的共现。比如，飞机更可能在天上或者在跑道上，而不是在公路上。
 - 易混淆的类别(Confusion Categories)。许多类别有着高度相似的外表。
 - 不显眼的类别(Inconspicuous Classes)。场景中有任意尺寸的物体，小尺寸的物体难以被识别，但有时候对场景理解很重要。
 
这些大多数问题部分或者完全和上下文关系以及全局信息有关。

*PSPNet*

PSPNet就是为了整合不同区域的context来获取全局的context信息。

![pspnet](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/pspnet.jpg?raw=true)

PSPNet在训练的时候有很多的trick：
 - 产生(b)feature map(ResNet)的部分使用了空洞卷积(dilated convolution)
 - Pyramid Pooling Module中的conv都是1×1的卷积，这样为了减少维度和维持全局特征的权重
 - Pyramid Pooling Module中的pooling的数量以及尺寸都是可以调节的。
 - 上采样使用双线性插值
 - poly learning rate policy
 - 数据增广 random mirror， random resize(0.5-2)，random rotation(-10度到10度)，random Gaussian blur
 - 合适的batchsize
 - 辅助的loss2，这种思想也成为中级监督(intermediate supervision)

*FeatMap-Net*

![featmapnet](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/featmapnet.jpg?raw=true)

 - 图片先进行0.4, 0.8, 1.2的放缩
 - 前1-5conv block共享参数
 - 向上采样使用双线性插值
 
#### 多级整合

*RefineNet*
这个方法主要解决：多阶段的卷积池化会降低最后预测结果图片的尺寸，从而损失很多精细结构的信息。

现有的解决方法：
 - 反卷积作为上采样，但是不能恢复底层的特征，毕竟已经丢失了
 - 带孔卷积(Atrous Convolution),计算代价和存储代价较高
 - 利用中间层的特征
 
本文中作者主张所有层的特征都是有用的，高层特征有助于类别识别，底层特征有助于生成精细的边界。

![refinenet1](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/refinenet1.jpg?raw=true)

整个流程就是1/32的feature map输入RefineNet处理后和1/16的feature map再一起又输入一个RefineNet优化，这样的结构很类似于FPN。

![refinenet2](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/refinenet2.jpg?raw=true)

每个层级的refinenet都是可以调节的

![rcu](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/rcu.jpg?raw=true)

RCU:Residual Conv Unit

![mrf](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/mrf.jpg?raw=true)

Mutil_resolution Fusion

![crp](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/crp.jpg?raw=true)

在Chained Residual Pooling中
 - conv作为之后加和的权重
 - relu对接下来pooling的有效性很重要，而且使得模型对学习率的变化没那么敏感
 - 这个链式结构能从大范围区域上获取背景context

这个结构中大量使用了identity mapping这样的连接，无论长距离或者短距离的，这样的结构允许梯度从一个block直接向其他任一block传播，所以在学习的时候学习率没有设置好会很麻烦。


### 通道关联性 SE-Net
卷积神经使用局部感受域的思想融合空间信息和通道信息来提取包含信息的特征，有很多的工作聚焦于感受野、不同层次的特征融合。SE-Net关注特征的通道维度，对通道间的依赖关系进行建模，可以对特征逐通道调整，可以自适应调整各通道的特征响应值。

![seblock](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/seblock.png?raw=true)

SE Block的操作如下：
 - squeeze操作，将各通道的全局空间特征作为该通道的表示，形成一个通道描述符，使用全局平均池化来生成各通道的统计量。
 - excitation操作，学习对各通道的依赖程度，并根据依赖程度的不同对特征图进行调整，调整后就是SE Block的输出。实现需要有两个标准：1灵活，2能够学习一个非互斥的关系，因为可能多个通道都会对结果有影响，本文使用带sigmoig激活函数的门限机制来实现。为了限制模型复杂度并增强泛化能力，门限机制中使用bottleneck形式的两个全连接层，第一个FC层降维到1/r,r是超参数，文中是16,最后的sigmoid输出就是各通道的权重。根据输出的权重来调整特征的顺序，有助于增强特征的可分辨性。

前面层中的SE Block以类别无关(class agnostic)的方式增强可共享的底层表示的质量，越后面的层SE Block越来越类别相关，SE Block重新调整特征的益处可以在整个网络中积累。

![seres](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/seres.png?raw=true)



### 参考
[卷积神经网络中的感受野计算](https://zhuanlan.zhihu.com/p/26663577)

[A 2017 Guide to Semantic Segmentation with Deep Learning](http://blog.qure.ai/notes/semantic-segmentation-deep-learning-review)

[Large Kernel Matters论文地址](https://arxiv.org/abs/1703.02719)

[Large Kernel笔记](http://blog.csdn.net/zhangjunhit/article/details/74530596)

[图像语义分割之特征整合和结构预测](https://zhuanlan.zhihu.com/p/25515361?utm_source=wechat_session&utm_medium=social&from=singlemessage)

[caffee之learning rate policy](http://blog.csdn.net/jieleiping/article/details/59481843)

[SE-Net 详解](https://segmentfault.com/a/1190000011353862)

[SE-Net 论文地址](https://arxiv.org/abs/1709.01507)