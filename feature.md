# 高级功能
## 纯语音连麦
只需要设置一个notWithVideo属性
```
@property (nonatomic, assign) BOOL notWithVideo;

```
## 节约带宽
可自定义视频发送比例，
```
    _kit.rtcSteamer.sendVideoRatio = 0.5；
```
## 小窗口拖拽和点击切换
小窗口支持手势拖拽和点击切换功能。

## 自定义悬浮窗口
支持在小窗口叠加一层自定义view，个性化连麦。
```
//特性1：悬浮图层，用户可以在小窗口叠加自己的view，注意customViewLayer >rtcLayer,（option）
    _kit.customViewRect = CGRectMake(0.6, 0.6, 0.3, 0.3);
    _kit.customViewLayer = 5;
```

## faceunity贴纸集成

# (由于商务风险，不携带鉴权证书，只有1500帧试用，需要完整鉴权证书，请联系faceunity，大客户需要试用，请联系金山云客服）

导入的库和头文件：
* framework/faceunity/libnama.a
* framework/faceunity/authpack.h
* framework/faceunity/funama.h
* framework/faceunity/FURenderer.h

导入的贴纸文件：
* framework/faceunity/*.bundle

贴纸滤镜文件：
* source/KSYFaceunityFilter.h/m

第一步：导入贴纸文件
```
NSArray * g_item_names = @[@"kitty.bundle",@"fox.bundle"];
KSYFaceunityFilter *faceUnityFilter = [[KSYFaceunityFilter alloc]initWithArray:g_item_names];
```
每个bundle文件对应一个贴纸文件，用bundle文件数组初始化KSYFaceunityFilter类即可。

第二步：选择贴纸
```
 faceUnityFilter.choosedIndex = 1;
```
index就是第一步操作里数组的index位置。

第三步：把贴纸滤镜加入到依赖链中，和其他美颜滤镜加入方式一致。
      
（具体使用参考demo）

## 商汤贴纸集成
# (由于商务风险，不携带鉴权证书，需要完整鉴权证书，请联系商汤，大客户需要试用，请联系金山云客服）
### 商汤的证书系列：
* Appid 商汤ID
* appKey 商汤Key
* SENSEME.lic 商汤证书
* 商汤库  类似framework/sense下的文件包

### 如何集成：
导入文件：
* 导入source/KSYSTFilter.h/m 文件。
* 导入商汤的文件包（一定要包含linsece）

示例代码:
（具体参见KSYRTCKitDemoVC的setupsense示例代码）
* 用Appid和appKey初始化KSYSTFilter
* 调用changeSticker更改贴纸。
* 设置KSYSTFilter滤镜。
```
[_kit setupFilter:_ksySTFitler];
_kit.curfilter = _ksySTFitler;
```

