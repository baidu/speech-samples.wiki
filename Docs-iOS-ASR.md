# 百度语音开放平台-iOS SDK文档

[TOC]

## 1. 概述
本文档是百度语音开放平台iOS SDK的用户指南，描述了`语音识别`、`语音唤醒`等相关接口的使用说明。

### 1.1 兼容性

类别 | 兼容范围 |
-------|-------|
系统 | 支持iOS 6.0及以上系统
架构 | armv7、arm64、i386、x86_64（模拟器架构暂不支持离线功能）
网络 | 支持移动网络、WIFI等网络环境
开发环境 | 工程内使用了LTO等优化选项，建议使用最新版本Xcode进行开发

### 1.2 资源占用描述

静态库占用:

SDK类型 | 静态库大小 | 二进制增量 | __TEXT增量|
-------|-------|-------|-------|
识别+唤醒|83.0M|1.9M|1.0M~1.2M|

资源占用：

资源名称 | 资源描述 | 资源大小 |
-------|-------|-------|
bds_easr_basic_model.dat|基础语言模型|2.3M|
bds_easr_input_model.dat|离线识别输入法模式语言模型|56.8M|
bds_easr_mfe_cmvn.dat|MFE CMVN文件|690Byte
bds_easr_mfe_dnn.dat | 基础资源文件，用于DNNMFE|39K
```
由于 BITCODE 开启会导致二进制文件体积增大，这部分会在 APPStore 发布时进行进一步编译优化，并不会引起最终文件的体积变化，故此处计算的是关闭 BITCODE 下的二进制增量。
```

## 2. 集成

### 2.1 语音识别&唤醒

#### 2.1.1 添加Framework

Framework | 描述 |
-------|-------|
libc++.tbd | 提供对C/C++特性支持
libz.1.2.5.tbd | 提供gzip支持
AudioToolbox | 提供录音和播放支持
AVFoundation | 提供录音和播放支持
CFNetwork | 提供对网络访问的支持
CoreLocation | 提供对获取设备地理位置的支持，以提高识别准确度
CoreTelephony | 提供对移动网络类型判断的支持
SystemConfiguration | 提供对网络状态检测的支持
GLKit | 内置识别控件所需

#### 2.1.2 添加头文件

##### 2.1.2.1 识别相关

如果只需要使用识别功能，只需要引入如下头文件：

```objc
#import "BDSEventManager.h"
#import "BDSASRDefines.h"
#import "BDSASRParameters.h"
```
##### 2.1.2.2 唤醒相关
如果需要使用离线唤醒功能，需要引入如下头文件：

```objc
#import "BDSWakeupDefines.h"
#import "BDSWakeupParameters.h"
```
##### 2.1.2.3 内置识别控件
如果需要使用内置识别控件，需要引入如下头文件：

```objc
#import "BDTheme.h"
#import "BDRecognizerViewParamsObject.h"
#import "BDRecognizerViewController.h"
#import "BDRecognizerViewDelegate.h"
```
#### 2.1.3 添加静态库
SDK提供的是静态库，开发者只需要将库文件拖入工程目录即可。对静态库有以下几点说明：

	1. 静态库采用lipo命令将armv7，arm64及模拟器Debug版的静态库合并成的一个通用的库文件，避免开发者在编译不同target时频繁替换的问题；
	2. 模拟器版本只支持在线识别，不支持离线识别及唤醒功能;

#### 2.1.4 添加所需资源

##### 2.1.4.1 提示音文件及识别控件所需主题文件

将开发包中BDSClientResource/ASR/BDSClientResources目录以“create folder references”方式添加到工程的资源Group中，**注意使用"create groups"方式添加不能生效**。

##### 2.1.4.2 离线识别及唤醒所需资源文件

将开发包中BDSClientResource/ASR/BDSClientEASRResources目录以"create groups"方式添加到工程目录下即可，资源文件说明如下：

