# aimit
![image](https://github.com/wukongxuetang/aimit/blob/main/logo.png)
Make a professional light gun at the lowest cost and pay less or no IQ tax! ! ! ! ! ! ! ! If you question the professionalism of this project, you can leave a message to raise your doubts ! 用最低的成本制作专业光枪，少交或者不交智商税！ 如果你质疑该项目的专业度，可以留言提出质疑点，并提出市面上已有方案在绝对定位算法和光斑追踪上技术优越性！

 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/product.jpg)
## 项目简介
本项目是基于esp32s3强大的内核处理能力以及DVP驱动能力，蓝牙hid以及原生usb接口，通过高帧速摄像头模组的采集（120fps）处理（89fps），自建双光斑防丢点定位以及四点唯一标码算法。对识别光斑进行绝对定位算法处理后，实现蓝牙鼠标手柄以及有线手柄的驱动，适配windows系统，mac系统，安卓系统的鼠标驱动，方便直接在系统中进行鼠标类游戏操作。
并在上面基础上，利用T宝上最容易获得的材料制作一把不错的游戏光枪，用于游戏的操作测试。

## 项目背景
很多游戏爱好者都有一个光枪类游戏的爱好，也经常在网上看到一些光枪diy的资料，基本上都是开源的，这点对小白是友好的，但受限于开源硬件的限制，造成没有动手能力基本上无法复刻的局面。 （甚至有点能力的就把开源的归结成自己的功劳，违背了开源精神，非常鄙视）

常见的市面上光枪diy方案为4类，一类是以wii摄像头为主题的方案，利用wii摄像头可以捕捉四个光点的能力，结合atmega32u4内置usb hid驱动能力实现，但该产品有一个弊端，就是视觉小，只有33度，对于大屏幕和投影完全无解，使用8倍插值实现1024*768分辨率，最关键是该摄像头是由美国LEE破解后发布的，github上有一些类库，但没有官方的资料，产品都是wii手柄拆机件，如果使用原有的封装体，则需要自己拆焊，如果使用内部芯片，底部qfn封装，焊接不易。另外有一款dfrobot的红外摄像头直接引出了IIC（内部也是wii摄像头），价格接近200，可惜也下架了。该方案商业项目出于挣一笔是一笔的思路进行，300元左右的售价，妥妥懒人缴学费。

第二类为视觉方案，采用红外摄像头配合激光器，在电脑上利用opencv的强大处理能力进行识别，然后进行矫正定位，软件功能强大，能实现激光器模式的光枪和arcuo标码模式的光枪方案。这个方案在一些打靶方案和展厅方案中比较常见，但需要有电脑的支持，当然如果不考虑电脑的成本，软件开发是一次性的支出。红外摄像头改装和激光器的配置成本大概200元左右。缺陷就是自己要适配自己的系统，windows和mac的软件兼容肯定不同。该方案需要软件编程能力对于diyer并不友好。

第三类为单片机陀螺仪方案，该方案有空中鼠标延伸而来。该方案简单易实现，arduino的案例到处都是，如果只是简单玩玩，尚可，最大的问题就是累积漂移，玩过一段时间，光标就对不准了，需要不时进行居中定位来纠偏，是很多新手入门的选择。

第四类就是单片机FPGA方案，利用单片机与fpga的强大图像处理能力，使用单片机驱动摄像头进行图像采集与光斑识别等进行直接处理，现在很多单片机都有很强的处理能力，比如stm32h7系列，k230系列，esp32p4系列，还有包括一些譬如荔枝派，香蕉派，泰山派，实战派等产品。此类产品的实现一般需要有强大的嵌入式开发能力，要熟悉硬件制作与嵌入式代码开发，适合项目级别产品制作，stm32h7等还好入门一些，linux方面如果不熟悉，虚拟机搞定，项目树配置就已经头很大了（说实话这东西完全搞定了，处理速度还不如鼠标sensor的能力，当然了，鼠标sensor的分辨率比较小，也不排除后期迭代后的性能更强）。

