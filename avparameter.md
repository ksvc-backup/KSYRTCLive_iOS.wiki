# 音频参数
```
//设置音频采样率
_kit.rtcSteamer.sampleRate = 44100;
```
# 视频参数
```
    //设置视频帧率
    _kit.rtcSteamer.videoFPS = 15;
    //设置发送给对端视频的宽高
    _kit.rtcSteamer.videoWidth = 360;
    _kit.rtcSteamer.videoHeight =480;
    //设置rtc传输的码率，单位为bits/second
    _kit.rtcSteamer.MaxBps = 256000;
```
# 小窗口和悬浮窗口参数（悬浮窗口可以不设置）
```
    _kit.winRect = CGRectMake(0.6, 0.6, 0.3, 0.3);//设置小窗口属性
    _kit.rtcLayer = 4;//设置小窗口图层，因为主版本占用了1~3，建议设置为4
    //特性1：悬浮图层，用户可以在小窗口叠加自己的view，注意customViewLayer >rtcLayer,（option）
    _kit.customViewRect = CGRectMake(0.6, 0.6, 0.3, 0.3);
    _kit.customViewLayer = 5;
    //设置小窗口显示是否自己
    _kit.selfInFront = YES;
```
# 日志参数
    _kit.rtcSteamer.openRtcLog = YES;//是否打开rtc的日志
    //支持日志导出
    _kit.rtcSteamer.sdkLogBlock = ^(NSString * message){
        NSLog(@"%@",message);
    };