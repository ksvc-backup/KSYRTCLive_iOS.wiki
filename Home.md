## 金山云连麦接入指南

## 重要声明

从2017年6月起，金山云自研连麦不再开放给普通用户使用。请使用其他连麦方案。

给您造成的不便，深表歉意！

---

### 1.名词解释
* 主播：正在直播的人。
* 辅播：希望和主播连麦的观众。
* 观众：除了辅播的其他人。

### 2. 了解我们的特点
[KSYRTCLive](https://github.com/ksvc/KSYRTCLive_iOS)只提供底层连麦功能，开发者可以自由选择如何集成并使用。

选择我们的原因：

* 主播和辅播之间声音图像均无延迟，采用最先进的RTP实时协议。
* 全美颜，主播和辅播之间都是美颜过的，连麦无压力。
* 高保真的音频体验。
* 多场景支持，主播和主播，主播和辅播，辅播和辅播，都是支持的。
* 高度定制化，可以自定义对方的显示框大小，甚至可以放一个相框上去，只有你想不到，没有做不到。

不过要注意下面几个基本原（da）则（ken）：

* 需要连麦的双方都需要[鉴权](auth)。
* 连麦的双方都有一个唯一id+公司名，鉴权时候需要用到，千万别重复了。
* 连麦双方必须都注册上才能够连麦，推荐的方式是主播注册成功，辅播发起呼叫前注册。
* 停止连麦后，还要反注册掉才行。
* 本sdk依赖[libksygpulive推流主版本](https://github.com/ksvc/KSYLive_iOS),具体依赖哪个版本可以参看[releasenote](https://github.com/ksvc/KSYLive_iOS/releases).
* 当前支持一对一连麦，一对多连麦处于开发中。

### 3. 连麦场景
![场景图](wiki/images/rtc3.jpg)

#### 3.1主播和观众连麦模式

  *  主播注册上，开始直播。
  *  有观众需要连麦，发起请求，通过业务服务器发给主播。(业务逻辑，本sdk不提供）
  *  主播同意，通过业务服务器告诉观众。(业务逻辑，本sdk不提供）
  *  观众秒变辅播，主要这里需要关闭播放器，启动本sdk。（程序员搞不定这事？）
  *  辅播注册，辅播发起呼叫。（这时候主播发起也可以，需要再发IM通知）
  *  主播接听，开始连麦，其他观众也可能实时看到。
  *  其中一方挂断。
  *  任何一方不在连麦，反注册掉。

#### 3.2 主播和主播连麦模式
  *  主播A注册上，开始直播。
  *  主播B需要连麦，发起请求，通过业务服务器发给主播。(业务逻辑，本sdk不提供）
  *  主播A同意，通过业务服务器告诉主播B。(业务逻辑，本sdk不提供）
  *  主播B秒变辅播,开始注册，辅播发起呼叫。（这时候主播A发起也可以，需要再发IM通知）
  *  主播接听，开始连麦，其他观众也可能实时看到。
  *  其中一方挂断。
  *  任何一方不在连麦，反注册掉。 

### 4. 集成代码解析（采集＋推流＋连麦）（点了star的可以看）
#### 4.1 采集
 - 参数设置：
```
(void) setCaptureCfg {
_kit.capPreset = [self.presetCfgView capResolution];//分辨率
_kit.videoFPS  = [self.presetCfgView frameRate];／／帧率
_kit.cameraPosition = [self.presetCfgView cameraPos];／／摄像头位置}
```
 - 美颜设置：
 
```
(void) onFilterChange:(id)sender{
    [_kit setupRtcFilter:self.ksyFilterView.curFilter];}
```
 - 启停预览
```
    [_kit startPreview:self.view];
    [_kit stopPreview];
```

 - 开启闪光灯，摄像头切换等参看demo

#### 4.2 推流

 - 参数设置：
```
(void) setStreamerCfg {
    if (_presetCfgView){
        _streamerBase.videoCodec       = [_presetCfgView videoCodec];//视频编码格式
        _streamerBase.videoInitBitrate = [_presetCfgView videoKbps]／／init码率
        _streamerBase.videoMaxBitrate  = [_presetCfgView videoKbps];／／最大码率
        _streamerBase.videoMinBitrate  = 0; //最小码率
        _streamerBase.audiokBPS        = [_presetCfgView audioKbps];／／音频码率
        _streamerBase.videoFPS         = [_presetCfgView frameRate];／／视频帧率
        _hostURL = [NSURL URLWithString:[_presetCfgView hostUrl]];／／推流地址
    }
```
 - 启停推流：
```
     [_streamerBase startStream:self.hostURL];
     [_kit.streamerBase stopStream];
```
#### 4.3 连麦
* 连麦流程图
![使用流程图](wiki/images/lianmai.jpg)
* 参数设置
```
 - (void) setStreamerKitCfg {
       //设置鉴权信息
    _kit.rtcClient.authString = nil;//设置ak/sk鉴权信息,本demo从testAppServer取，客户请从自己的appserver获取。
    //设置音频属性
    _kit.rtcClient.sampleRate = 44100;//设置音频采样率，暂时不支持调节
    //设置视频属性
    _kit.rtcClient.videoFPS = 15; //设置视频帧率
    _kit.rtcClient.videoWidth = 360;//设置视频的宽高，和当前分辨率相关,注意一定要保持16:9
    _kit.rtcClient.videoHeight = 640;
    _kit.rtcClient.MaxBps = 256000;//设置rtc传输的最大码率,如果推流卡顿，可以设置该参数
    //设置小窗口属性
    _kit.winRect = CGRectMake(0.6, 0.6, 0.3, 0.3);//设置小窗口属性
    _kit.rtcLayer = 4;//设置小窗口图层，因为主版本占用了1~3，建议设置为4
    
    //特性1：悬浮图层，用户可以在小窗口叠加自己的view，注意customViewLayer >rtcLayer,（option）
    _kit.customViewRect = CGRectMake(0.6, 0.6, 0.3, 0.3);
    _kit.customViewLayer = 5;

     _kit.rtcClient.onRegister= ^(int status)｛｝//注册回调
     _kit.rtcClient.onUnRegister= ^(int status){｝//反注册回调
     _kit.rtcClient.onCallInComing =^(char* remoteURI){}//呼叫到来回调
      _kit.onCallStart =^(int status){}//建立连接回调
      _kit.onCallStop = ^(int status){}//停止连接回调
    }
```
* 注册
```
[_kit.rtcSteamer registerRTC];
```
* 发起呼叫
```
-(int) startCall:(NSString*) remoteid;
```
* 应答呼叫
```
[_kit.rtcSteamer answerCall];
```
* 停止呼叫
```
[_kit.rtcSteamer stopCall];
```
* 反注册
```
[_kit.rtcSteamer unRegisterRTC];
```
* 拒绝连麦
```
[_kit.rtcSteamer rejectCall];
```
* 打开log
* KSYRTCClient类
* /*
*  @abstract 是否打开RTC的日志
*  */
* @property (nonatomic, assign) BOOL openRtcLog;

### 5. 主播侧音视频融合图
![rtc](wiki/images/rtc.png)

* 视频发送：
```
   KSYGPUCamera（视频采集）－》KSYGPUFilter(美颜滤镜）－》KSYRTCStreamer(连麦模块）－》辅播
```
* 视频接收：
```
  辅播 －》KSYRTCStreamer(连麦模块）－－－－－－－－－－－－》
                                                      KSYRTCFilter(融合模块）－－》观众`
  KSYGPUCamera（视频采集）－》KSYGPUFilter(美颜滤镜）－－》
```
* 音频发送：
```
   KSYAudioCapture（音频采集）－》回音消除模块－》KSYRTCStreamer(连麦模块）－》辅播
```
* 音频接收：
```
   辅播 －》KSYRTCStreamer(连麦模块）－－》
                                       KSYAudioMixer(混音模块）－－》观众
   KSYAudioCapture（音频采集）－－－－－－》
```

### 6. 高级功能
具体参看[连麦的高级功能](feature)

