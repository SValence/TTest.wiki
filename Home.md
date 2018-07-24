# **Tsinglink清新互联 MCU 视频安防APP Android SDK开发文档**

## **前言**
- MCU是一款安防实时监控APP,实现的主要功能有：`登录平台`、`获取设备列表`、`观看实时视频`、`控制云台`、`本地录像和抓拍`、`查询设备端和云端录像以及回放`、`多窗口播放` , `对讲`  `接收服务器端发来的事件(或者通知),如设备上下线\摄像头人脸识别等等事件`等功能
- 导入 `AndroidStudio` 时, 需要把 `sdkdemo` 作为根目录导入

[TOC]

## **基本概念**
- 设备——表示一个视频采集\编码的硬件.比如NVR,IPC,或者装了MPU程序的手机.
- PUID——表示设备的唯一ID.
- 摄像头——摄像头是依附于设备的.一个设备下面可以有多个摄像头.
- idx——表示设备下面的一些摄像头的索引.idx为0表示第一路摄像头,1表示第二路,以此类推.PUDI+idx可唯一定位一个摄像头.
- MC——即Message Channel,与服务器交互的命令通道.登录成功后可得到一个MC对象.
- 前端存储——表示设备端存储的录像\图片等文件.
- 云端存储——表示服务器端存储的录像\图片等文件.

## **调用流程**
典型的应用场景如下:
- 登录
- 获取资源列表
- 播放视频
- 退出

## **登录与注销**

### 1. 登录
> 登录接口如下
``` java
    /**
     * MCHelper 类
     * 登录服务器
     *
     * @param context    上下文对象
     * @param address    服务器的地址
     * @param port       服务器的端口
     * @param user       用户名
     * @param password   密码
     * @param epid       企业ID
     * @param fixAddress 是否透过网闸登录
     * @param out        长度大于或等于1的数组。当函数返回成功时，MC对象作为该数组的元素输出。
     * @return 0表示成功，否则详见错误码定义。
     */
    public static int login(Context context, String address, int port, String user, String password, String epid, boolean fixAddress, MC[] out)  {
        ...
    }
```

登录成功后，可得到一个MC对象，后续可通过该对象与服务器进行交互。

### 2. 注销
登录服务器后，服务器会一直保存登录状态，需要主动 `Logout`进行注销。接口如下：
``` java
    /**
     * MCHelper 类
     * 退出登录。在程序退出之前需掉该接口释放资源。
     *
     * @param mc 传入一个登录后得到的 连接通道 MC对象
     */
    public static void logout(TSChannel mc) {
        ...
    }
```
实现案例参考 `MainActivity.java` 文件。这里的参数传入登录接口返回的MC对象即可。

## **获取资源列表**
登录平台后，可以查询平台上所有的设备和资源 ( 摄像头、麦克风等，包括不在线设备 )</br>
设备资源是一棵树，所有的资源都在根节点下。步骤如下：</br>
```
查询节点信息 ---> 初始化根节点 ---> 查询根节点下设备 ---> 查询设备下摄像头等资源 ---> 显示
```
>* 调用 `MCHelper 中 getDomainRoad(...)` 查询根节点信息
``` java
    /**
     * MCHelper 类
     * @param mc
     * @param pi 方法带回的根节点对象
     * @return 0表示成功,其它为错误码
     */
    public static int getDomainRoad(TSChannel mc, DomainRoadSets pi) {
        ...
    }
```
>* 利用上一步获取的根节点信息初始化根节点，这里只需要调用 DomainRoadSets 中的 format(...) 方法即可：
``` java
    /**
     * DomainRoadSets 类
     * 根据上一步获取到的 DomainRoadSets 对象 domainroads 来初始化域级联
     *
     * @param domain
     */
    public final void format(DomainNode domain) {
        ...
    }
```
>* 初始化根节点后, 就可以获取根节点下所有的设备,接口如下:
``` java
    /**
     * DomainNode 类
     * 获取该域下面的设备，并插入资源树
     *
     * @param mc
     * @param offset
     * @param count  传入为要获取的总数，传出为获取到的总数
     * @param out    传入数组长度应该大于等于count
     * @return
     */
    public int queryPUIDSets(MC mc, int offset, int[] count, PeerUnit[] out) {
        return MCHelper.queryPUIDSets(mc, this, offset, count, out);
    }
```
>* 查询到设备后, 再进一步获取设备下的摄像头、麦克风等资源
``` java
    /**
     * DomainNode 类
     * 获取域下面设备的资源，并插入资源树
     *
     * @param mc     通道
     * @param offset 查询起始处
     * @param count  传入为要获取的总数，传出为获取到的总数
     * @return
     */
    public int queryPUIDRes(MC mc, int offset, int[] count) throws InterruptedException, ParserConfigurationException, SAXException, IOException {
        ...
    }
```
查询案例参考 `sdk_demo` 中 `MainActivity` 页面 `initResList()` 方法。

