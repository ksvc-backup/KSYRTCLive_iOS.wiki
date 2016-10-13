用户可自定义丰富的回调函数
通过状态码，可以知道当前连麦的状态，而且对于一些复杂的回调,请使用kit类的回调。
##kit类的回调
### 1.1 连麦建立的回调
```
@property (nonatomic, copy)void (^onCallStart)(int status);
```
### 1.2 连麦停止的回调
```
@property (nonatomic, copy)void (^onCallStop)(int status);
```
##rtcstreamer的回调
### 2.1 注册完成的回调（没有默认回调）
```
@property (nonatomic, copy)void (^onRegister)(int status);
```
### 2.2 反注册完成的回调（没有默认回调）
```
@property (nonatomic, copy)void (^onUnRegister)(int status);
```
### 2.3 远端有呼叫到来的回调（没有默认回调）
```
@property (nonatomic, copy)void (^onCallInComing)(char* remoteURI);
```
-(void) defaultRtcVideoCallback:(CVPixelBufferRef)buf;
```
### 2.4 网络事件回调
监控网络事件，type==1为断网操作
```
@property (nonatomic, copy)void (^onEvent)(int type, void* detail);
```