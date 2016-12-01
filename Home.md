# 金山云连麦使用指南
##连麦主播模块图
![rtc](wiki/images/rtc.png)
```
（主播和观众连麦模式）
1.辅播从播放器切换过来.
2.辅播--RTP-->主播（音视频融合）-- RTMP-->观众。
3.主播--RTP-->辅播。

（主播和主播连麦模式）
1.主播B--RTP-->主播A（音视频融合）-- RTMP-->观众。
2.主播A--RTP-->主播B--RTMP-->观众。
```

当前支持一对一连麦，一对多连麦处于开发中。

##连麦客户使用流程图
![使用流程图](wiki/images/lianmai.png)


### 配置鉴权信息
具体参见[鉴权逻辑](auth)
### 发起注册
```
[_kit.rtcSteamer registerRTC];
```
### 配置音视频参数
具体参见[音视频参数](avparameter)
### 发起呼叫
remoteid就是对端指定的localid，依然可以在回调中得到错误码。
```
-(int) startCall:(NSString*) remoteid;
```
### 应答呼叫
会收到onincomingcall回调，建议收到该回调后应答，在回调中得到错误码。
```
[_kit.rtcSteamer answerCall];
```
### 连麦建立
具体渲染逻辑参见source目录下的kit类，连麦的视频都是带美颜效果的。

###连麦断开
```
[_kit.rtcSteamer stopCall];
```
### 反注册
注意，会销毁掉register时候生成的对象，建议放在dealloc函数。
```
[_kit.rtcSteamer unRegisterRTC];
```
### 拒绝连麦
```
[_kit.rtcSteamer rejectCall];

```
###高级功能
具体参看[连麦的高级功能](feature)

###注意事项：
```
1：双方都注册上才能进行连麦操作。
2：unRegisterRTC会析构掉所有的对象，如果在呼叫中，请一定在stopcall后调用。
3: 观众端发起的连麦请求时,推荐做VC跳转; 
```