## **查询设备分组列表**
设备分组列表是保存在服务器端的可以编辑的一个虚拟分组.可以把不同的设备的摄像头划分在同一个组里面进行管理.

设备分组也是树状结构,分组下面可以有摄像头,也可以有子分组.

步骤如下：</br>
```
查询节点信息 ---> 初始化根节点 ---> 查询根节点下分组节点 ---> 查询分组节点下摄像头等资源 ---> 显示
```

客户端可以以分组的形式显示设备列表.获取分组的接口如下:
``` java
    /**
     * 获取所有的设备分组信息
     *
     * @param mc MC对象
     * @param pugs 分组信息列表
     * @return
     * @hide
     */
    public static int queryPUGroupInfo(TSChannel mc, List<PUGroup> pugs){
        ...
    }

    /**
     * 查询分组节点下所有资源
     * @param mc MC对象
     * @return
     */
    public int queryPUGroupRes(MC mc){
        ...
    }

    /**
     * 查询该分组下所有的子分组或者摄像头等资源
     * @param mc MC对象
     * @return
     */
    public int queryPUGroupNode(MC mc) {
        ...
    }
```
案列参照 `sdk_demo` 中 `ResListFragment` 类的实现。

## 播放视频
### **TSPlayer**
在使用与播放实时视频相关的功能时，需要用到播放的工具类 `TSPlayer`</br>
`TSPlayer` 类中顶定义了众多的视频属性，包括了：视频解码方式、伴音、视频流、设备 `puid`、设备摄像头索引、录像文件 等属性( 每个属性的作用均在 `sdk_demo` 中进行了注释说明 )，具体参考 demo 中的 `TSPlayer.java` 文件</br>
`TSPlayer` 也是一个自动管理视频播放的类，我们在 `sdk` 中作了一些调用优化，开发者不需要关心视频开始和结束播放时页面资源的引用与释放，这些均交于 `TSPlayer` 进行管理，开发者只需要在开始与结束播放时调用对应的接口即可。

调用方式如下:
```java
        TSPlayer.TSPlayerBuilder builder = new TSPlayer.TSPlayerBuilder()
                .setContext(this)   // 设置Context
                .setPuid(puid)      // 要播放的设备的PUID
                .setIdx(resIdx)     // 要播放的摄像头的索引
                .setPushBlackBuffersOnStop(false)   // 是否在结束播放时清屏
                .setChannel(mMC)    // MC对象
                .setResultReceiver(receiver)        // 接收播放器底层的一些事件,比如视频的分辨率等等.
                .setSoftwareCodec(false);           // 是否使用软解码
        if (mSurfaceView instanceof SurfaceView) {
            builder.setSurfaceView((SurfaceView) mSurfaceView);     // 设置要显示的View
        } else {
            builder.setTextureView((TextureView) mSurfaceView);     // 设置要显示的View
        }
        TSPlayer play = builder.play(); // 启动播放
```

TSPlayer在退出Activity时,底层会自动停止播放,如果需要手动停止播放,那调用`stop`接口即可.
```java
        if (mPlayer != null) {
            mPlayer.stop();     // 停止播放
            mPlayer = null;
        }
```

### **PlayFragment**

DEMO里面封装了一个播放组件`PlayFragment`,该组建是一个`Fragment`,可以方便嵌套到`Activity`里面实现各种应用.比如多窗口播放时,只需要加入多个`PlayFragment`实例即可

`PlayerFragment` 实现了播放实时视频和点播录像视频，以及录像视频的进度条显示和进度调整。`PlayerFragment`可根据传入的不同参数播放对应的两种视频之一，最终程序都是调用 `TSPlayer.play()` 方法进行播放 。

`PlayFramgment`是在DEMO层封装的,可看到源码.

### **通过puid和摄像头索引播放视频**

一个设备下可能存在多个摄像头，通过查询列表，可以获得设备的`puid` 以及选中的摄像头在设备上的索引 `resIdx`</br>
那么就可以通过 `puid` 和 `resIdx`定位到一个摄像头.播放视频时,传入这两个参数即可.
``` java
    player
    .setPuid(puid)      // 要播放的设备的PUID
    .setIdx(resIdx)     // 要播放的摄像头的索引
```

实时视频播放实现案例参考 `PlayFragment` 类.

