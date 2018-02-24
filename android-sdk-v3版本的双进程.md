试用场景
- 在一些android设备中，语音功能出现未知crash；

开启方法
1. 在AndroidManifest.xml中增加以下声明

    <service android:name="com.baidu.speech.aidl.EventRecognitionService" android:process=":cidu"/>

2. 创建引擎时，第三个参数设置为true

    EventManager asr = EventManagerFactory.create(context, "asr", true); // 第三个参数是指语音能力是否运行在后台进程，好处是因为意外导致crash时功能不受影响、用户无感知、内存回收彻底。