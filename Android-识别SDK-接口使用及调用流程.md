## SDK 接口使用

DEMO在SDK的基础上，封装了输入和输出格式，您可以直接使用SDK，或者使用DEMO封装好SDK接口的类。SDK和DEMO方式2选1即可

### 在线识别

SDK 的调用过程可以参见DEMO中的ActivityMiniRecog类

调用过程如下：

初始化EventManager类
注册用户自己实现的输出事件类
向SDK发送开始事件，并带有发送事件的参数。 上一步的输出事件类会开始不断地收到回调
开始事件后，可以向SDK发送停止和取消事件


#### 初始化
SDK 中，通过工厂创建语音识别的事件管理器。注意识别事件管理器只能维持一个，请勿同时使用多个实例。即创建一个新的识别事件管理器后，之前的那个设置为null。并不再使用。
```
    EventManager asr = EventManagerFactory.create(this, "asr"); // this是Activity或其它Context类
```

DEMO中，初始化过程合并到下一步。注意SDK和DEMO调用方式2选1即可。

#### 注册自己的输出事件类

SDK 中，需要实现EventListener的输出事件回调接口。该类需要处理SDK在识别过程中的回调事件。
```
    EventListener yourListener = new EventListener() {
            @Override
            public void onEvent(String name, String params, byte[] data, int offset, int length) {
                if(name.equals(SpeechConstant.CALLBACK_EVENT_ASR_READY)){
                    // 引擎就绪，可以说话，一般在收到此事件后通过UI通知用户可以说话了
                }
                if(name.equals(SpeechConstant.CALLBACK_EVENT_ASR_FINISH)){
                    // 识别结束
                }
                // ... 支持的输出事件和事件支持的事件参数见“@TODO 加url”一节
            }
	};
    asr.registerListener(yourListener);
```


DEMO中，以上两步合并为
```
     IRecogListener listener = new MessageStatusRecogListener(handler);
	 // 可以传入IRecogListener的实现类，也可以如SDK，传入EventListener实现类
	 // 如果传入IRecogListener类，在RecogEventAdapter为您做了大多数的json解析。
	 MyRecognizer myRecognizer = new MyRecognizer(this, listener); // this是Activity或其它Context类
```	 

#### 向SDK发送开始事件
开始事件的参数可以参见 @TODO 加url 及 @TODO 加url。

SDK中，您需要根据文档或者demo确定您的输入参数。
DEMO中有UI界面简化选择和测试过程。demo中，在点击“开始录音”按钮后，您可以在界面或者日志中看见ASR_START事件的json格式的参数。
```
	asr params(反馈请带上此行日志):{"accept-audio-data":false,"disable-punctuation":false,"accept-audio-volume":true,"pid":1736}
	// 其中{"accept-audio-data":false,"disable-punctuation":false,"accept-audio-volume":true,"pid":1736}为ASR_START 事件的参数
```

```·
    String json = "{\"accept-audio-data\":false,\"disable-punctuation\":false,\"accept-audio-volume\":true,\"pid\":1736}";
	asr.send(SpeechConstant.ASR_START, json, null, 0, 0); 
````


DEMO中， 您需要传递Map<String,Object> 的参数，会将Map自动序列化为json
```
	// Map<String, Object> params =  "accept-audio-data":false,"disable-punctuation":false,"accept-audio-volume":true,"pid":1736
	myRecognizer.start(params);
```

#### 发送停止和取消事件
SDK中：
```
    asr.send(SpeechConstant.ASR_STOP, null, null, 0, 0); // 发送停止录音事件，提前结束录音等待识别结果
    
	asr.send(SpeechConstant.ASR_CANCE, null, null, 0, 0); // 取消本次识别，取消后将立即停止不会返回识别结果
```

DEMO 中：

```
	myRecognizer.stop(); // 发送停止录音事件，提前结束录音等待识别结果
	myRecognizer.cancel(); // 取消本次识别，取消后将立即停止不会返回识别结果
```

#### 回调事件

SDK中，回调事件在您实现的EventListener中获取。  

OnEvent中， name是输出事件名，params该事件的参数，(data,offset, length) 三者一起组成额外数据。如回调的音频数据，从data[offset] 开始至data[offset + length] 结束，长度为length。
```
  public void onEvent(String name, String params, byte[] data, int offset, int length);
```

DEMO中， 回调事件在您实现的IRecogListener中获取。

#### 事件管理器退出

SDK中 无需调用任何逻辑，但需要创建一个新的识别事件管理器的话，之前的那个请设置为null，并不再使用。

DEMO中，
```
   myRecognizer.release(); // 含有离线引擎卸载
``` 

#### 离线语法
离线语法功能需要首先实现之前的在线识别功能的代码。离线引擎加载需要在EventManager初始化之后，识别事件之前。
在SDK中，
```
HashMap map = new HashMap();
map.put(SpeechConstant.DECODER, 0); // 0:在线 2.离在线融合(在线优先)
map.put(SpeechConstant.ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH, "/sdcard/yourpath/baidu_speech_grammar.bsg"); // 设置离线语法文件路径

