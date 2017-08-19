# 百度语音识别跨平台Android SDK3.0 接口规范
百度语音识别跨平台Android SDK3.0 基于Android SDK2.1 接口定义，将与平台无关的业务抽取出来独立

## 1. 标准接口-基于Android操作系统语音识别框架
接口文档完全见：http://yuyin.baidu.com/docs/asr “离在线语音识别 Android SDK”

## 2. 通用接口
通用接口以**事件**为媒介。可以通过输入事件控制引擎，并监听引擎的输出事件解析出结果或中间状态。

### 1.0 示例
#### 1.0 语音识别
```java
        // ########### 识别功能 ###########
        // 1) 通过工厂创建语音识别的事件管理器
        EventManager asr = EventManagerFactory.create(this, "asr"); //
        
        // 2) 注册输出事件的监听器
        asr.registerListener(new EventListener() {
            @Override
            public void onEvent(String name, String params, byte[] data, int offset, int length) {
                if(name.equals(SpeechConstant.CALLBACK_EVENT_ASR_READY)){
                    // 引擎就绪，可以说话，一般在收到此事件后通过UI通知用户可以说话了
                }
                if(name.equals(SpeechConstant.CALLBACK_EVENT_ASR_FINISH)){
                    // 识别结束
                }
                // ... 支持的输出事件和事件支持的事件参数见“输出事件”一节
            }
        });
        
        // 3.1) 发送开始事件（可以通过键值对数组控制识别方式）
        HashMap map = new HashMap();
        { // a. 设置在线相关参数
            map.put(SpeechConstant.APP_KEY, your key); // 从语音开放平台取得的key；内部产品使用从语音技术部接口人申请的key。
            map.put(SpeechConstant.SECRET, your secret); // 从语音开放平台取得的secret
            map.put(SpeechConstant.DECODER, 0); // 0:在线 2.离在线融合(在线优先)
            map.put(SpeechConstant.PID, your pid); // 设置用于在线识别认证的项目编号，已经开放的PID见“输入事件”一节
            map.put(SpeechConstant.URL, SpeechConstant.URL_NEW); // （内部接口）   已经申请pid的项目需要设置此地址.URL_NEW：https://vse.baidu.com/v2；URL_OLD：https://vse.baidu.com/echo.fcgi;缺省默认值为URL_OLD.
			map.put(SpeechConstant.DEC_TYPE, decType);	// （内部接口）  标识新老服务协议。1：新协议；0：老协议。DEC_TYPE与URL配对使用，缺省默认值为0.
        }
       ｛ // b. 设置离线相关参数
            map.put(SpeechConstant.ASR_OFFLINE_ENGINE_LICENSE_FILE_PATH, your license); // 设置离线识别以及唤醒功能的授权文件，请联系百度语音技术部接口人申请
            map.put(SpeechConstant.ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH, "/sdcard/easr/kws_carlife_nlp_v4.txt.bin"); // 设置离线语法文件路径，语法与产品需求有关，若无法满足需求请联系百度语音的接口人
            //设置模型文件路径 // （内部接口）  
            map.put(SpeechConstant.ASR_OFFLINE_ENGINE_DAT_FILE_PATH, "assets:///bds_offline_gramm_lm.dat"); // （内部接口）  
         
        ｝

         //设置离线槽信息
         JSONObject  json = new JSONObject();
	   json.put("name", new JSONArray().put("王自强").put("叶问")).put("appname", new JSONArray().put("手百").put("度秘"));		
	   map.put(SpeechConstant.SLOT_DATA, json.toString());
         //加载离线引擎，使用离线识别时使用，请在整个离线识别任务结束之后卸载离线引擎 // （内部接口）
         asr.send(SpeechConstant.ASR_KWS_LOAD_ENGINE,new JSONObject(map).toString()); //
    	 //开始识别
         asr.send(SpeechConstant.ASR_START, new JSONObject(map).toString(), null, 0, 0); // 通过asr.start这个事件通知引擎开始识别
        
        // 3.2) 发送停止录音事件，提前结束录音等待识别结果
        asr.send(SpeechConstant.ASR_STOP, null, null, 0, 0);
        asr.send(SpeechConstant.ASR_KWS_UNLOAD_ENGINE, null, null, 0, 0); //
        
        // 3.3) 取消本次识别，取消后将立即停止不会返回识别结果
        asr.send(SpeechConstant.ASR_CANCEL, null, null, 0, 0);
        asr.send(SpeechConstant.ASR_KWS_UNLOAD_ENGINE, null, null, 0, 0); //
```
#### 2.1.2 语音唤醒
```java
        // ########### 唤醒功能 ###########
        // 1) 通过工厂创建唤醒引擎的事件管理器
        EventManager wp= EventManagerFactory.create(this, "wp");
        
        // 2) 注册输出事件的监听器
        wp.registerListener(new EventListener() {
            @Override
            public void onEvent(String name, String params, byte[] data, int offset, int length) {
                Log.d(TAG, String.format("event: name=%s, params=%s", name, params));
        		 
        		 //唤醒成功
        		 if(name.equals("wp.data")){
        	    	       try {
        				JSONObject json = new JSONObject(params);
        				int errorCode = json.getInt("errorCode");
        				if(errorCode == 0){
        				   //唤醒成功
        				} else {
                                            //唤醒失败
        				}
        			} catch (JSONException e) {
        				e.printStackTrace();
        			}
        	     } else if("wp.exit".equals(name)){
        	    	 //唤醒已停止
        	     }
        		
            }
        });
        
        // 3.1) 发送开始事件（可以通过键值对数组控制识别方式）
        HashMap map = new HashMap();
        //设置唤醒词文件路径,唤醒词文件请去yuyin.baidu.com申请
        map.put(SpeechConstant.WP_WORDS_FILE, "assets:///WakeUp.bin");
        // TODO 请设置授权文件(或者设置appcode的联网自动获取license)
        map.put(SpeechConstant.WP_ENGINE_LICENSE_FILE_PATH, "your license path"); 

        //启动唤醒
        wp.send(SpeechConstant.WAKEUP_START,new JSONObject(map).toString(), null, 0, 0);
        
        //停止唤醒
        wp.send(SpeechConstant.WAKEUP_STOP, null, null, 0, 0);

```

