具体的错误码可以参考KSYRTCStreamer.h的KSYRTCResult。
## 注册的错误码
由于涉及创建，鉴权，初始化，信令注册多个过程，注册错误码被单列出来。
```
//创建RTC错误码
 KSYRTC_Create_ErrorFatal = 601,
 KSYRTC_Create_ErrorUnknown = 602,
 KSYRTC_Create_ErrorInvalidParam = 603,
 KSYRTC_Create_ErrorSDKFail = 604,
 KSYRTC_Create_ErrorNotSupport = 605,
 KSYRTC_Create_ErrorInvalidState = 606,
 KSYRTC_Create_ErrorLackOfResource = 607,
//鉴权错误码
 KSYRTC_AUTH_HTTPFail = 611,----http错误，可能是网络不通
 KSYRTC_AUTH_SerializationFail = 612,---返回内容出错
 KSYRTC_AUTH_Status_NotOK = 613,---返回状态不为OK
//初始化错误码
 KSYRTC_Init_ErrorFatal = 621,
 KSYRTC_Init_ErrorUnknown = 622,
 KSYRTC_Init_ErrorInvalidParam = 623,
 KSYRTC_Init_ErrorSDKFail = 624,
 KSYRTC_Init_ErrorNotSupport = 625,
 KSYRTC_Init_ErrorInvalidState = 626,
 KSYRTC_Init_ErrorLackOfResource = 627,
//注册错误码
 KSYRTC_Register_ErrorFatal = 631,
 KSYRTC_Register_ErrorUnknown = 632,
 KSYRTC_Register_ErrorInvalidParam = 633,
 KSYRTC_Register_ErrorSDKFail = 634,
 KSYRTC_Register_ErrorNotSupport = 635,
 KSYRTC_Register_ErrorInvalidState = 636,
 KSYRTC_Register_ErrorLackOfResource = 637,
```
## 除注册外的其他错误码
```
 KSYRTCErrorNone = 0,            ---  成功
 KSYRTCErrorFatal = -1,          ---  致命错误，
 KSYRTCErrorUnknown = -2,        ---  未知错误，
 KSYRTCErrorInvalidParam = -3,   ---  输入参数错误
 KSYRTCErrorSDKFail = -4,        ---  SDK内部错误
 KSYRTCErrorNotSupport = -5,     ---  不支持此调用
 KSYRTCErrorInvalidState = -6,   ---  内部状态错误
```

## 呼叫的错误码

连麦使用SIP协议，常见状态及错误码如下:

* 数值	含义	msg1
* 100	Trying, in calling, no response yet	中间状态，无需处理
* 180	Ringing, in calling, destination user received INVITE	中间状态，无需处理
* 200	OK, everything go well	成功
* 400	Bad request. The request is illegal.	失败
* 404	NOT Found, the destination user is not existed.	失败
* 408	Request timeout, could not find the destination in time.	失败
* 420	Bad extension, the destination user is not online	失败
* 477	Send fail, socket error, the network is disconnected.	失败
* 486	Busy Here, the callee is busy	失败
* 500	Server internal error	失败
* 504	Server timeout	失败