## **录像查询与回放**
录像查询与点播有两种：1. `前端存储——存储在设备中`；2. `云端存储——存储在服务器中`。</br>
录像在系统中以文件形式存放.可通过相关接口来查询到前端或云端的录像文件列表.

### 录像查询
#### 查询前端录像:
>获取目标设备 ---> 查询录像文件

可调用接口查询前端录像,查到的录像文件以`StoredFileInfo`类在参数中返回.

例:
``` java
    // 前端查询。
    // 即在设备的SG资源上，查询摄像头资源的录像。
    // 首先构建一个SG资源。一般设备只有一个SG资源，类型为"SG"，PUID为设备的PUID，索引为0.
    MCHelper.ResInfo sg = new MCHelper.ResInfo(puid, "SG", 0);
```
``` java
    /**
     * MCHelper 类
     * 传入创建的 MCHelper.ResInfo 对象以及其他参数
     * 查询前端文件
     *
     * @param mc             与服务器的连接通道，或者直连设备时，与设备的连接通道。
     * @param sg             查询的源。即从哪个存储器来查询？
     * @param camera_index   查询的目标摄像头的索引
     * @param beginSeconds   开始时间，UTC时间，秒
     * @param endSeconds     结束时间，UTC时间，秒
     * @param count          一次查询返回的最大文件个数
     * @param queryRecords   是否查询录像（true表示查询录像，否则表示查询抓拍）
     * @param files          查询到的远程文件
     * @param shouldContinue 传出参数。如果为true，表示尚未查完。
     * @return 0    表示查询成功，否则参考错误码定义
     */
    public static int queryInStorager(TSChannel mc, ResInfo sg, int camera_index, long beginSeconds, long endSeconds, int count, boolean queryRecords, List<StoredFileInfo> files, boolean[] shouldContinue)  {
        ...
    }
```
#### 查询云端录像
>获取目标设备 ---> 查询录像文件

可调用接口查询云端录像,查到的录像文件以`StoredFileInfo`类在参数中返回.

例:
``` java
    // 云端查询。
    // 即在平台的存储器上，查询摄像头资源的录像。
    // 首先构建一个IV资源。类型为"IV"，PUID 为设备的 PUID，索引为 resIdx.
    MCHelper.ResInfo iv = new MCHelper.ResInfo(puid, "IV", resIdx);
```
``` java
    /**
     * MCHelper 类
     * 查询云端文件
     *
     * @param mc           与服务器的连接通道
     * @param si           查询的目标。一般是个摄像头
     * @param beginTime    开始时间
     * @param endTime      结束时间
     * @param queryRecords 是否查询录像（true表示查询录像，否则表示查询抓拍）
     * @param files        查询到的远程文件
     * @return 0表示查询成功，否则参考错误码定义
     */
    public static int queryInStorageCell(TSChannel mc, ResInfo si, long beginTime, long endTime, boolean queryRecords, List<StoredFileInfo> files) {
        ...
    }
```

### 录像回放

查询到录像文件后,可对该文件进行点播.点播录像文件的方法与播放实时视频的方法类似,都可通过TSPlayer进行播放.

回放时,需要传入一个`StoredFileInfo`对象.

例:

```java
        TSPlayer.TSPlayerBuilder builder = new TSPlayer.TSPlayerBuilder()
            .setContext(this)                   // 设置Context
            .setStoreFile(mSFI)                 // 要回放的录像
            .setPushBlackBuffersOnStop(false)   // 是否在结束播放时清屏
            .setChannel(mMC)    // MC对象
            .setResultReceiver(receiver)        // 接收播放器底层的一些事件,比如视频的分辨率等等.
            .setSoftwareCodec(false);           // 是否使用软解码
        if (mSurfaceView instanceof SurfaceView) {
            builder.setSurfaceView((SurfaceView) mSurfaceView);     // 设置要显示的View
        } else {
            builder.setTextureView((TextureView) mSurfaceView);     // 设置要显示的View
        }
        TSPlayer play = builder.play();         // 启动播放
```

### 根据时间段回放

根据时间段回放时，传入起始时间和结束时间,如果在这个时间段内有录像,那就可以播放成功.播放时间轴会移动到录像的时间点.

同时,如果在这个时间段内有多段录像,那会自动跳到下一段.

开发者只需要根据用户选中的设备和摄像头以及录像开始结束时间等参数，构造一个`StoredFileInfo`对象,然后用这个对象进行回放,同上节所述.

