# 拍鸟快选 (BirdStudio) 隐私政策 / Privacy Policy

> **生效与最后更新日期 / Effective & Last Updated:** 2026-12

---

## 中文版：拍鸟快选 (BirdStudio) 隐私政策

感谢使用 **拍鸟快选 BirdStudio**。我们高度重视生态与野生鸟类摄影师的作品版权与个人隐私保护。本应用定位为 **100% 纯本地离线桌面工具**，特此向您清晰说明数据处理方式：

### 1. 零个人数据与照片收集
- **不上传任何图像或元数据：** 您通过本应用打开的所有相机 RAW 原片（如 `.ARW`、`.CR3`、`.NEF`）及 `.JPG` 照片、拍摄时间、相机参数、EXIF GPS 经纬度坐标，均 **100% 仅在您的本地计算机内存与硬盘中读取与处理**，绝不会传输至开发者或任何第三方服务器。
- **不收集账号与遥测信息：** 本应用无需注册登录，不包含任何广告 SDK、行为追踪器或后台遥测统计组件。

### 2. 本地文件读写权限说明（Windows 桌面桥 `runFullTrust` 权限）
作为 Windows 桌面应用程序，软件仅在您主动选择拍摄文件夹或执行操作时，在本地执行以下读写：
- 在您指定的照片目录中生成无损 `.xmp` 元数据侧车文件、选片本地索引缓存（`.birdstudio_gui_cache.json`）及您主动导出的裁切 JPG / 汇总表格，**绝不修改相机原始 RAW 文件内容**；
- 在系统标准应用数据目录（`%LOCALAPPDATA%\BirdStudio`）保存您的界面偏好设置、WebView2 视图状态与本地错误日志。卸载应用后您可随时删除该本地文件夹。

### 3. 本地回环通信说明
软件桌面界面组件（Microsoft Edge WebView2）与本地推理引擎之间仅通过本机回环地址（`127.0.0.1`）在您电脑内部交换界面数据，不监听局域网或公网连接，也不发起任何外部互联网请求。

### 4. 政策更新与联系方式
如本隐私政策发生更新，我们将在本页面发布最新版本。如您对隐私保护有任何疑问，欢迎提交 Issue 联系我们：https://github.com/fomalhautjh/birdstudio-privacy/issues

---

## English Version: BirdStudio Privacy Policy

**BirdStudio** is a 100% local, offline Windows desktop application for wildlife and bird photographers. Your privacy and copyright over your photographs are strictly protected:

### 1. No Data Collection or Transmission
- **100% Local Processing:** All camera RAW/JPEG decoding, AI bird detection, species classification, portrait scoring, and Adobe Lightroom `.xmp` sidecar generation run entirely offline on your local device.
- **Zero Uploads & Zero Telemetry:** BirdStudio does not collect, store, transmit, or share any photographs, EXIF/GPS metadata, personal information, device identifiers, or usage analytics with any external server or third party. No user account or internet connection is required.

### 2. Local Disk Access (`runFullTrust` Desktop Capability)
BirdStudio accesses local files strictly within folders explicitly opened by you to read photo previews and write non-destructive `.xmp` sidecars or user-requested exports, and stores local UI preferences under `%LOCALAPPDATA%\BirdStudio`. Original camera RAW image data is never modified.

### 3. Local Loopback Communication
The desktop UI host (Microsoft Edge WebView2) communicates with the local inference backend exclusively via `127.0.0.1` loopback on your machine and makes no outbound internet connections.

### 4. Contact Us
If you have any questions about this Privacy Policy, please contact us via GitHub Issues: https://github.com/fomalhautjh/birdstudio-privacy/issues
