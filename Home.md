# SpadisQT 技术文档

> 📘 **权威开发文档以仓库内 `docs/` 为准**（双语，随代码同步更新）：
> [开发文档索引](https://github.com/David1934/SpadisQT/blob/main/docs/README.zh_CN.md) ·
> [架构](https://github.com/David1934/SpadisQT/blob/main/docs/architecture.zh_CN.md) ·
> [数据流](https://github.com/David1934/SpadisQT/blob/main/docs/data-flow.zh_CN.md) ·
> [API 参考](https://github.com/David1934/SpadisQT/blob/main/docs/api-reference.zh_CN.md) ·
> [构建环境](https://github.com/David1934/SpadisQT/blob/main/docs/build-environment.zh_CN.md) ·
> [移植与开发指南](https://github.com/David1934/SpadisQT/blob/main/documents/SpadisQT_%E7%A7%BB%E6%A4%8D%E4%B8%8E%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97.md)。
> 本 Wiki 提供概览与快速上手；具体细节、版本号与 API 一律以 `docs/` 为准。

## 一、项目概述
SpadisQT 是一款针对 ADAPS Photonics 公司 ADS6401 dToF（直接飞行时间）传感器的演示应用，旨在嵌入式 Linux 系统上运行。该应用通过 V4L2 框架采集传感器的原始 MIPI 数据，经专有算法库处理后转换为深度或灰度数据，并以 RGB 色彩可视化深度信息，方便用户直观解读。

- **适用传感器**：ADAPS ADS6401 dToF 传感器模组，覆盖四种模组类型 —— Spot、Small-Flood、Big FoV Flood、Big FoV V2 Flood（由内核驱动 `ads6401` 通过 `ADAPS_GET_DTOF_MODULE_STATIC_DATA` 上报当前类型）。
- **测试平台**：已在 RK3568 开发板（Linux 5.10 内核）上验证。
- **开发框架**：基于 QT 5.x 构建，依赖 V4L2 接口（因此仅支持 Linux 系统，不支持 Windows）。


## 二、核心功能
1. **数据采集**：通过 V4L2 框架与传感器交互，获取原始 MIPI 数据。
2. **数据处理**：利用专有算法库将原始数据转换为深度图、灰度图、**点云**（算法库 ≥ 3.5.6）及**点直方图**数据。
3. **可视化展示**：将深度信息转换为 RGB 色彩进行展示，提升可读性。
4. **模块识别**：通过 `ADAPS_GET_DTOF_MODULE_STATIC_DATA` ioctl 命令，从 Linux 内核驱动（`ads6401`）获取当前传感器模组类型。
5. **辅助工具**：提供 CRC 校验、文件操作、图像格式转换（如 NV12 转 RGB、YUYV 转 RGB）等工具函数。
6. **系统集成**：支持单例运行控制、信号处理（如 SIGINT、SIGTERM 等）、环境变量配置等。


## 三、技术架构与依赖
### 3.1 核心依赖
- **操作系统**：嵌入式 Linux（测试通过 Linux 5.10 内核）。
- **开发框架**：QT 5.x（用于 GUI 构建）。
- **底层接口**：V4L2（视频捕获接口，用于与传感器交互）。
- **算法支持**：ADAPS 专有 dToF 数据处理算法库。


### 3.2 硬件支持
- **开发板**：RK3568（已验证），需支持 QT 环境。
- **传感器**：ADAPS ADS6401 dToF 传感器模组。


## 四、构建与部署
### 4.1 前置条件
- 开发板需预装 Linux 系统（推荐 5.10 内核）并支持 QT 5.x 环境。
- 确保传感器驱动（`ads6401`）已正确安装，且 V4L2 设备节点可访问（如 `/dev/video0` 等，具体路径见 `common.h`）。


### 4.2 构建步骤
1. 确保安装 Qt 开发环境 (包含 QMake)

1. 克隆仓库: git clone https://github.com/David1934/SpadisQT.git
 
1. 进入项目目录
 
1. 执行 qmake SpadisQT.pro 或 qmake SpadisQT_console.pro
 
1. 执行 make

### 4.3 部署步骤  
按以下步骤将 SpadisQT 部署到开发板：

#### **步骤 1：创建必要目录**  
执行以下命令：  
```bash
mkdir -p /vendor/lib64
mkdir -p /vendor/etc/camera
mkdir -p /data/vendor/camera
```

#### **步骤 2A：通过 SSH 复制文件**
若开发板支持 SSH，使用以下命令（请替换你的实际构建路径和 IP 地址）：

```
scp /您的/构建/路径/libadaps_swift_decode.so root@[开发板IP]:/vendor/lib64/
scp /您的/构建/路径/libAdapsSender.so root@[开发板IP]:/vendor/lib64/
scp /您的/构建/路径/adapsdepthsettings.xml root@[开发板IP]:/vendor/etc/camera/
scp /您的/构建/路径/SpadisQT root@[开发板IP]:/usr/bin/
scp /您的/构建/路径/SpadisQT_console root@[开发板IP]:/usr/bin/
例如：
scp Z:\for_docker\david\rk_build2025\app\SpadisQT\libadaps_swift_decode.so root@[fe80::5047:afff:fe7a:1234]:/vendor/lib64/
scp Z:\for_docker\david\rk_build2025\app\SpadisQT\libAdapsSender.so root@[fe80::5047:afff:fe7a:1234]:/vendor/lib64/
scp Z:\for_docker\david\rk_build2025\app\SpadisQT\adapsdepthsettings.xml root@[fe80::5047:afff:fe7a:1234]:/vendor/etc/camera/
scp Z:\for_docker\david\rk_build2025\app\SpadisQT\SpadisQT root@[fe80::5047:afff:fe7a:1234]:/usr/bin/
scp Z:\for_docker\david\rk_build2025\app\SpadisQT\SpadisQT_console root@[fe80::5047:afff:fe7a:1234]:/usr/bin/
```

#### **步骤 2B：通过 ADB 复制文件**
若使用 ADB，使用以下命令（请替换你的实际构建路径）：

```
adb push /您的/构建/路径/libadaps_swift_decode.so /vendor/lib64/
adb push /您的/构建/路径/libAdapsSender.so /vendor/lib64/
adb push /您的/构建/路径/adapsdepthsettings.xml /vendor/etc/camera/
adb push /您的/构建/路径/SpadisQT /usr/bin/
adb push /您的/构建/路径/SpadisQT_console /usr/bin/
例如：
adb push Z:\for_docker\david\rk_build2025\app\SpadisQT\libadaps_swift_decode.so /vendor/lib64/
adb push Z:\for_docker\david\rk_build2025\app\SpadisQT\libAdapsSender.so /vendor/lib64/
adb push Z:\for_docker\david\rk_build2025\app\SpadisQT\adapsdepthsettings.xml /vendor/etc/camera/
adb push Z:\for_docker\david\rk_build2025\app\SpadisQT\SpadisQT /usr/bin/
adb push Z:\for_docker\david\rk_build2025\app\SpadisQT\SpadisQT_console /usr/bin/
```

#### **步骤 3：设置可执行权限**
```
chmod +x /usr/bin/SpadisQT
chmod +x /usr/bin/SpadisQT_console
```


#### **步骤 4：运行应用**
```
/usr/bin/SpadisQT
或
/usr/bin/SpadisQT_console
```
![SpadisQT](vx_images/411679556486902.png)


## 五、代码模块功能解析
 详见[function_description](function_description)

## 六、许可证信息
SpadisQT 遵循以下开源许可证：
1. **GNU LGPLv3**：详细条款见项目根目录 `LICENSE` 文件。
2. **QT LGPL**：基于 QT 5.15 的 LGPL 许可，详情参考 [QT 官方文档](https://doc.qt.io/archives/qt-5.15/lgpl.html)。


## 七、联系方式
如有技术问题或支持需求，请联系：[ADAPS Photonics](https://adapsphotonics.com/)。