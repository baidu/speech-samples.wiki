## 输入事件
| 事件名          | 事件参数       | 类型         | 选项        | 常用程度    | 描述                 |  
| --------        |  --------      | --------     | --------    | --------    | --------          | 
| WAKEUP_START    |                |              |             |             | 打开识别唤醒词      |
| ~               | WP_WORDS_FILE  | String       |             |   常用      | 唤醒词bin文件路径，支持android asset目录（如assets:///wakeUp.bin)|
| ~               | IN_FILE        |String        |             |   高级      | 该参数支持设置为：文件系统路径，如：/sdcard/test/test.pcm；<br>java资源路径，如：res:///com/baidu.test/16k_test.pcm；<br>数据源方法全名，格式如：”#com.test.Factory.create16KInputStream()”（解释：Factory类中存在一个返回InputStream的方法create16kInputStream()），注意：必须以井号开始；方法原型必须为：public static InputStream yourMethod()。 <br>录音文件不要超过3分钟 |
| ~               | ACCEPT_AUDIO_DATA | boolean   |             | 不常用      | 默认关闭。开启后，会有音频回调（CALLBACK_EVENT_WAKEUP_AUDIO），很占资源 | 
| ~               | WP_ENGINE_LICENSE_FILE_PATH   | string   |  | 基本不用    | 不填写，在联网时会获取自动获取离线正式授权。有特殊原因可用在官网下载临时授权文件，配置此参数，支持android asset目录（如assets:///mylicense.dat)
| ~               | SAMPLE_RATE    | int          |             | 基本不用    | 16000（默认值，且唤醒仅支持16k采样） |采样率，需要与唤醒资源文件支持的采样率保持一致
| WAKEUP_STOP       |                |              |             |             | 停止识别唤醒词    |


## 输出参数
语音回调事件统一由   public void onEvent(String name, String params, byte[] data, int offset, int length) 该方法回调
其中name是回调事件， params是回调参数。（data，offset，length）缓存临时数据，三者一起，生效部分为 data[offset] 开始，长度为length。

|  事件名                      | 事件参数          |   类型      |    值    |    描述      |
| --------                     | --------          | --------    | -------- | --------     |
| CALLBACK_EVENT_WAKEUP_STARTED|                   |             | ~        | 引擎开始运行 |
| CALLBACK_EVENT_WAKEUP_AUDIO  |(data,offset,length) | byte[] |    |PCM音频片段回调，需要输入ACCEPT_AUDIO_DATA参数激活 |\
| CALLBACK_EVENT_WAKEUP_SUCCESS| ~                 |             |          | 唤醒成功     |
| ~                            | errorCode         |             |          | 错误码,错误码为0表示唤醒成功，唤醒出错会在CALLBACK_EVENT_WAKEUP_ERROR 事件中    |
| ~                            | errorDesc         |             |          | 错误描述,此处固定为 success   |
| ~                            | word              | String      | ~        | 具体的唤醒词  |
| CALLBACK_EVENT_WAKEUP_ERROR  | params            | String(json格式)  | ~  | 错误描述的回调|
| ~                            | params[error]     | int         | ~        | 错误码        |
|                              | params[desc]      | int         | ~        | 错误描述      |
| CALLBACK_EVENT_WAKEUP_STOPED |                   |             |          | 唤醒已关闭    |