#### 2.1.3 词条上传
```java
        // ########### 词条上传（用于识别） ###########
        EventManager slot = EventManagerFactory.create(this, "slot");
        slot.registerListener(new EventListener() {
            @Override
            public void onEvent(String name, String params, byte[] data, int offset, int length) {
                if ("uploader.finish".equals(name))) {
                    // 上传结束，判断成功和失败
                }
            }
        });
        HashMap<String, String> map = new HashMap<String, String>();
        map.put("name", "contacts");
    	map.put("words", new JSONArray().put("陈恭华").put("王柳青").put("李同欢").put("李小婉").put("陈广文"));
	//上传
        slot.send("uploader.start", new JSONObject(map).toString(), null, 0, 0);
```


### 2.2 接口

**1) EventManager**

```java
public interface EventManager {

    public void send(String name,String params,byte[] date,int offset,int length);

    public void registerListener(EventListener listener);

    public void unregisterListener(EventListener listener);
}
```

**2) EventListener**

```java
public interface EventListener {
    public void onEvent(String name, String params, byte[] data, int offset, int length);
}
```

**3) EventManagerFactory**

```java
public class EventManagerFactory {
    public static final EventManager create(Context context, String name);
}
```

### 2.3. 输入事件
场景：
* 在线识别
* 离线语法
* 在线语义
* 本地语义

使用网络状况：
在线 ： 涵盖在线识别，在线语义及在线识别后的本地语义解析。 
离线 ： 涵盖 离线语法，及离线语法识别后的本地语义解析。

