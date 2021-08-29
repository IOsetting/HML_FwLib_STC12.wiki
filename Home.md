# HML_FwLib_STC12 [ 中文 | [[EN|Home_en]]]

# 使用说明

本文仅针对Ubuntu环境用户. Windows和OSX用户请Google相应教程

## 硬件环境

为了安装, 编译和测试此封装库, 您需要准备一些硬件设备

* 运行Ubuntu的X86-64 PC
* 任意8051开发板
* STC12C5A60S2系列MCU, 若开发板已经自带MCU可以忽略
* USB2TTL转接卡, 若开发板已经自带USB2TTL可以忽略
* 若干杜邦线, 用于测试的LED模块等

## 软件环境

需要预先安装的软件
* Ubuntu20.04桌面版
* Git
* Gedit等文本编辑工具

### 命令行环境

如果仅为测试此封装库, 您只需要安装最小环境, 此环境包含SDCC和stcgal, 前者用于编译连接, 后者用于烧录, 如果您希望使用VSCode和PlatformIO, 可以忽略本接, 直接阅读下一节**IDE环境**

* 编译工具 SDCC http://sdcc.sourceforge.net/
* 烧录工具 stcgal https://github.com/grigorig/stcgal

命令行环境的安装和使用说明: [点击查看](https://github.com/IOsetting/HML_FwLib_STC12/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E7%8E%AF%E5%A2%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E4%BD%BF%E7%94%A8)


### IDE环境

IDE环境推荐使用VS Code+PlatformIO, PlatformIO是VSCode的扩展, 用于开发嵌入式设备.

* VS Code https://code.visualstudio.com/
* PlatformIO https://platformio.org/

IDE环境的安装和使用说明: [点击查看](https://github.com/IOsetting/HML_FwLib_STC12/wiki/IDE%E7%8E%AF%E5%A2%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E4%BD%BF%E7%94%A8)