文件名 | 说明
------- | -------
bds_license.dat | 离线临时授权文件
bds_easr_gramm.dat | 离线识别引擎语法模式所需语法文件，在开放平台编辑自定义语法文件
bds_easr_basic_model.dat | 基础资源文件，用于modelVAD、唤醒、离线语音识别语法模式
bds_easr_input_model.dat | 离线识别引擎输入法模式所需资源文件
bds_easr_wakeup_words.dat | 唤醒引擎所需唤醒词文件，在开放平台编辑自定义唤醒词
bds_easr_mfe_dnn.dat | 基础资源文件，用于DNNMFE、唤醒、离线语音识别语法模式
bds_easr_mfe_cmvn.dat | MFE CMVN文件,用于DNNMFE
bds_easr_dnn_wakeup_model.dat | 用于DNNWakeup的模型文件

## 3. 语音识别接口
语音识别包含数据上传接口和离在线识别接口，接口概述如下：

	1. 创建相关接口对象 (createEventManagerWithName:)
	2. 设置代理对象 (setDelegate:)
	3. 配置参数 (setParameter:forKey:)
	4. 发送预定义指令 (sendCommand:)
	5. 参数列表及相关预定义值可参考附录，或相关parameters头文件、defines头文件

### 3.1 识别接口

#### 3.1.1 在线识别代码示例
```objc
// 创建语音识别对象
self.asrEventManager = [BDSEventManager createEventManagerWithName:BDS_ASR_NAME];
// 设置语音识别代理
[self.asrEventManager setDelegate:self];
// 参数配置：在线身份验证
[self.asrEventManager setParameter:@[API_KEY, SECRET_KEY] forKey:BDS_ASR_API_SECRET_KEYS];
//设置 APPID
[self.asrEventManager setParameter:@"Your APPID" forKey:BDS_ASR_OFFLINE_APP_CODE];
// 发送指令：启动识别
[self.asrEventManager sendCommand:BDS_ASR_CMD_START];
```
#### 3.1.2 离在线并行识别代码示例
```objc
// 创建语音识别对象
self.asrEventManager = [BDSEventManager createEventManagerWithName:BDS_ASR_NAME];
// 设置语音识别代理
[self.asrEventManager setDelegate:self];
// 参数配置：在线身份验证
[self.asrEventManager setParameter:@[API_KEY, SECRET_KEY] forKey:BDS_ASR_API_SECRET_KEYS];
//设置 APPID
[self.asrEventManager setParameter:@"Your APPID" forKey:BDS_ASR_OFFLINE_APP_CODE];
// 参数设置：识别策略为离在线并行
[self.asrEventManager setParameter:@(EVR_STRATEGY_BOTH) forKey:BDS_ASR_STRATEGY];
// 参数设置：离线识别引擎类型
[self.asrEventManager setParameter:@(EVR_OFFLINE_ENGINE_GRAMMER) forKey:BDS_ASR_OFFLINE_ENGINE_TYPE];
// 参数配置：命令词引擎语法文件路径
[self.asrEventManager setParameter:@"命令词引擎语法文件路径" forKey:BDS_ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH];
// 参数配置：命令词引擎语言模型文件路径
[self.asrEventManager setParameter:@"命令词引擎语言模型文件路径" forKey:BDS_ASR_OFFLINE_ENGINE_DAT_FILE_PATH];
// 发送指令：加载离线引擎
[self.asrEventManager sendCommand:BDS_ASR_CMD_LOAD_ENGINE];
// 发送指令：启动识别
[self.asrEventManager sendCommand:BDS_ASR_CMD_START];
```
#### 3.1.3 识别功能代理
```objc
@protocol BDSClientASRDelegate<NSObject>
- (void)VoiceRecognitionClientWorkStatus:(int)workStatus obj:(id)aObj;
@end
```
#### 3.1.4 VAD