我们提供了一个案例式接口来创建`StoredFileInfo`对象，开发者可以根据需求自行创建一个类似的方法：
``` java
    /**
     * 创建一个`StoredFileInfo`对象.
     *
     * @param puid     设备的puid
     * @param mSrcIdx  摄像头索引
     * @param mInCloud 录像类型 true:云端录像, false:存储在摄像头内部存储的录像
     * @param begin    录像开始时间
     * @param end      录像结束时间
     * @return 用来查询播放流的文件
     */
    public static StoredFileInfo getStreamFileWithTime(String puid, int mSrcIdx, boolean mInCloud, long begin, long end) {
        ...
        // 方法内的具体实现均为必要内容，且已在demo中标出，请开发者根据要求正确给出参数值
    }
```

## **本地录像**

SDK支持播放视频的同时进行录像.

SDK内部一个录像文件最长为15分钟，超出后更换文件.文件名会以-0,-1,-2...格式递增.保存的录像格式为 `mp4`</br>
本地录像已在 `TSPlayer` 中实现，开发者只需要在成功播放实时视频后调用相关接口即可。
>* 开始录像
``` java
    /**
     * TSPlayer 类
     * 开始本地录像
     * @param path 录像文件的绝对路径
     * @return 录像开启成功标记
     */
    public synchronized int postRecord(String path) {
        ...
    }
```
>* 结束录像
``` java
    /**
     * TSPlayer 类
     * 结束本地录像
     */
    public synchronized void stopRecord() {
        ...
    }
```
## **本地抓拍**

SDK支持播放视频的同时进行抓拍.抓拍格式为`jpg`

``` java
    /**
     * TSPlayer 类
     * 本地抓拍图片
     * @param path 图片名字的路径
     */
    public synchronized void postSnapshot(String path) {
        ...
    }
```

## **对讲**

SDK支持与设备之间双向语音对讲.

### 1. **TSTalker**
与 `TSPlayer` 相同，`TSTalker` 是针对对讲功能封装的工具类，`TSTalker` 使得sdk对讲功能的调用更加方便，其调用方式如下：
``` java
    TSTalker.TSTalkBuilder builder = new TSTalker.TSTalkBuilder()
        .setAudioEnable(2)                  //设置StreamParam.KEY_INT_AUDIO_ENABLE属性
        .setContext(this)                   //上下文对象
        .setChannel(mMC)                    //MC对象
        .setPuid(mRendingPUID)              //对讲设备的puid
        .setResultReceiver(resultReceiver); //设置回调参数
    TSTalker talker = builder.build();

    // 开启对讲
    talker.talk();
    // 按住说话
    talker.pressTalk(boolean pressed);
    // 结束对讲
    talker.stopTalk();
```

### 2. 开启对讲

>* 开启对讲功能
``` java
   /**
    * TSTalker 类
    * 开启对讲
    */
    public void talk(){
        ...
    }
```
>`StreamParam` 对象中对一些属性说明如下:
>>`StreamParam.KEY_INT_AUDIO_ENABLE`----0表示不使能；1表示使能发送音频给对方；2表示使能播放对方发来的音频；大于2表示两者都使能。</br>

在实际应用中可以对该属性设置不同的值:
- 比如如果需要双向通话,传入3即可;
- 如果需要仅收听对方的声音,传入2;
- 如果仅向对方发送声音,传入1;


开启对讲后，会获得一个 `VABundle` 类型的返回值.后续可以针对该值做一些操作.

### 3. 按住说话

实际应用中可能需要实现"按住说话"的功能.调用VAHelper.enableAudio即可.
``` java
   /**
    * TSTalker 类
    * 按住说话
    */
    public void pressTalk(boolean pressed){
        ...
    }
```

### 4. 结束对讲

``` java
    /**
    * TSTalker 类
    * 结束对讲
    */
    public void stopTalk(){
        ...
    }
```
对讲实现案例参考 `MainActivity.java` 文件。

