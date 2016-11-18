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
## 自定义小窗口
小窗口支持手势拖拽和点击切换功能。

## 自定义悬浮窗口
支持在小窗口叠加一层自定义view，个性化连麦。
```
//特性1：悬浮图层，用户可以在小窗口叠加自己的view，注意customViewLayer >rtcLayer,（option）
    _kit.customViewRect = CGRectMake(0.6, 0.6, 0.3, 0.3);
    _kit.customViewLayer = 5;
```

## 带美颜效果
对端发送过来的数据，只要设置了美颜效果，过来的视频数据也是带有美颜效果的。

