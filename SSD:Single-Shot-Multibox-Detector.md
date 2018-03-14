## SSD:Single Shot MultiBox Detector

### Abstract
使用单一神经网络对物体进行检测，将bbox的输出空间分散到一系列不同尺度和比例的default boxes中，在预测的时候对于每个default boxes中产生物体输出概率并对bboxes进行调整来符合物体的形状。并且网络是从不同的尺度的特征上进行预测，对不同尺度的物体效果都比较好。SSD没有proposal的过程，整个计算在同一个网络之中，这使得SSD容易训练。且与需要proposal的网络相比，SSD的效果也很好。

### Introduction
这篇论文介绍了一种不需要对features或者pixel重新进行采样的方法，并且和之前的方法同样高效。通过去proposal的过程来提升预测速度。这篇论文并不是第一次做这种方法，但是通过一些改进使得效果很好。改进在于：

 - 使用小的卷积核去预测物体的类别和bboxes中的坐标位置
 - 使用separate predictors用于对不同比例的特征进行检测
 - 在多层级的feature map上进行预测（重点！）

SSD输出bboxes的类别分数和坐标。

![fig1](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/fig1.png?raw=true)

### The Single Shot Detecotr(SSD)
本节描述网络以及训练方法。

**Model**

SSD基于一种产生固定的bbox集合和其中物体的类别概率，使用非极大值抑制来产生最终的结果。网络的开始是VGG16去掉最后的分类层（这里称为truncated base network）,其他部分如下

1. Multi-scale feature maps 

添加不同尺寸的Extra Feature Layers。

2. Convolutional predictors for detection 

每个Extra Feature Layers的输出都接入最后的Detection Layer。对于一个m×n，p channel的feature map，使用一个3×3×p的*小型卷积核*产生一个类别的score。在预测和default bbox之间的偏移量时，YOLO使用的是全连接网络而不是卷积神经网络，这里也是一样。

3. Default boxes and aspect ratios

对feature map上的每一个格子(cell)，产生三个不同比例的bboxes，他们以卷积的风格覆盖在feature map上，所以每个bbox对于cell都是固定的。对于k个给定的位置（cell），计算c个类别的score和四个相对于default box的偏差（offest），所以最终每个位置有(c+4)×k个filter，对于一个m×n的feature map一共有m×n×k×(c+4)个filter

![fig2](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/Fig2.png?raw=true)

**Training**

训练SSD和那些需要region proposal的区别在于，ground truth需要和每个固定输出对应起来，一旦这个过程建立，loss function和back propagation就可以端到端的建立起来。训练还包括以下的注意事项：

1. Matching strategy

在训练的时候需要确定哪一个default box对应于一个ground truth，这样才能正确训练网络。对于每个ground truth，挑选IOU超过0.5的那些box。

2. Training objective

SSD training objective 源于MultiBox objective，但是可以进行对多类检测。用Lloc来代表localization loss，用Lconf来表示confidence loss即预测为某一类的概率的loss。于是总的loss可以被表示为

L(x, c, l, g) = 1/N(Lconf(x, c) + alph×Lloc(x,l,g))

N是匹配上的default boxes，如果N为0,那么loss为0。x表示对于第p个类第i个default box和第j个ground truth之间是否对应，x的取值为{0,1}。localization loss是预测出来的box和ground truth之间的Smooth L1 loss。Loc Loss 的计算如下。

![loc_loss](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/loc_loss.png?raw=true)

Confidence Loss计算如下。权重项alph在进行交叉验证的时候可以设置成1。

![conf_loss](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/conf_loss.png?raw=true)

3. Choosing scales and aspect ratios for default boxes

有些人通过对图片进行放缩来检测图中不同尺寸的物体，这里通过对不同尺度的feature map进行提取bboxes，这样高效。

不同层级的feature map一般对应着原图中不同大小的区域，但是在SSD框架中不需要人工进行对应，因为default boxes的位置和大小都是固定的。aspect ratio宽高比 宽:高，scale 缩放比，这里是box在原图上的比例。选择合适的default box和合适的feature map是一个开放性的问题，对不同的情况有不同的选择。

4. Hard negative mining

在匹配过后许多的default box都会变成negative，这样会导致正例和反例的比例不平衡，所以对反例进行采样，取confidence loss最高的一个，使得negatives:positives = 3:1,这样可以更块拟合，loss下降更平稳。

5. Data augmentation

为了检测不同尺寸物体时的鲁棒性更高，每一个用于训练的图片都进行随机采样:
 - 使用整个原始图片
 - 采样得到和物体(ground truth)的IOU为0.1, 0.3, 0.5, 0.7, 0.9的patch
 - 随机使用一个patch
每个采样到的patch是原图尺寸的[0.1, 1]，aspect ratio在1/2 2之间。如果采样到了ground truth之间的重合部分，但是重合部分的中心是在patch里面就保留否则去掉。采样过后每一个patch都被resize到固定的size，并且有0.5的几率filp，还对图片做一些亮度上的处理。

### Model analysis

![analysis](https://github.com/TotallyFine/DataScienceBowl18/blob/master/data/pic/anylize.png?raw=true)

**Base Network**
 - 使用VGG16,将最后的fc6 fc7变成卷积层
 - 使用atrous算法来填补空洞。3×3卷积，后面使用空洞卷积
 - initial learning rate : 0.001 
 - momentum : 0.9
 - weight decay : 0.0005
 - batch size : 32

**Data augmentation is crucial**
上文提到的数据增强方法相当于是对图片进行了局部放大的操作。为了实现对应的缩小的操作，来产生更多尺寸更小的训练样本。（这一部分没看懂）把图片随机放到放大十六倍的画布上，画布上充满了mean value，然后进行采样。

当然除了数据增强来进行对小物体的检测效果，设计更号的aspect ratio也是另一个方法。

**Atrous is faster**

**More default box shape is better**
使用1/2,2 与1/3,3 aspect ratio都可以提升效果。

**More output feature map is better**
如果只使用最后一层进行检测效果会很差。SSD没有ROI Pooling，就是依靠不同层级的feature map来实现与Faster RCNN同样的效果的。