| 事件名      | 事件参数           | 类型       | 值                | 场景           |   常用程度  | 描述                 |
| --------    |  --------          | --------   | --------          | --------       |----------   | -------------------  |
| ASR_STOP    | ~                  |            |                   |  全部          |             | 停止录音             |
| ASR_CANCEL  | ~                  |            |                   |  全部          |             | 取消本次识别         |
| ASR_START   | ~                  | String(JSON结构的字符串）|     |  全部          |             | 开始一次识别         |
| ~           | PID中设置          | String     |                   |                |   常用      | 语种，离线语法功能只支持中文， 请设置对应语言的PID参数 ，PID具体值及说明见下一个表格。PID的选择Demo中已经封装  |
| ~           | ~                  | ~          | cmn-Hans-CN（默认）|    全部       |   ~         | 中文普通话           |
| ~           | ~                  | ~          | sichuan-Hans-CN   |    在线识别    |   ~         | 中文四川话（离线语法及语义不支持）|
| ~           | ~                  | ~          | yue-Hans-CN       |    在线识别    |   ~         | 粤语（离线语法及语义不支持）|
| ~           | ~                  | ~          | en-GB             |    在线识别    |   ~         | 英语（离线语法及语义不支持） |
| ~           | PID                | int        |                   |   在线         |   常用      | 根据识别语种，长短句模型及是否需要在线语义，来选择PID。默认1536，即中文短句模型，不带在线语义。PID具体值及说明见下一个表格。 其中长短句模型是指适用于长句的输入法模型，可以带有标点符号，但没有在线语义，开启标点符号时，没有本地语义；适用于短语的搜索模型，没有标点符号，但可以使用在线语义和本地语义   |
| ~           | DECODER            | int        |                   |   全部         |   常用      | 离在线的并行策略     |
| ~           | ~                  | ~          | 0 （默认）        |   在线         |    ~	       | 纯在线(默认)         |
| ~           | ~                  | ~          | 2                 |   离线         |    ~	       | 离在线融合(在线优先)，离线语法功能需要开启这个选项。|
| ~           | VAD                | String     |                   |   全部         |   高级      | 语音活动检测， 根据静音时长自动断句。注意不开启长语音的情况下，SDK只能录制60s音频。静音时长及长语音请设置VAD_ENDPOINT_TIMEOUT参数   |
| ~           | ~                  | ~     		| VAD_MODEL(默认)   |                |   高级      | 通用型静音检查, 推荐使用 |
| ~           | ~                  | ~          | VAD_TOUCH         |                |   高级      | 关闭语音活动检测。适合用户自行控制音频结束，如按住说话松手停止的场景。功能等同于60s限制的长语音 |
| ~           | ~                  | ~     		| VAD_DNN           |                |   不常用    | 实验性VAD，某些场景下效果会好，请自行根据实际情况测试，不常用 |
| ~           | ~                  | ~     		| VAD_MFE           |                |   不常用    | 算法VAD  ，不常用    |
| ~           | VAD_ENDPOINT_TIMEOUT | int      | ~			        |   全部         |   高级      | 是否开启|
| ~           | ~                  | ~          | 0                 |   在线         |   常用      | 开启长语音，请调用  |
| ~           | ~                  | ~          | >0（毫秒），默认800ms   |   在线   |   高级      | 不开启长语音。开启VAD尾点检测，即静音判断的毫秒数。建议设置800ms-3000ms |
| ~           | IN_FILE            | String     | 文件路径 资源路径或回调方法名 |  全部 | 高级     | 该参数支持设置为：文件系统路径，如：/sdcard/test/test.pcm；<br>java资源路径，如：res:///com/baidu.test/16k_test.pcm；<br>数据源方法全名，格式如：”#com.test.Factory.create16KInputStream()”（解释：Factory类中存在一个返回InputStream的方法create16kInputStream()），注意：必须以井号开始；方法原型必须为：public static InputStream yourMethod()。 <br>录音文件不要超过3分钟 |
| ~           | OUT_FILE           | String     | 文件路径          |   全部          |   高级     | 保存识别过程产生的录音文件, 该参数需要开启ACCEPT_AUDIO_DATA后生效 |
| ~           | NLU                | String     |                   |   本地语义     |   高级      | 本地语义解析设置。必须设置ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH参数生效，无论网络状况，都会有本地语义结果。并且本地语义结果会覆盖在线语义结果。本参数不控制在线语义输出，需要在线语义输出见PID参数 |
| ~           | ~                  |            | disable（默认）   |                |   高级      | 禁用                 |
| ~           | ~                  |            | enable            |                |   高级      | 启用                 |
| ~           | ~                  |            | enable-all        |                |   不常用    | 在enable的基础上，临时结果也会做本地语义解析     |
| ~           | ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH | String|文件路径，支持assets路径 | 本地语义 | 高级 | 用于支持本地语义解析的bsg文件，离线和在线都可使用。NLU开启生效，其它说明见NLU参数。注意bsg文件同时也用于ASR_KWS_LOAD_ENGINE离线语法功能。<br><br>语义解析设置，在线使用时，会在识别结果的文本基础上同时输出语义解析的结果（改功能需要在官网的应用里设置“语义解析设置”）。|
| ~           | SLOT_DATA          | String     | JSON格式          |   本地语义     |   高级      | 与ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH参数一起使用后生效。 用于代码中动态扩展本地语义bsg文件的词条部分（bsg文件下载页面的左侧表格部分），具体格式参见代码示例或者demo|
| ~           | PROP               | int        |                   |   在线         |    ~        | 垂直领域 ,选择您的领域可略微提高识别率，请以实际测试为准           |
| ~           | DISABLE_PUNCTUATION| boolean    | ~                 |   在线         |   高级      | 在选择PID为长句（输入法模式）的时候，是否禁用标点符号 |
| ~           | ~                  | ~          | true              |   ~            |    ~        | 禁用标点 |
| ~           | ~                  | ~          | false（默认）     |   ~            |    ~        | 不禁用标点，无法使用本地语义 |
| ~           | ~                  | ~          | 10005（默认）     |   ~            |    ~        | 热词                 |
| ~           | ~                  | ~          | 10060             |   ~            |    ~        | 地图                 |
| ~           | ~                  | ~          | 10001             |   ~            |    ~        | 音乐                 |
| ~           | ~                  | ~          | 10002             |   ~            |    ~        | 视频                 |
| ~           | ~                  | ~          | 10003             |   ~            |    ~        | 应用                 |
| ~           | ~                  | ~          | 10004             |   ~            |    ~        | 网页                 |
| ~           | ~                  | ~          | 10006             |   ~            |    ~        | 购物                 |
| ~           | ~                  | ~          | 10007             |   ~            |    ~        | 健康                 |
| ~           | ~                  | ~          | 10008             |   ~            |    ~        | 电话                 |
| ~           | ~                  | ~          | 10052             |   ~            |    ~        | 医疗                 |
| ~           | ~                  | ~          | 10053             |   ~            |    ~        | 汽车                 |
| ~           | ~                  | ~          | 10054             |   ~            |    ~        | 娱乐餐饮             |
| ~           | ~                  | ~          | 10055             |   ~            |    ~        | 财经                 |
| ~           | ~                  | ~          | 10056             |   ~            |    ~        | 游戏                 |
| ~           | ~                  | ~          | 10057             |   ~            |    ~        | 菜谱                 |
| ~           | ~                  | ~          | 10058             |   ~            |    ~        | 助手                 |
| ~           | ~                  | ~          | 20000             |   ~            |    ~        | 输入                 |
| ~           | ACCEPT_AUDIO_DATA  | boolean    | ~			        |   全部         |   高级      | 是否需要语音音频数据回调，开启后有CALLBACK_EVENT_ASR_AUDIO事件|
| ~           | ~                  | ~          | true              |   ~            |   ~         | 需要音频数据回调 |
| ~           | ~                  | ~          | false （默认）    |   ~            |   ~         | 不需要音频数据回调|
| ~           | ACCEPT_AUDIO_VOLUME| boolean    | ~			        |   全部         |   高级      | 是否需要语音音量数据回调，开启后有CALLBACK_EVENT_ASR_VOLUME事件回调|
| ~           | ~                  | ~          | true （默认）     |   ~            |   ~         | 需要音量数据回调 |
| ~           | ~                  | ~          | false             |   ~            |   ~         | 不需要音量数据回调 |
| ~           | SOUND_START        | int        | 资源ID       	    |  全部          |   不常用    | 说话开始的提示音     |
| ~           | SOUND_END          | int        | 资源ID       	    |  全部          |   不常用    | 说话结束的提示音     |
| ~           | SOUND_SUCCESS      | int        | 资源ID            |  全部          |   不常用    | 识别成功的提示音     |
| ~           | SOUND_ERROR        | int        | 资源ID        	|  全部          |   不常用    | 识别出错的提示音     |
| ~           | SOUND_CANCEL       | int        | 资源ID       	    |  全部          |   不常用    | 识别取消的提示音     |
| ~           | **APP_ID**         | String     | ~                 |  全部          |  基本不用   | 开放平台创建应用后分配，填写后会覆盖 androidManifest.xml中定义的|
| ~           | **APP_KEY**        | String     | ~                 |  全部          |  基本不用   | 开放平台创建应用后分配，填写后会覆盖 androidManifest.xml中定义的|
| ~           | **SECRET**         | String     | ~                 |  全部          |  基本不用   | 开放平台创建应用后分配，填写后会覆盖 androidManifest.xml中定义的|
| ~           | SAMPLE_RATE        | int        | ~                 |  全部          |  基本不用   | 采样率 ，固定及默认值16000              |
| ~           | ~                  | ~          | 16000（默认）     |                |             | ~                    |
| ~           | ~                  | ~          | ~~8000~~          |                |             | 不再支持，请使用16000|
| ~           | ASR_OFFLINE_ENGINE_LICENSE_FILE_PATH | String | 文件路径 ，支持assets路径 | 离线语法 |  基本不用  | 临时授权文件路径。SDK在联网时会获取自动获取离线正式授权。有特殊原因可用在官网创建应用时下载通用临时授权文件。临时授权文件测试期仅有15天，不推荐使用。使用正式授权时请确认官网应用设置的包名与APP自身的包名相一致。目前离线语法和唤醒词功能需要使用正式授权。 |
| ASR_KWS_LOAD_ENGINE  |           | String   	| ~                 |  离线语法      |  高级       | 加载离线数据模型(注意：在启用离线功能时模型初始化加载一次即可，不用每次识别反复加载)|
| ~           | DECODER            | int        |       2           |   ~            |   ~         | 固定值：2，离在线的并行策略     |
| ~           | ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH | String|文件路径，支持assets路径 | ~ | ~ | 用于支持离线语法（同时也是本地语义）解析的bsg文件，离线断网时可以使用。NLU开启生效，其它说明见NLU参数。注意bsg文件同时也用于ASR_KWS_LOAD_ENGINE离线语法功能。<br><br>语义解析设置，在线使用时，会在识别结果的文本基础上同时输出语义解析的结果（改功能需要在官网的应用里设置“语义解析设置”）。|
| ASR_KWS_UNLOAD_ENGINE|           |    	    |                    |  离线语法     |  高级      | 卸载离线数据模型(注意：在调用了ASR_KWS_LOAD_ENGINE之后，在不需要识别功能时调用，卸载资源。如果之后需要使用离线功能，需要再次调用ASR_KWS_LOAD_ENGINE)|


### PID 参数
在线参数， 请根据语言， 长短句模型及是否需要在线语义，来选择PID。
* 语言：目前支持中文普通话，四川话，粤语，和英语四个
* 长句模型：即输入法模型，适用于较长的句子输入。默认有标点，不支持在线语义; 开启标点后，不支持本地语义。
* 短句模型：即搜索模型，适用于较短的句子输入。无标点，支持在线语义和本地语义。
* 在线语义：在线语义只支持普通话（本地语义也是只支持普通话）
 
| PID   | 语言    | 长短句模型                |   是否有标点      | 在线语义       |   备注                |
| ----- |  ------ | ------------------------- | ----------------- | -------------- | --------------------- |
| 1536  | 普通话  | 短句模型（即搜索模型）    |   无标点          |  不支持        |  默认PID              |
| 15361 | 普通话  | 短句模型（即搜索模型）    |   无标点          |  支持          |                       |
| 1537  | 普通话  | 长句模型（即输入法模型）  |   可以有标点      |  不支持        |                       |
| 1736  | 英语    | 短句模型（即搜索模型）    |   无标点          |  不支持        |                       |
| 1737  | 英语    | 长句模型（即输入法模型）  |   可以有标点      |  不支持        |                       |
| 1636  | 粤语    | 短句模型（即搜索模型）    |   无标点          |  不支持        |                       |
| 1637  | 粤语    | 长句模型（即输入法模型    |   可以有标点      |  不支持        |                       |
| 1836  | 四川话  | 短句模型（即搜索模型）    |   无标点          |  不支持        |                       |
| 1837  | 四川话  | 长句模型（即输入法模型    |   可以有标点      |  不支持        |                       |

### 2.4. 输出参数
|  事件名     			   | 事件参数            |   类型      |    值           |    描述               |
| --------    				 | --------           | --------   | --------        | --------              |
| CALLBACK_EVENT_ASR_READY   | ~                  | ~          | ~               | 引擎准备就绪，可以开始说话|
| CALLBACK_EVENT_ASR_BEGIN   | ~                  | ~          | ~               | 检测到说话开始  |
| CALLBACK_EVENT_ASR_AUDIO   | ~                  | ~          | ~               | PCM音频片段 回调。必须输入ACCEPT_AUDIO_DATA  参数激活     |
| ~           				 | data               | byte[]     | ~               | PCM音频片段           |
| CALLBACK_EVENT_ASR_VOLUME  | ~                  | ~          | ~               | 当前音量回调。必须输入ACCEPT_AUDIO_VOLUME参数激活        |
| ~           				 | volume             | float      | ~               | 当前音量              |
| ~           				 | volume-percent     | int        | ~               | 当前音量的相对值（0-100） |
| CALLBACK_EVENT_ASR_END     | ~                  | ~          | ~               | 检测到说话结束        |
| CALLBACK_EVENT_ASR_PARTIAL | ~                  | ~          | ~               | 临时识别结果              |
| ~           				 | results_recognition| ArrayList<String>| ~         | 解析后的识别结果。如无特殊情况，请取第一个结果      |
| ~           				 | origin_result      | String(JSON结构的字符串)| ~  	 | 原始的识别结果，语义相关数据将包含在这里。需要设置NLU参数为enable-all|
| CALLBACK_EVENT_ASR_EXIT    | ~                  | ~          | ~               | 识别结束，资源释放            |
| CALLBACK_EVENT_ASR_FINISH  | ~                  | ~          | ~               | 识别结束(识别正常的结束回调)     | 
| ~           				 | results_recognition| ArrayList<String>| ~         | 解析后的识别结果      |
| ~           				 | origin_result      | String(JSON结构的字符串)| ~  	 | 原始的识别结果，语义相关数据将包含在这里|
| ~           				 | errorDomain        | String     | ~               | 错误分类               |
| ~           				 | errorCode          | String     | ~               | 错误码                 |
| ~           				 | errorDesc          | String     | ~               | 错误描述               |
|CALLBACK_EVENT_ASR_LONG_SPEECH| ~	  | ~ 	   	   | ~    			 | 长语音识别结束			|
|CALLBACK_EVENT_ASR_CANCEL（内部接口）        | ~	  | ~		   | ~               | 识别已取消(发送事件后会有该回调输出) |
|CALLBACK_EVENT_ASR_LOADED       | ~	  | ~ 		   | ~               | 离线模型加载成功回调             |
|CALLBACK_EVENT_ASR_UNLOADED     | ~	  | ~		   | ~               | 离线模型卸载成功回调            |

语音识别结果JSON:

``` json
{
    "result_type":"final_result",
    "best_result":"123456789",
    "results_recognition":[
        "123456789"
    ],
    "origin_result":{
        "result":{
            "word":[
                "123456789"
            ]
        },
        "sn":"2008674a-c444-422c-b41c-da1533ec5f4d",
        "err_no":0,
        "corpus_no":6451428261694990000,
        "voice_energy":15766.8515625
    },
    "error":0
}
```

语音识别结束JSON：

```json
{
    "error":0,
    "origin_result":{
        "error":"Speech Recognize success.",
        "sn":"cuid=89DAA7D5AC094F1A9507D767A310992F|936869220114968&sn=2008674a-c444-422c-b41c-da1533ec5f4d&nettype=4",
        "err_no":0
    },
    "desc":"Speech Recognize success."
}
```

### 2.5. 错误分类

错误码分为两类错误，错误领域和错误码，其中错误领域的值可以用于交互，错误码仅用于调试，可能会有修改。

| 错误领域	  |  描述                |错误码 | 错误描述及可能原因        |
| --------	  |  --------            | ----- |  --------                 |
| 1          |网络超时        |       |                           |
| ~           |  （内部接口）                    |1000      | DNS连接超时              |
| ~           |  （内部接口）                    |1001     | 网络连接超时                |
| ~           |  （内部接口）                    |1002      | 网络读取超时                  |
| ~           |  （内部接口）                    |1003      | 上行网络连接超时                 |
| ~           |  （内部接口）                    |1004      | 上行网络读取超时                 |
|~            | （内部接口）                      |1005     |下行网络连接超时   |
|~            | （内部接口）                      |1006    |下行网络读取超时|
| 2	      | 网络连接失败 |                            |                           |
| ~            | （内部接口）                     |2000      | 网络连接失败                |
|~            | （内部接口）                       |2001      | 网络读取失败              |
|~             | （内部接口）                      |2002     |上行网络连接失败    |
|~            | （内部接口）             |          2003     |上行网络读取失败|
|~             | （内部接口）    |2004  |下行网络连接失败|
|~            | （内部接口）     |2005               |下行网络读取失败|
|~            | （内部接口）     |2006              |下行数据异常|
|~             | （内部接口）     |2100             |本地网络不可用|
| 3	      | 音频错误	 |       |                           |
| ~            |  （内部接口）                     | 3001     |录音机打开失败         |
| ~            |  （内部接口）                     | 3002     | 录音机参数错误               |
| ~            |  （内部接口）                     |3003| 录音机不可用|
| ~            |  （内部接口）                     |3006 |录音机读取失败|
| ~            |  （内部接口）                     |3007 |录音机关闭失败|
| ~            |  （内部接口）                     |3008 |文件打开失败|
| ~            |  （内部接口）                     |3009 |文件读取失败|
| ~            |  （内部接口）                     |3010 |文件关闭失败|
| ~            |  （内部接口）                     |3100 |VAD异常|
| ~            |  （内部接口）                     |3101| 用户未说话|
| ~            |  （内部接口）                     |3102 |用户说话语音太短|
| 4	      |  协议错误	 |       |                           |
| ~            | （内部接口）                     |4001 |协议参数错误|
| ~            | （内部接口）                     |4002| 协议过程出错|
| ~            | （内部接口）                     |4003 |识别出错|
| ~            | （内部接口）                     |4004 |鉴权错误|
| 5         | 客户端调用错误 	     |  ~     | ~                          |
| ~            | （内部接口）                     |5001 |无法加载so库|
| ~            | （内部接口）                     |5002 |识别参数有误|
| ~            | （内部接口）                     |5003 |获取token失败|
| ~            | （内部接口）                     |5004 |解析URL失败|
| ~            | （内部接口）                     |5005 |检测到非https url|
| 6	      | 超时	     | ~      | ~                          |
| ~            | （内部接口）                     |6001 |语音过长 |
|7             | 没有识别结果       |       ~|     |              |
| ~            | （内部接口）                     |7001 |没有匹配的识别结果|
|8|      引擎忙 |       ~|                    |
| ~            | （内部接口）                     | 8001 | 识别引擎繁忙|
|9|     缺少权限|       ~|               |                    |
| ~            | （内部接口）                     | 9001    |      没有录音权限|
|10|     其它错误|       ~|                      |        |
| ~            | （内部接口）                     |10001| 离线引擎异常|
| ~            | （内部接口）                     |10002| 没有授权文件|
| ~            | （内部接口）                     |10003| 授权文件不可用|
| ~            | （内部接口）                     |10004| 离线参数设置错误|
| ~            | （内部接口）                     |10005| 引擎没有被初始化|
| ~            | （内部接口）                     |10006| 模型文件不可用|
| ~            | （内部接口）                     |10007| 语法文件不可用|
| ~            | （内部接口）                     |10008| 引擎重置失败|
| ~            | （内部接口）                     |10009| 引擎初始化失败|
| ~            | （内部接口）                     |10010| 引擎释放失败|
| ~            | （内部接口）                     |10011| 引擎不支持|
| ~            | （内部接口）                     |10012| 识别失败|


## *** wp ***

### 输入事件（唤醒）
| 事件名   	  | 事件参数  	| 类型 	   | 值   	  | 描述  	 |
| -------- 	     |  -------- | -------- | -------- | -------- |
| WAKEUP_START   | ~         | ~        | ~	    | 打开唤醒|
| |WP_WORDS_FILE  |String|-|唤醒词bin文件路径，支持android asset目录（如assets:///wakeUp.bin)|
| |WP_DAT_FILEPATH（内部参数）|string|-| 唤醒资源所在路径 |
| |WP_ENGINE_LICENSE_FILE_PATH | string|-| 荐不填写，在联网时会获取自动获取离线正式授权。有特殊原因可用在官网下载临时授权文件，配置此参数，支持android asset目录（如assets:///mylicense.dat)
| |SAMPLE_RATE 	 | int | 16000（默认值，且唤醒仅支持16k采样） |采样率，需要与唤醒资源文件支持的采样率保持一致
| |IN_FILE 		 |String|-| 该参数支持设置为：文件系统路径，如：”/sdcard/test/test.pcm”；java资源路径，如：”res:///com/baidu.test/16k_test.pcm”；数据源方法全名，格式如：”#com.test.Factory.create16KInputStream()”（解释：Factory类中存在一个返回InputStream的方法create16kInputStream()），注意：必须以井号开始；方法原型必须为：public static InputStream yourMethod()。 录音文件不要超过3分钟，|
| |WP_WORDS(内部参数)       |JSONArray|~|唤醒词|
| |ACCEPT_AUDIO_DATA | boolean |  |  默认关闭。开启后，会有音频回调（CALLBACK_EVENT_WAKEUP_AUDIO），很占资源| 
| |WAKEUP_STOP	 |-|-|-|取消识别|

### 输出参数(唤醒)
|  事件名   					 | 事件参数 |   类型    |    值    |    描述   |
| -------- 					   | -------- | -------- | -------- | -------- |
| CALLBACK_EVENT_WAKEUP_STARTED| ~ 	   	  | ~		  | ~		 |引擎开始运行
| CALLBACK_EVENT_WAKEUP_AUDIO  | ~	      | ~		  | ~		 |PCM音频片段回调，需要输入ACCEPT_AUDIO_DATA参数激活
| ~							   | data     |byte[]	  | ~		 |PCM音频片段
| CALLBACK_EVENT_WAKEUP_SUCCESS| ~ 	      | ~		  | ~ 		 |唤醒成功|
| ~  						   | errorDomain| ~	      | ~ 	     |错误分类   |
| ~  						   | errorCode| ~ 	      | ~		 |错误码,错误码为0表示唤醒成功，其他则唤醒出错    |
| ~  						   | errorDesc| ~		  | ~		 |错误描述    |
| ~							   |word	  | String	  | ~	     |被唤醒的词|
| CALLBACK_EVENT_WAKEUP_ERROR  | ~		  | ~		  | ~		 |唤醒错误  （与之前的errorCode不为0的区别？？？？）      |
| CALLBACK_EVENT_WAKEUP_STOPED | ~		  | ~		  | ~		 |唤醒已关闭        |

### 2.5. 错误分类
| 错误领域	  |  描述                |错误码 | 错误描述        |
| --------	  |  --------            | ----- |  --------     |
| 10          |  录音设备出错          |       |            	 |
| ~           |  （内部接口）          |1      | 录音设备异常   |
| ~           |  （内部接口）          |2      | 无录音权限     |
| ~           |  （内部接口）          |3      | 录音设备不可用	 |
| ~           |  （内部接口）          |4      | 录音中断       |
| 38	      | 引擎出错 |   		 |                        |
| ~            | （内部接口）          |1      | 唤醒引擎异常    |
| ~            | （内部接口）          |2      |无授权文件       |
| ~            | （内部接口）          |3      | 授权文件异常    |
| ~            | （内部接口）          |4      | 唤醒异常     	  |
| ~            | （内部接口）          |5      | 模型文件异常    |
| ~            | （内部接口）          |6      | 引擎初始化失败  |
| ~            | （内部接口）          |7      | 内存分配失败    |
| ~            | （内部接口）          |8      | 引擎重置失败    |
| ~            | （内部接口）          |9      | 引擎释放失败    |
| ~            | （内部接口）          |10      | 引擎不支持该架构|
| ~            | （内部接口）          |11      | 无识别数据     |


### 输入事件（上传词条）（内部接口）
| 事件名 		| 事件参数 	| 类型 	  | 值 		| 描述 |
| -------- 		|  -------- | -------- | -------- | -------- |
| UPLOADER_START| ~			| ~		   | ~		  | ~		  |
| ~ 	  		| name		| string   | ~	      | 要上传的词条是什么类型|
| ~				| ~			| ~		   | contacts | 上传联系人词条|
| ~				| ~			| ~		   | sounds   | 上传歌名词条|
| ~				| words		| string   | JSON数组  | ~		   |
| UPLOADER_CANCEL| ~		| ~		   | ~		  | ~		  |



### 输出事件（上传词条）（内部接口）
| 事件名                      | 事件参数   | 类型 		| 值 		| 描述 |
| -------- 					  |  -------- | -------- | -------- | -------- |
| CALLBACK_EVENT_UPLOAD_FINISH| ~		  | ~		 | ~		|上传词条结束|
| ~							  |errorDomain|String	 | ~		|错误分类 |
| ~							  |errorCode  |String 	 | ~	    | 错误码 |
| ~							  |desc		  |String	 | ~		|错误描述|

### 2.5. 错误分类
| 错误领域	  |  描述                |错误码 | 错误描述        |
| --------	  |  --------            | ----- |  --------        |
| 100         |  数据上传错误        	  |       |                 |
| ~           |  ~                    |0      | 上传成功         |
| ~           |  ~                    |1      | 参数错误         |
| ~           |  ~                    |2      | 网络请求发生错误  |
| ~           |  ~                    |3      | 服务器数据解析错误|
| ~           |  ~                    |4      | 网络不可用       |