悟空学堂从2012年开始进入交互领域，一直为展厅和科技馆提供交互方面的技术方案，在产品开发方面积累了大量的实际开发经验，目前结合上面痛点和单片机发展技术决定独立开发一款比较友好的方案，使用手边比较常用的硬件，配合arduino友好比较容易入门的特点，结合对各类摄像头模组的驱动实现，开发了一款通电即用的产品模组，引出触发引脚，使用内置嵌入式调试，让光枪游戏梦可以快速实现，关键是尽量降低成本，使用嘉立创EDA就可以打板制作（特此声明：本人对嘉立创EDA不熟，需要继续学习，后面原理图是完整的，pcb部分只将芯片和轮廓进行了设置，没有连线部分，可以自己调整布线）。
    
## 项目实现
目前方案固件已经实现的部分：
1，支持2点光枪方案（wii光条模式）但加入了光斑防丢算法 
2，四点定位i模式，可以实现投影类型的交互操作，不局限于光枪游戏
3，目前市面上四个光点的游戏驱动模式 
4，头追模式 
5，使用自己开发的摄像头芯片和驱动，实现89FPS图像解析能力
6，使用m12镜头座，方便自己更换镜头
7，所有参数可以通过内置界面进行调整
8，最关键的是可以看到回传的画面，对于设置是可见的。
    
## 硬件与原理图
 1，摄像头模组14*22mm（去掉定位桩，实际大小14mm*14mm，0.5mmfpc18p）
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/sensor.jpg)
 
 这个模组还比较小，自带m12镜头，对大屏幕和投影画面都是友好的，不会出现捕捉不到的情况
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/sensorSize.png)
 
2，摄像头模组引脚定义
![image](https://github.com/wukongxuetang/aimit/blob/main/images/sensorfpc.png)

3，esp32s3与摄像头模组的连接
esp32s3主控板使用esp32s3-mini-1u，或esp32s3-wroom-1u N4R2版本，这两个版本使用的主芯片为esp32s3FH4R2

esp32s3模组               摄像头模组
GPIO1-----------------------SCL
GPIO2-----------------------SDA
GPIO4-----------------------XCLK
GPIO5-----------------------Y9
GPIO6-----------------------Y8
GPIO7-----------------------Y7
GPIO8-----------------------Y6
GPIO9-----------------------Y5
GPIO10----------------------Y4
GPIO11----------------------Y3
GPIO12----------------------Y2
GPIO13----------------------HREF
GPIO14----------------------VSYNC
GPIO15----------------------PCLK
GPIO16----------------------RESET
GPIO17----------------------PWDN

其他功能按键对应
GPIO21         输出，接继电器控制伸缩电磁铁实现后座力
GPIO38         连接ws2812幻彩灯
GPIO0          烧录接口，并作为左键使用
GPIO18         作为右键使用
GPIO39         ESC按键或者配置为手柄功能键
GPIO40         ENTER或者配置为手柄功能键
GPIO41         Z键或者配置为手柄功能键
GPIO42         TAB或者配置为手柄功能键

4，参考成品模组（根据选购的枪体进行主控板设计，也可以使用最小主控板方案）
最小主控板（引出6个按键，前面4个，背面2个，引出后座力继电器控制接口，可以自己扩展）
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/board.png)

## 组装流程
1，枪壳的前面正好可以嵌入摄像头，A,如果是外部固定，模组带有两个固定桩，在前面圆的轮廓中间需要开两个槽，底部开14mm圆孔或者根据排线座子开方孔，方便从外面直接固定摄像头，B,如果是内部嵌入，底部开14mm圆孔就可以从里面把摄像头推出来（内部有塑料固定立柱之类的可能要剪掉）
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/header.jpg)
 
2，摄像头与排线连接主控板后从枪壳中间已有的位置布置好
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/putin.jpg)
 
3，将控制板嵌入枪体的效果
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/init.jpg)
 
4，摄像头与控制板嵌入后枪体的效果
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/front.jpg)
 
5，两节18650电池盒嵌入枪体给主控板供电
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/10860.jpg)
 