##### 3.1.4.1 ModelVAD
```objc
//获取VAD模型的路径
NSString *modelVAD_filepath = [[NSBundle mainBundle] pathForResource:@"bds_easr_basic_model" ofType:@"dat"];
//设置modelVAD的文件路径
[self.asrEventManager setParameter:modelVAD_filepath forKey:BDS_ASR_MODEL_VAD_DAT_FILE];
//设置ModelVAD可用
[self.asrEventManager setParameter:@(YES) forKey:BDS_ASR_ENABLE_MODEL_VAD];
```
##### 3.1.4.2 DNNMFE
```objc
NSString *mfe_dnn_filepath = [[NSBundle mainBundle] pathForResource:@"bds_easr_mfe_dnn" ofType:@"dat"];
//设置MFE模型文件
[self.asrEventManager setParameter:mfe_dnn_filepath forKey:BDS_ASR_MFE_DNN_DAT_FILE];
NSString *cmvn_dnn_filepath = [[NSBundle mainBundle] pathForResource:@"bds_easr_mfe_cmvn" ofType:@"dat"];
//设置MFE CMVN文件路径
[self.asrEventManager setParameter:cmvn_dnn_filepath forKey:BDS_ASR_MFE_CMVN_DAT_FILE];
```
## 4. 语音唤醒接口
语音唤醒为离线功能，需配置离线授权信息（临时授权文件或开放平台申请的APPID），加载唤醒所需语言模型文件，接口与语音识别接口相同。

### 4.1 代码示例
```objc
// 创建语音识别对象
self.wakeupEventManager = [BDSEventManager createEventManagerWithName:BDS_WAKEUP_NAME];
// 设置语音唤醒代理
[self.wakeupEventManager setDelegate:self];
// 参数配置：离线授权APPID
[self.wakeupEventManager setParameter:@"Your APPID" forKey:BDS_WAKEUP_APP_CODE];
// 参数配置：唤醒语言模型文件路径
[self.wakeupEventManager setParameter:@"唤醒语言模型文件路径" forKey:BDS_WAKEUP_DAT_FILE_PATH];
// 发送指令：加载语音唤醒引擎
[self.wakeupEventManager sendCommand:BDS_WP_CMD_LOAD_ENGINE];
//设置唤醒词文件路径
[self.asrEventManager setParameter:@"唤醒词文件路径" forKey:BDS_WAKEUP_WORDS_FIEL_PATH]
// 发送指令：启动唤醒
[self.wakeupEventManager sendCommand:BDS_WP_CMD_START];
```
### 4.2 唤醒功能回调接口
```objc
@protocol BDSClientWakeupDelegate<NSObject>
- (void)WakeupClientWorkStatus:(int)workStatus obj:(id)aObj;
@end
```
### 4.3 唤醒辅助识别说明
如需要唤醒后立刻进行识别，为保证不丢音，启动语音识别前请添加如下配置，获取录音缓存：

```objc
[self.asrEventManager setParameter:@(YES) forKey:BDS_ASR_NEED_CACHE_AUDIO];
```
## 5. 功能说明

### 5.1 语音识别音频数据源配置

目前SDK支持三种音频数据源。说明如下：

音频数据源 | 优先级 | 说明
------- | ------- | -------
文件输入 | 高 | 16K采样率、单声道PCM格式音频文件
输入流 | 中 | 用以支持外接音源，如车载录音机
本地录音机 | 低 | 手机设备内置录音功能
> 1. 默认使用本地录音机，如设置过文件或输入流相关参数，将其置空即可恢复为默认设置；
> 2. 录音模块运行时，切换数据源不生效；
> 3. 多模块共享录音模块，重复设置会产生覆盖；

### 5.2 语音识别端点检测
端点检测，即自动检测音频输入的起始点和结束点，目前SDK支持两种端点检测方式。说明如下：

识别策略 | 说明
------- | -------
ModelVAD | 检测更加精准，抗噪能力强，响应速度较慢
DNN | 提供基础检测功能，性能高，响应速度快
> 使用ModelVAD、DNN需通过参数配置开启该功能，并配置相应资源文件（基础资源文件）

### 5.3 语音识别策略
目前SDK支持两种识别策略。说明如下：

识别策略 | 说明
------- | -------
在线识别 | 识别请求发至语音服务器进行解析
并行模式 | 离在线识别同时进行，取第一个返回的识别结果

### 5.4 引擎验证方法
在线识别与唤醒都需要进行相关验证后方可使用：

引擎类型 | 验证方法
--------- | ---------
在线识别 | 开放平台使用API/SECRET KEY + APPID进行验证，内部版本使用PID（Product ID）
离线识别 | 测试可以使用临时授权文件，正式版本请移除临时授权文件，使用APPID进行验证
唤醒引擎 | 与离线识别验证方法一致