// 下面这段可选，用于生成SLOT_DATA参数， 用于动态覆盖ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH文件的词条部分
    JSONObject  json = new JSONObject();    
	json.put("name", new JSONArray().put("王自强").put("叶问")).put("appname", new JSONArray().put("手百").put("度秘"));		
	map.put(SpeechConstant.SLOT_DATA, json.toString());
// SLOT_DATA 参数添加完毕

asr.send(SpeechConstant.ASR_KWS_LOAD_ENGINE,new JSONObject(map).toString()); // 加载离线引擎，使用离线语法时使用，请在整个离线识别任务结束之后卸载离线引擎 
 
// 此处开始你的识别流程
    
// 	不再需要识别功能后，卸载离线引擎。再次需要识别功能的话，可以重复以上步骤。即依旧需要EventManager初始化之后，识别事件之前加载离线引擎。
  asr.send(SpeechConstant.ASR_KWS_LOAD_ENGINE, null, null, 0, 0); 
```

在demo中，

```
HashMap<String, Object> map = new HashMap<String, Object>();
map.put(SpeechConstant.DECODER, 0); // 0:在线 2.离在线融合(在线优先)
map.put(SpeechConstant.ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH, "/sdcard/yourpath/baidu_speech_grammar.bsg"); // 设置离线语法文件路径

// 下面这段可选，用于生成SLOT_DATA参数， 用于动态覆盖ASR_OFFLINE_ENGINE_GRAMMER_FILE_PATH文件的词条部分
    JSONObject  json = new JSONObject();    
	json.put("name", new JSONArray().put("王自强").put("叶问")).put("appname", new JSONArray().put("手百").put("度秘"));		
	map.put(SpeechConstant.SLOT_DATA, json.toString());
// SLOT_DATA 参数添加完毕

   myRecognizer.loadOfflineEngine(map);  // 加载离线引擎，使用离线语法时使用，请在整个离线识别任务结束之后卸载离线引擎 
   
   // 此处开始你的识别流程
    
// 	不再需要识别功能后，卸载离线引擎。再次需要识别功能的话，可以重复以上步骤, 新建MyRecognizer类即可。
  myRecognizer.release();
```

### 唤醒词功能
SDK 的调用过程可以参见DEMO中的ActivityMiniWakeUp类

唤醒词调用流程
初始化EventManager类
注册用户自己实现的输出事件类
向SDK发送开始事件，并带有发送事件的参数。 上一步的输出事件类会开始不断地收到回调
开始事件后，可以向SDK发送停止和取消事件

#### 初始化
SDK 中，通过工厂创建语音唤醒词的事件管理器。注意唤醒词事件管理器同识别事件管理器一样只能维持一个，请勿同时使用多个实例。即创建一个新的唤醒词事件管理器后，之前的那个设置为null。并不再使用。
```
   EventManager wp= EventManagerFactory.create(this, "wp");  // this是Activity或其它Context类
```
DEMO中，初始化过程合并到下一步。注意SDK和DEMO调用方式2选1即可。


#### 注册用户自己实现的输出事件类
```
    EventListener yourListener = new EventListener() {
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
	}；
	wp.registerListener(yourListener);	 
```
DEMO中，以上两步合并为
```
     IWakeupListener listener = new SimpleWakeupListener();
     myWakeup = new MyWakeup(this,listener); // this是Activity或其它Context类
```	 

#### 向SDK发送开始事件
开始事件的参数可以参见 @TODO 加url 及 @TODO 加url。

SDK中，您需要根据文档或者demo确定您的输入参数。
DEMO中有UI界面简化选择和测试过程。demo中，在点击“开始”按钮后，您可以在界面或者日志中看见WAKEUP_START事件的json格式的参数。
```
	wakeup params(反馈请带上此行日志):{"kws-file":"assets:\/\/\/WakeUp.bin"}
	// 其中{"kws-file":"assets:\/\/\/WakeUp.bin"}为WAKEUP_START 事件的参数
```

```·
    HashMap map = new HashMap();
    map.put(SpeechConstant.WP_WORDS_FILE, "assets:///WakeUp.bin"); //唤醒词文件请去http://yuyin.baidu.com/wake下载
	wp.send(SpeechConstantWAKEUP_START, json, null, 0, 0); 
````


DEMO中， 您需要传递Map<String,Object> 的参数，会将Map自动序列化为json
```
	HashMap<String,Object> params = new HashMap<String,Object>();
    params.put(SpeechConstant.WP_WORDS_FILE, "assets:///WakeUp.bin"); //唤醒词文件请去http://yuyin.baidu.com/wake下载
	myWakeup.start(params);
```

#### 发送停止事件

SDK中，
```
wp.send(SpeechConstant.WAKEUP_STOP, null, null, 0, 0);
```

DEMO中，
```
myWakeup.stop();
```

#### 事件管理器退出

SDK中 无需调用任何逻辑，但需要创建一个新的唤醒词事件管理器的话，之前的那个请设置为null，并不再使用。

DEMO中，
```
   myWakeup.release(); 
``` 