## **云台控制**
调用以下接口即可控制云台(需要设备支持)：
``` java
    /**
     * MCHelper 类
     * 转动云台(该接口需要云台支持)
     * 上、下、左、右以、停止 的控制
     * @param mc     与服务器的连接通道
     * @param puid   云台的设备ID
     * @param resIdx 云台的资源索引
     * @param dir    -1、1、-2、2、0分别表示上、下、左、右、停止
     * @return 0表示成功，否则参考错误码定义
     */
    public static int turnPTZ(TSChannel mc, String puid, int resIdx, int dir) {
        ...
    }

    /**
     * MCHelper 类
     * 缩放图像画面（控制云台拉近、拉远，该接口需要云台支持）
     * 拉近、拉远、停止 的控制
     * @param mc     与服务器的连接通道
     * @param puid   云台的设备ID
     * @param resIdx 云台的资源索引
     * @param dir    -1、1、0分别表示拉近、拉远、停止
     * @return 0表示成功，否则参考错误码定义
     */
    public static int zoomPTZ(TSChannel mc, String puid, int resIdx, int dir) {
        ...
    }

    /**
     * MCHelper 类
     * 图像画面焦点控制 （云台控制近焦、远焦，该接口需要云台支持）
     * @param mc     与服务器的连接通道
     * @param puid   云台的设备ID
     * @param resIdx 云台的资源索引
     * @param dir    -1、1、0分别表示近焦、远焦、停止
     * @return 0表示成功，否则参考错误码定义
     */
    public static int focusPTZ(TSChannel mc, String puid, int resIdx, int dir) {
        ...
    }

    /**
     * MCHelper 类
     * 图像画面光圈控制 （云台控制增大光圈、缩小光圈，该接口需要云台支持）
     * @param mc     与服务器的连接通道
     * @param puid   云台的设备ID
     * @param resIdx 云台的资源索引
     * @param dir    -1、1、0分别表示增大光圈、减小光圈、停止
     * @return 0表示成功，否则参考错误码定义
     * @hide
     */
    public static int aperturePTZ(TSChannel mc, String puid, int resIdx, int dir) {
        ...
    }
```

## **GPS**
获取设备的 `GPS` 信息

### 1. 通过 `ReceiveResult` 的事件回调获取某个特定设备的 `GPS` 信息
调用接口：`VAHelper.start(...)`
``` java
/**
     * 启动流
     *
     * @param context 上下文对象
     * @param render  固定为null
     * @param puid    要获取的GPS设备的PUID
     * @param resType 固定为"GPS"
     * @param resIdx  固定为0。
     * @param mc      与服务器的连接通道
     * @param param   可以传入一个ResultReceiver,用来接收GPS信息.
     * @return 渲染的bundle, 用来调度
     */
    public static VABundle start(Context context, Object render, String puid, String resType, int resIdx, TSChannel mc, StreamParam param) {
        ...
    }
```
注意，需要给`StreamParam`设置一个 `ResultReceiver`，才能收到`GPS`信息。

例:
```java
// 创建回掉，GPS数据会通过回调得来。
final ResultReceiver rr = new ResultReceiver(new Handler()) {
    @Override
    protected void onReceiveResult(int resultCode, Bundle resultData) {
        super.onReceiveResult(resultCode, resultData);
        if (resultCode == VAHelper.ERROR_GPS_GOTTEN) {   // 表示获取到了GPS数据
            // 取出GPS数据
            final MCHelper.GPSDataInfo gps = resultData.getParcelable(VAHelper.KEY_GPS_DATA_INFO);
            Log.i(TAG, String.format("GPS数据获取到了：\n经度：%.04f\t纬度：%.04f", gps.mLng, gps.mLat));
        }
    }
};
StreamParam sp = new StreamParam();
sp.setParcelable(StreamParam.KEY_PARCEL_RESULT_RECEIVER, rr);
VAHelper.start(MainActivity.this, null, REND_PUID, VAHelper.RES_GPS, REND_IDX, mc, sp);
```

实现案例参考 `MainActivity.java` 文件中的 `onGPS(...)` 方法。

### 2. 通过主动查询的方式获取多个设备的 `GPS` 信息

传入一系列设备的PUID,查询这些设备的GPS信息.
如果查询到了某个设备的PUID,那对应的GPSDataInfo里面的经纬度等信息非0.
``` java
/**
     * 调用该接口需要先初始化 ArrayList<GPSDataInfo>，并填入GPSDataInfo 中的PUID
     * {@link GPSDataInfo#mPuid} mPuid;    要查询的目标设备ID PUID 必填
     *
     * @param channel   与服务器的连接通道
     * @param datas     服务器返回的GPS数据列表
     * @return
     */
    public static int queryLastGPSData(TSChannel channel, ArrayList<GPSDataInfo> datas) {
        ...
    }
```
GPSDataInfo定义如下:
```java
    public static class GPSDataInfo implements Parcelable {
        public String mPuid;    // 设备的puid
        public PeerUnit mObj;
        public String mName;

        public double mLat;     // 维度
        public double mLng;     // 经度
        public float mBearing;  // 方向
        public float mSpeed;    // 速度
        public int mAlt;        // 海拔
        public int mState;      // 状态
        public int mMaxSpeed;   // 最大速度
        public int mMinSpeed;   // 最小速度
        public long mUTC;       // UTC时间(秒)
    }
```