### 5.5 唤醒引擎说明
> 唤醒引擎，需要配置所需**语言模型文件（基础资源文件）**及开放平台导出的自定义**唤醒词文件**，配置后加载引擎，即可进行开始唤醒。需要注意的是，唤醒引擎开启后会保持录音机为启动状态，用户说出正确的唤醒词后会触发唤醒，通过相关回调反馈给应用程序。

### 5.6 唤醒&识别
使用唤醒的一种需求场景是唤醒后立刻识别，以唤醒词为**百度一下**举例，用户可能的输入为**百度一下，北京天气怎么样？**如果开发者需要对该种场景进行支持，请按如下操作：

> 1. 正确配置唤醒引擎，语言模型文件及唤醒词文件，并加载引擎；
> 2. 开启唤醒，接收用户语音输入；
> 3. 在唤醒的唤醒词触发回调中，配置BDS_ASR_NEED_CACHE_AUDIO为YES到识别引擎，正常识别请将该值设为NO；
> 4. 调用识别引擎开启识别过程；

### 5.7 语音识别中的AudioSession
> 识别SDK默认会将AudioSession的Category设置为AVAudioSessionCategoryPlayAndRecord，并在必要的时候调用setActive接口对外部音频进行打断及恢复，如果开发者不希望SDK对AudioSession进行操作，可以通过参数配置接口，把BDS_ASR_DISABLE_AUDIO_OPERATION对应的value设置为YES，即可屏蔽SDK内部的操作。需要注意的是，SDK仍会对Category进行设置，只是屏蔽了setActive接口的调用，开发者可根据需求自行配置。

## 6. 附录

### 6.1 语音识别

#### 6.1.1 预定义命令

语音识别目前支持的命令如下：

命令 | 功能描述
------- | -------
BDS_ASR_CMD_START | 启动识别
BDS_ASR_CMD_STOP | 结束语音输入，等待识别完成
BDS_ASR_CMD_CANCEL | 取消本次识别
BDS_ASR_CMD_LOAD_ENGINE | 加载离线引擎，如使用离线识别，在启动识别前需调用此命令
BDS_ASR_CMD_UNLOAD_ENGINE | 卸载离线引擎，如改变离线配置参数，需重新加载离线引擎

#### 6.1.2 识别状态
语音识别回调状态如下：

识别状态 | 返回值说明 | 功能描述
------- | ------- | -------
EVoiceRecognitionClientWorkStatusStartWorkIng | nil | 识别工作开始，开始采集及处理数据
EVoiceRecognitionClientWorkStatusStart | nil | 检测到用户开始说话
EVoiceRecognitionClientWorkStatusEnd | nil | 本地声音采集结束结束，等待识别结果返回并结束录音
EVoiceRecognitionClientWorkStatusNewRecordData | NSData-原始音频数据 | 录音数据回调
EVoiceRecognitionClientWorkStatusFlushData | NSDictionary-中间结果 | 连续上屏
EVoiceRecognitionClientWorkStatusFinish | NSDictionary-最终识别结果 | 语音识别功能完成，服务器返回正确结果
EVoiceRecognitionClientWorkStatusMeterLevel | NSNumber:int-当前音量 | 当前音量回调
EVoiceRecognitionClientWorkStatusCancel | nil | 用户取消
EVoiceRecognitionClientWorkStatusError | NSError-错误信息 | 发生错误
EVoiceRecognitionClientWorkStatusLoaded | nil | 离线引擎加载完成
EVoiceRecognitionClientWorkStatusUnLoaded | nil | 离线引擎卸载完成
EVoiceRecognitionClientWorkStatusChunkThirdData | NSData | CHUNK: 识别结果中的第三方数据
EVoiceRecognitionClientWorkStatusChunkNlu | NSData | CHUNK: 识别结果中的语义结果
EVoiceRecognitionClientWorkStatusChunkEnd | NSString | CHUNK: 识别过程结束
EVoiceRecognitionClientWorkStatusFeedback | NSString | Feedback: 识别过程反馈的打点数据
EVoiceRecognitionClientWorkStatusRecorderEnd | nil | 录音机关闭，页面跳转需检测此时间，规避状态条 (iOS)
EVoiceRecognitionClientWorkStatusLongSpeechEnd | nil | 长语音结束状态