6，在电脑，电视屏幕上边沿（下边缘也可以）布置两个850nm的定位灯，并测量屏幕的长宽尺寸（不用怀疑，该项目与分辨率无关，是自适应的。屏幕小分辨率高，dpi密度大，电视和投影画面大分辨率对应后dpi并不高）
市面上不都是4个光点的吗？那么请问你考虑过200寸屏幕和整面墙的打靶游戏吗，固件中自创的双点定位技术，就算丢一个点也没有问题，并能给出距离，旋转角，坐标
支持市面上4个光点的模式吗？两个点的方案都没有问题，当然可以了，串口发指令就可以切换了，除了双点光枪模式，四点光枪模式，还支持投影四点定位模式，头追模式
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/2led.jpg)
 
7，通电后，用手机搜索热点aimitSpot1234567形式,后面数字不同，密码：wkxt0329，登陆后，浏览器进入192.168.4.1配置页面，可以看到摄像头回传的画面，然后根据内部参数进行设置，详细配置手册会在附件中另外提供
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/webserver.jpg)
 
8，如果是使用蓝牙鼠标键盘模式，（上面页面中开启ble键鼠），电脑右下角蓝牙图标，选择添加蓝牙设备
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/ble.png)
 
  ![image](https://github.com/wukongxuetang/aimit/blob/main/images/add.png)
  
没错，此时你已经可以控制鼠标了，只有游戏嘛，鼠标能玩的都可以玩
如果你更高了内置驱动为蓝牙触控屏模式，或者蓝牙手柄模式，可以在下面地址进行效果测试
安卓设备也支持，但安卓模式下是自动适配成触控屏模式的，其他模式无效。
http://www.wukongxuetang.com/hidtest.html
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/test.png)
 

## 配套购买链接
1，摄像头模组购买连接
https://item.taobao.com/item.htm?id=1105410139758&skuId=6332225454648
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/sensor.jpg)

2，自己制作时使用ESP32-S3-WROOM-1U N4R2版本购买连接(切记是N4R2版本)
不是其他版本不行，是目前放出的固件支持这个最低配置的版本，高版本比如N16R8之类使用的PSRAM不同，固件没有放出。如果你有这方面需求，比如测试通过，想以产品方式对外销售，可联系商业合作，可提供代烧录服务。
https://s.taobao.com/search?page=1&q=ESP32-S3-WROOM-1U%20N4R2&tab=all

3，如果你不想自己制作也可以直接购买（最小主控板，方便各种嵌入）
https://item.taobao.com/item.htm?id=1106601282698
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/wireLess.png)

4，FPC18P购买连接
https://s.taobao.com/search?page=1&q=0.5mm%20fpc1​​8p%20%E7%BF%BB%E7%9B%96%E4%B8%8B%E6%8E%A5&tab=all

5，光枪diy用的外壳
https://s.taobao.com/search?page=1&q=switch2%E4%BD%93%E6%84%9F%E6%9E%AA

6，电池盒购买连接
https://s.taobao.com/search?page=1&q=18650%E7%94%B5%E6%B1%A0%E7%9B%92%202%E8%8A%82

## 软件代码
主控固件(https://github.com/wukongxuetang/aimit)
如页面中固件还没有提供，请等待修复（项目逐步完善中）
烧录方式参考内部说明（常见es32s3 bin文件烧录方式）

## 注意事项
* esp32cam项目中摄像头帧速不足以实现上面的效果（采集延时问题）此项目模组为工业相机bayer格式
* fpc线蓝色部分在上面，排线触点在下面插入排座后固定
* 硬件方案开源，但考虑一些不良人因素，固件闭源
* 主控板没有加入锂电池充放电部分，项目中可自己添加，或者直接购买5v锂电池充放电模块
* 可能会有测试出没有发现的bug，如果遇到请反馈（当然不一定是bug，算是留言会解答）
* 可扫描加入以下QQ群（aimit交互），群号1072591368，谢绝骚扰
 ![image](https://github.com/wukongxuetang/aimit/blob/main/images/qq.jpg)

## 其他
项目为CC BY-NC-SA 4.0开发协议，打板请预留AIMIT标识，项目未经商用许可，不可商用**
