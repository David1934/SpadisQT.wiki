# SpadisQT 应用程序功能介绍

> 📘 本页为模块级概览。完整、随代码更新的 API 与数据结构请参阅仓库内权威文档：
> [API 参考](https://github.com/David1934/SpadisQT/blob/main/docs/api-reference.zh_CN.md) ·
> [数据流](https://github.com/David1934/SpadisQT/blob/main/docs/data-flow.zh_CN.md) ·
> [架构](https://github.com/David1934/SpadisQT/blob/main/docs/architecture.zh_CN.md)。

## 一、核心概述  
SpadisQT是基于ADAPS ADS6401 dToF传感器的演示应用，运行于嵌入式Linux系统（如RK3568，Linux 5.10内核）。其核心功能是通过V4L2框架采集传感器原始MIPI数据，经专有算法库处理生成深度图、灰度图、点云或点直方图数据，并以RGB色彩可视化展示。应用支持 Spot、Small-Flood、Big FoV Flood、Big FoV V2 Flood 四种 dToF 模组，依赖QT 5.x构建，仅支持Linux系统（因需使用Linux的V4L2 API）。

## 二、模块划分与功能解析  

![Classes_in_SpadisQT](vx_images/51539171388015.png)
### 1. 应用入口与全局控制模块  
**核心文件**：`main.cpp`、`globalapplication.cpp`、`globalapplication.h`  

#### 功能描述：  
- **程序启动与初始化**：`main.cpp`作为入口，初始化QT应用实例（`GlobalApplication`），控制单实例运行（通过`QLockFile`），注册Linux信号处理（如`SIGINT`、`SIGSEGV`），启动主窗口（`MainWindow`）。  
- **全局状态管理**：`GlobalApplication`继承自`QApplication`，管理全局配置参数，包括：  
  - 传感器类型（RGB/dToF）、工作模式（如dToF的`WK_DTOF_PCM`/`WK_DTOF_FHR`，RGB的`NV12`/`YUYV`）；  
  - 环境类型（室内/室外）、测量模式（常规/短距/全距）、帧率、功耗模式等；  
  - 深度图可视化范围（灰度/实际距离的映射范围）。  
- **模块注册与访问**：提供`V4L2`（视频采集）和`Misc_Device`（硬件交互）实例的注册与全局访问接口，实现跨模块资源共享。  
- **命令行参数解析**：处理启动参数（如指定工作模式、保存帧数、UI测试模式等），覆盖默认配置。  

#### 关联组件：
  依赖`GlobalApplication`（全局应用状态）、`MainWindow`（主窗口）、`QLockFile`（单例控制）。

### 2. 主窗口与UI交互模块  
**核心文件**：`mainwindow.cpp`、`mainwindow.h`  

#### 功能描述：  
- **UI组件管理**：提供可视化界面，包含启动/停止采集按钮、深度图显示区域、帧率/丢帧率等状态信息展示，支持快捷键操作。  
- **数据可视化**：接收处理后的深度图或灰度图数据（`QImage`格式），实时渲染并显示；通过颜色映射（如不同深度对应红/黄/绿等颜色）增强深度信息可读性。  
- **线程交互**：与后台数据处理线程（`FrameProcessThread`）通过信号槽通信，触发数据采集、停止指令，接收处理后的帧数据更新UI。  
- **信号处理转发**：接收`main.cpp`传递的Linux信号（如退出信号），执行相应逻辑（如释放资源、关闭窗口）。  

#### 关联组件：
依赖`FrameProcessThread`（帧处理）、`GlobalApplication`（全局配置）、`Misc_Device`（设备交互）、`Host_Communication`（主机通信）。

### 3. 硬件交互模块  
**核心文件**：`misc_device.cpp`、`misc_device.h`、`adaps_dtof_uapi.h`  

#### 功能描述：  
- **硬件设备访问**：通过Linux字符设备（`/dev/ads6401_misc`）与内核驱动（`ads6401`）交互，使用`ioctl`命令获取模块静态数据（如`ADAPS_GET_DTOF_MODULE_STATIC_DATA`）。  
- **内存映射（MMAP）**：映射内核缓冲区到用户空间，用于高效传输EEPROM数据、传感器配置脚本（`sensor_reg_setting`、`vcsel_reg_setting`）、ROI坐标数据等。  
- **EEPROM数据管理**：解析EEPROM中的校准数据（如TDC延迟、噪声参数、深度偏移量），提供接口供算法模块（`adaps_dtof`）调用以优化深度计算。  
- **脚本解析**：加载并解析传感器/VCSEL寄存器配置脚本（含注释和换行处理），提取配置项用于硬件参数初始化。  


### 4. dToF数据处理核心模块  
**核心文件**：`adaps_dtof.cpp`、`adaps_dtof.h`、`depthmapwrapper.h`

#### 功能描述：  
- **原始数据解码**：调用专有算法库（如`DepthMapWrapperProcessFrame`），将传感器原始MIPI数据解码为16位深度图（低14位为距离，最大量程扩展到16.384 m；高2位为置信度），并可同时输出点云（`pc_pkt_t`）与点直方图（`SpotHistogram`）数据。  
- **帧完整性校验**：通过`FrameLossChecker`检查帧ID连续性，计算丢帧率，评估数据传输稳定性。  
- **ROI（感兴趣区域）处理**：校验ROI坐标合法性（是否超出分辨率），根据锚点偏移（`rowOffset`/`colOffset`）校准坐标，过滤无效区域。  
- **深度可视化辅助**：将深度值归一化为0-255灰度值，结合基础颜色映射生成RGB图像，供UI模块显示。  


### 5. 视频采集模块  
**核心文件**：`v4l2.cpp`、`v4l2.h`  

#### 功能描述：  
- **V4L2框架交互**：初始化视频设备（`/dev/videoX`），配置采集格式（如分辨率、数据格式），通过`ioctl`启动/停止数据流。  
- **原始数据捕获**：从V4L2缓冲区读取传感器输出的原始数据（dToF的MIPI数据或RGB的NV12/YUYV数据），传递给`FrameProcessThread`处理。  
- **缓冲区管理**：维护V4L2缓冲区队列，实现数据的高效循环采集，避免阻塞。  


### 6. 后台处理线程模块  
**核心文件**：`FrameProcessThread.cpp`、`FrameProcessThread.h`  

#### 功能描述：  
- **数据处理流水线**：在后台线程中接收V4L2采集的原始数据，调用`adaps_dtof`模块解码生成深度图，转换为UI可显示的`QImage`格式。  
- **帧率控制**：根据配置的帧率（如15FPS、60FPS）调节处理节奏，避免UI卡顿。  
- **信号槽通信**：向`MainWindow`发送处理后的帧数据（`QImage`）和状态信息（如帧率、丢帧率），接收启动/停止指令。  

#### 关键功能  
1. **线程初始化与资源管理**  
   - 构造函数中初始化传感器参数（`sns_param`），包括传感器类型、工作模式、环境类型等（从`GlobalApplication`获取）。  
   - 创建`V4L2`实例（用于视频采集）和`ADAPS_DTOF`实例（用于dToF数据解码，嵌入式环境下），并注册`V4L2`实例到全局应用。  
   - 通过信号槽关联`V4L2`的帧数据信号（`rx_new_frame`）与自身的帧处理槽函数（`new_frame_handle`），实现数据接收。  

2. **帧数据处理**  
   - **新帧处理（`new_frame_handle`）**：接收`V4L2`发送的原始帧数据，根据帧类型（如dToF原始灰度数据、NV12等）进行处理：  
     - 若启用帧保存（通过环境变量或配置），调用`save_frame`保存原始帧为二进制文件（如`.nv12`、`.raw_depth`）。  
     - 对dToF数据，调用`adaps_dtof->dtof_frame_decode`进行解码，生成深度数据（`depth_buffer`）。  
     - 跳过解码模式下，直接填充RGB缓冲区用于UI显示。  
   - **状态信息更新**：通过`info_update`槽函数接收`V4L2`的设备状态（如帧率、温度），封装后发送信号（`update_runtime_display`）更新UI。  

3. **资源释放**  
   - 析构函数释放`V4L2`、`ADAPS_DTOF`、`Utils`实例及各类数据缓冲区（`rgb_buffer`、`depth_buffer`等），避免内存泄漏。  


#### 关联组件  
- 依赖`V4L2`（获取原始帧数据）、`ADAPS_DTOF`（dToF数据解码，嵌入式环境）、`Utils`（帧保存、格式转换工具）。  
- 通过信号槽与`MainWindow`交互（发送帧数据用于显示、发送状态信息更新UI）。  


### 7. 工具函数模块  
**核心文件**：`utils.cpp`、`utils.h`  

#### 功能描述：  
- **数据校验**：提供CRC8/CRC32计算（用于数据完整性校验）、MD5哈希（可能用于文件校验）。  
- **文件操作**：二进制文件读写（保存/加载原始数据或深度图）、循环加载回放文件（支持原始数据/深度数据回放）。  
- **图像格式转换**：实现NV12→RGB、YUYV→RGB的格式转换（将传感器原始格式转为UI可显示的RGB格式）。  
- **调试辅助**：`hexdump`函数以十六进制打印数据缓冲区，便于调试原始数据；生成测试图案（如全0、0x55、递增序列）用于硬件测试。  


### 8. 主机通信模块  
**核心文件**：`host_comm.cpp`、`host_comm.h`  

#### 功能描述：  
- **模块信息上报**：向主机发送模块静态数据（通过`report_module_static_data`），包括模块类型（SPOT/FLOOD）、EEPROM容量、校准参数、驱动/算法库版本等。  
- **异步通信**：使用异步缓冲区分配与发送机制，高效传输数据（如EEPROM数据、状态信息），支持命令响应（如主机控制指令）。  


### 9. 公共定义模块  
**核心文件**：`common.h`、`adaps_dtof_uapi.h`  

#### 功能描述：  
- **枚举定义**：统一模块类型（`MODULE_TYPE_SPOT`/`MODULE_TYPE_FLOOD`）、工作模式（dToF/RGB的不同输出格式）、错误码等，确保跨模块类型一致性。  
- **数据结构**：定义内核与用户空间交互的数据结构（如`adaps_dtof_module_static_data`），包含模块类型、EEPROM信息、版本号等，用于`ioctl`命令的数据传输。  


## 三、模块交互关系  
1. **数据流向**：  
   传感器原始数据 → V4L2采集模块 → FrameProcessThread（后台处理） → adaps_dtof（解码/校验） → MainWindow（UI显示）。  

2. **依赖关系**：  
   - `GlobalApplication`为所有模块提供全局配置和硬件实例访问；  
   - `utils`模块为各模块提供通用工具（如CRC、文件操作、格式转换）；  
   - `misc_device`为`adaps_dtof`提供EEPROM校准数据，优化深度计算；  
   - `host_comm`依赖`misc_device`获取模块信息，向主机上报状态。  



通过以上模块的协同，SpadisQT实现了dToF传感器数据的采集、处理、可视化及主机交互的完整功能，为ADS6401传感器提供了便捷的演示与调试工具。

## 四、V4L2框架相关流程说明：
1. **初始化阶段**：  
   通过构造函数加载传感器参数（工作模式、设备节点等），`init()`方法预设不同模式（如DTOF的PHR/FHR模式、RGB的NV12/YUYV模式）的基础配置（分辨率、像素格式等）。

2. **设备准备阶段**：  
   - 打开媒体设备和视频设备，通过媒体控制器接口枚举实体，找到传感器子设备节点。  
   - 针对嵌入式环境，通过`VIDIOC_SUBDEV_S_FMT`配置子设备的采集宽高；通用流程中通过`VIDIOC_S_FMT`设置视频设备的输出格式。

3. **缓冲区管理**：  
   通过`VIDIOC_REQBUFS`申请缓冲区，`VIDIOC_QUERYBUF`查询缓冲区信息并通过`mmap`映射到用户空间，实现零拷贝数据访问。

4. **流传输阶段**：  
   - 启动流：`VIDIOC_STREAMON`开启传输，缓冲区入队等待数据。  
   - 捕获帧：`VIDIOC_DQBUF`获取填充好的缓冲区，处理后通过`VIDIOC_QBUF`重新入队，形成循环。

5. **停止与释放**：  
   停止流传输后，解除缓冲区映射并关闭设备文件描述符，释放资源。


### 常见的v4l2 camera ioctl命令：
|     操作      |       关键ioctl命令        |            作用            |
| ------------- | ------------------------- | ------------------------- |
| 枚举媒体实体   | `MEDIA_IOC_ENUM_ENTITIES` | 查找传感器子设备节点         |
| 设置子设备格式 | `VIDIOC_SUBDEV_S_FMT`     | 配置传感器采集宽高（嵌入式） |
| 设置视频格式   | `VIDIOC_S_FMT`            | 配置输出分辨率、像素格式     |
| 申请缓冲区     | `VIDIOC_REQBUFS`          | 申请指定数量的缓冲区         |
| 查询缓冲区信息 | `VIDIOC_QUERYBUF`         | 获取缓冲区地址和长度         |
| 启动流传输     | `VIDIOC_STREAMON`         | 开始视频数据采集            |
| 缓冲区入队     | `VIDIOC_QBUF`             | 将空闲缓冲区加入采集队列     |
| 缓冲区出队     | `VIDIOC_DQBUF`            | 获取填充好数据的缓冲区       |
| 停止流传输     | `VIDIOC_STREAMOFF`        | 停止视频数据采集            |

### 如何获得当前SoC平台下，mipi raw data的实际大小（**total_bytes_per_line**）
可以参考SpadisQT项目v4l2.cpp的如下代码 41-46行
```
int V4L2::Capture_frame()
{
    struct v4l2_buffer  v4l2_buf;
    struct v4l2_plane v4l2_planes[FMT_NUM_PLANES];
    int bytesused;
    struct timeval tv;
    long currTimeUsec;

    if (0 == fd || ioctl(fd, VIDIOC_DQBUF, &v4l2_buf) == -1) {
        DBG_ERROR("Fail to dequeue buffer, fd: %d errno: %s (%d)...", fd,
            strerror(errno), errno);
        return 0 - __LINE__;
    }

    if (V4L2_BUF_TYPE_VIDEO_CAPTURE_MPLANE == buf_type)
        bytesused = v4l2_buf.m.planes[0].bytesused;
    else
        bytesused = v4l2_buf.bytesused;

    gettimeofday(&tv,NULL_POINTER);
    rxFrameCnt++;

    if (0 == firstFrameTimeUsec)
    {
        firstFrameTimeUsec = tv.tv_sec*1000000 + tv.tv_usec;

        switch (pixel_format) {
            case V4L2_PIX_FMT_YUYV:
                bits_per_pixel = 12;
                break;

            case V4L2_PIX_FMT_NV12:
                bits_per_pixel = 12;
            break;

            case V4L2_PIX_FMT_SBGGR8:
            default:
                bits_per_pixel = 8;
                break;
        }
        total_bytes_per_line = bytesused/snr_param.raw_height;
        payload_bytes_per_line = (snr_param.raw_width * bits_per_pixel)/8;
        padding_bytes_per_line = total_bytes_per_line - payload_bytes_per_line;
        DBG_NOTICE("------frame raw size: %d X %d, bits_per_pixel: %d, payload_bytes_per_line: %d, total_bytes_per_line: %d, padding_bytes_per_line: %d, frame_buffer_size: %d---\n",
            snr_param.raw_width, snr_param.raw_height,
            bits_per_pixel, payload_bytes_per_line, total_bytes_per_line, padding_bytes_per_line, bytesused);
    }
    else {
        currTimeUsec = tv.tv_sec*1000000 + tv.tv_usec;
        streamed_timeUs = (currTimeUsec - firstFrameTimeUsec);
        mipi_rx_fps = (rxFrameCnt * 1000000) / streamed_timeUs;
    }
```

在rk3568 Linux系统下，输出如下

```
[2025-08-28 14:49:52.269.640.648] NOTICE: <v4l2.cpp-Capture_frame() 769> ------script_loaded: 0, workmode: 2, frame raw size: 4104 X 32, bits_per_pixel: 8, payload_bytes_per_line: 4104, total_bytes_per_line: 4352per_line: 248, frame_buffer_size: 139264---
```


## 五、misc设备功能说明：
### 我司自定义的ioctl命令(操控misc_dev设备)：

|             操作             |               ioctl命令                |                                      作用                                       |
| ---------------------------- | ------------------------------------- | ------------------------------------------------------------------------------- |
| 获取dToF模组常量参数          | `ADAPS_GET_DTOF_MODULE_STATIC_DATA`   | 获取模组类型,内置标定参数eeprom容量,otp参数,eeprom标定数据等*                        |
| dToF参数初始化                | `ADAPS_SET_DTOF_INITIAL_PARAM`        | 设置dToF初始参数                                                                 |
| 获取dToF模组运行时状态参数     | `ADAPS_GET_DTOF_RUNTIME_STATUS_PARAM` | 获取模组内部温度，需要的vop电压和pvdd电压等                                         |
| 获取dToF模组曝光相关寄存器的值 | `ADAPS_GET_DTOF_EXPOSURE_PARAM`       | 获取模组配置的粗曝光、精曝光、灰度曝光，激光周期的寄存器值，以便传给算法库              |
| 获取指定寄存器的值             | `ADTOF_GET_DEVICE_REGISTER`           | 获取指定寄存器的值，该功能主要用于与PC端SpadisApp通讯，上报给PC端                     |
| 修改指定寄存器的值             | `ADTOF_SET_DEVICE_REGISTER`           | 修改指定寄存器的值，该功能主要用于与PC端SpadisApp通讯，方便用户在上位机临时修改寄存器值 |

* 当使用ADAPS_GET_DTOF_MODULE_STATIC_DATA上报模组的常量参数时，标定数据eeprom的内容，并不是直接由ioctl命令本身来传输，而是使用提前mmap好的Linux kernel space和user space共享的内存空间来存储，参考misc_device.cpp的构造函数相关代码：
```
Misc_Device::Misc_Device()
{
    ...
    if ((fd_4_misc = open(devnode_4_misc, O_RDWR)) == -1)
    {
        DBG_ERROR("Fail to open device %s , errno: %s (%d)...", 
            devnode_4_misc, strerror(errno), errno);
        return;
    }

    if (0 != fd_4_misc)
    {
        mmap_buffer_base = mmap(NULL_POINTER, mmap_buffer_max_size, PROT_READ | PROT_WRITE, MAP_SHARED, fd_4_misc, 0);
        if (mmap_buffer_base == MAP_FAILED) {
            DBG_ERROR("Failed to mmap buffer, mmap_buffer_max_size: %d...", mmap_buffer_max_size);
            return;
        }
        mapped_eeprom_data_buffer = (u8* ) mmap_buffer_base;
        ...
    }
}


```

## 六、几个重要的编译开关功能说明：
|                  编译开关                  |               所在文件                |                                作用                                |
| ----------------------------------------- | ------------------------------------ | ------------------------------------------------------------------ |
| RUN_ON_EMBEDDED_LINUX                     | SpadisQT.pro                         | 定义它，则运行在嵌入平台，否则运行在PC上Linux系统，操控电脑上的rgb摄像头 |
| STANDALONE_APP_WITHOUT_HOST_COMMUNICATION | SpadisQT.pro 或 SpadisQT_console.pro | 定义它，则编译生成独立的应用，不与PC端SpadisApp通讯                    |
| CONSOLE_APP_WITHOUT_GUI                   | SpadisQT_console.pro                 | 定义它，则编译生成无GUI界面的命令行应用                                |

## 七、算法库(libadaps_swift_decode.so)配套的adapsdepthsettings.xml文件：
```
<?xml version="1.0" encoding="utf-8" ?>
<!-- copy this file to "SpadisPC\out\x64\Debug" for windows and to /vendor/etc/camera for linux&android	-->
<Algorithm>
    <UseMultiThread>false</UseMultiThread>
	<IndoorOffset>0.000</IndoorOffset>
	<OutdoorOffset>0.000</OutdoorOffset>
	<FhrFullOffset>0.000</FhrFullOffset>
	<OutdoorFhrFullOffset>0.000</OutdoorFhrFullOffset>
	<!-- ConvolutionType now is set to 0:CPU 、1:NEON 、2:DSP(Android) or AVX (windows)	-->
	<ConvolutionType>1</ConvolutionType>
	<IsUndistort>true</IsUndistort>

	<!-- SM8450 and windows:1032  SM8250:1040  SM8550:1040 Hisilicon:1056 RK3568/RK3588:1280-->
    <BufferWidthPHR>1280</BufferWidthPHR>

	<!-- SM8450 and windows:4104  SM8250:4112  SM8550:4112 Hisilicon:4128 RK3568/RK3588:4352 -->
	<BufferWidthFHR>4352</BufferWidthFHR>
	<IsConfidenceFilterUsed>false</IsConfidenceFilterUsed>
	<IsAntiCrosstalk>false</IsAntiCrosstalk>
	<MultiPeakMinbinThreshold>10</MultiPeakMinbinThreshold>
	<!-- time bin interval : 125, 250 or 500 -->
	<TimeBinInterval>250</TimeBinInterval>
	<!-- Module Type 0:Spots module, 1:array module -->
	<ModuleType>0</ModuleType>
	<!-- FrameAccumulateCount -->
	<FrameAccumulateCount>1</FrameAccumulateCount>
</Algorithm>
```

注意：
 1. adapsdepthsettings.xml需要拷贝到开发板的/vendor/etc/camera/，详见“构建步骤”章节
 2. BufferWidthFHR的作用是告诉算法库输入的帧buffer的每一行有多少个字节，以便算法库跳过padding字节正确找到下一行，该配置要根据所用的SoC平台，
    获得正确的值（参考第四节），来进行修改。