#### 6.1.3 参数说明

通过配置不同的参数，语音识别提供丰富的功能，说明如下：

##### 6.1.3.1 在线引擎身份验证

参数名称 | 说明
------- | -------
BDS_ASR_API_SECRET_KEYS | 开放平台设置API_KEY and SECRET_KEY
BDS_ASR_PRODUCT_ID | 内部产品设置产品ID

##### 6.1.3.2 离线引擎身份验证

参数名称 | 说明
------- | -------
BDS_ASR_OFFLINE_LICENSE_FILE_PATH | 离线授权文件路径
BDS_ASR_OFFLINE_APP_CODE | 离线授权所需APPCODE（APPID），<br>如使用该方式进行正式授权，请移除临时授权文件

##### 6.1.3.3 识别器参数配置

参数名称 | 说明
------- | -------
BDS_ASR_SAMPLE_RATE | 设置录音采样率，自动模式根据当前网络情况自行调整
BDS_ASR_STRATEGY | 语音识别策略
BDS_ASR_LANGUAGE | 设置识别语言
BDS_ASR_ENABLE_NLU | 开启语义解析，将返回包含语义的json串
BDS_ASR_DISABLE_PUNCTUATION | 关闭输出标点
BDS_ASR_ENABLE_LOCAL_VAD | 是否需要对录音数据进行端点检测，如果关闭，请同时关闭服务端提前返回
BDS_ASR_ENABLE_EARLY_RETURN | 服务端开启提前返回，即允许服务端在未收到客户端发送的结束标志前提前结束识别过程
BDS_ASR_ENABLE_MODEL_VAD | 是否使用ModelVAD，打开需配置资源文件参数
BDS_ASR_MODEL_VAD_DAT_FILE | ModelVAD所需资源文件路径
BDS_ASR_VAD_ENABLE_LONG_PRESS | 设置VAD模式为长按（特殊情况设置）
BDS_ASR_MFE_DNN_DAT_FILE | 设置MFE模型文件
BDS_ASR_MFE_CMVN_DAT_FILE | 设置MFE CMVN文件路径
BDS_ASR_MFE_MAX_WAIT_DURATION | 设置DNNMFE最大等待语音时间（高级参数，不建议给开发者开放）
BDS_ASR_MFE_MAX_SPEECH_PAUSE | 设置DNNMFE切分门限（高级参数，不建议给开发者开放）
BDS_ASR_ENABLE_LONG_SPEECH | 是否启用长语音识别

##### 6.1.3.4 音频相关

参数名称 | 说明
------- | -------
BDS_ASR_AUDIO_FILE_PATH | 设置音频文件路径（数据源）
BDS_ASR_AUDIO_INPUT_STREAM | 设置音频输入流（数据源）
BDS_ASR_PLAY_TONE | 识别提示音设置，需添加相应声音文件，可替换
BDS_ASR_DISABLE_AUDIO_OPERATION | 屏蔽SDK内部设置AudioSession的Active状态

##### 6.1.3.5 日志级别

参数名称 | 说明
------- | -------
BDS_ASR_DEBUG_LOG_LEVEL | 指定调试日志级别

##### 6.1.3.6 离线识别相关

参数名称 | 说明
------- | -------
BDS_ASR_OFFLINE_ENGINE_TYPE | 离线识别引擎类型
BDS_ASR_OFFLINE_ENGINE_DAT_FILE_PATH | 离线识别资源文件路径
BDS_ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH | 离线识别语法文件路径
BDS_ASR_OFFLINE_ENGINE_GRAMMER_SLOT | 语法模式离线语法槽，使用该参数更新离线语法文件

##### 6.1.3.7 唤醒后立刻识别相关

参数名称 | 说明
------- | -------
BDS_ASR_OFFLINE_ENGINE_WAKEUP_WORDS_FILE_PATH | 唤醒词文件路径，使用了唤醒并使用离线语法识别的情况下需要设置，其他情况请忽略该参数
BDS_ASR_OFFLINE_ENGINE_TRIGGERED_WAKEUP_WORD | 当前触发唤醒词，唤醒后立即调用识别的情况下配置，其他情况请忽略该参数
BDS_ASR_NEED_CACHE_AUDIO | 唤醒后立刻进行识别需开启该参数，其他情况请忽略该参数

##### 6.1.3.8 服务端配置相关

参数名称 | 说明
------- | -------
BDS_ASR_SERVER_URL | 设置服务器地址
BDS_ASR_BROWSER_USER_AGENT | 设置浏览器标识(Http request header)，资源返回时会根据UA适配

### 6.2 语音唤醒

#### 6.2.1 预定义命令

语音唤醒目前支持的命令如下：

命令 | 功能描述
------- | -------
BDS_WP_CMD_START | 启动唤醒
BDS_WP_CMD_STOP | 关闭唤醒，释放内存需调用卸载命令
BDS_WP_CMD_LOAD_ENGINE | 加载唤醒引擎
BDS_WP_CMD_UNLOAD_ENGINE | 卸载唤醒引擎，如改变了引擎参数，请重新加载

#### 6.2.2 唤醒状态

唤醒状态 | 返回值说明 | 功能描述
------- | ------- | -------
EWakeupEngineWorkStatusStarted | nil | 引擎开始工作
EWakeupEngineWorkStatusStopped | nil | 引擎关闭完成
EWakeupEngineWorkStatusLoaded | nil | 唤醒引擎加载完成
EWakeupEngineWorkStatusUnLoaded | nil | 唤醒引擎卸载完成
EWakeupEngineWorkStatusTriggered | NSString-唤醒词 | 命中唤醒词
EWakeupEngineWorkStatusError | NSError-错误信息 | 引擎发生错误

#### 6.2.3 参数说明
为使唤醒引擎正常工作，开发者需了解以下参数：

##### 6.2.3.1 基本配置

参数名称 | 说明
------- | -------
BDS_WAKEUP_WORDS_FILE_PATH | 唤醒词文件路径，从开放平台获取该文件
BDS_WAKEUP_DAT_FILE_PATH | 唤醒引擎模型文件路径
BDS_WAKEUP_APP_CODE | 离线正式授权所需APPCODE，即APPID
BDS_WAKEUP_LICENSE_FILE_PATH | 离线授权文件路径，正式授权需移除该文件
BDS_WAKEUP_WORK_QUEUE | 指定SDK工作队列

##### 6.2.3.2 音频相关:

音频相关的参数与识别引擎共享，如同时使用，只需配置一次

参数名称 | 说明
------- | -------
BDS_WAKEUP_AUDIO_FILE_PATH | 设置音频文件路径（数据源）
BDS_WAKEUP_AUDIO_INPUT_STREAM | 设置音频输入流（数据源）
BDS_WAKEUP_DISABLE_AUDIO_OPERATION | 屏蔽SDK内部设置AudioSession的Active状态

#### 6.2.4 错误码说明

##### 6.2.4.1 识别过程中服务器返回错误状态:

错误码 | 说明
------- | -------
-3001 | 协议参数错误
-3002 | 识别过程出错
-3003 | 没有找到匹配结果
-3004 | PID设置错误
-3005 | 声音质量不符合要求
-3006 | 语音录入过长

##### 6.2.4.2 离线引擎错误状态:

错误码 | 说明
------- | -------
10001 | 离线引擎异常
10002 | 没有授权文件license
10003 | 授权文件license无效
10004 | 设置的参数失败
10005 | 引擎没有被初始化
10006 | dat模型文件不可用
10007 | grammar文件无效
10008 | 引擎重置失败
10009 | 引擎初始化失败
10010 | 引擎释放失败
10011 | 引擎不被支持
10012 | 离线识别失败

##### 6.2.4.3 录音设备错误状态

错误码 | 说明
------- | -------
655361 | 录音设备异常
655362 | 无录音权限
655363 | 录音设备不可用
655364 | 录音中断

##### 6.2.4.4 网络错误状态

错误码 | 说明
------- | -------
1966081 | 网络意外出错
1966082 | 网络不可用
1966085 | 无效的PID
2031617 | 网络请求超时