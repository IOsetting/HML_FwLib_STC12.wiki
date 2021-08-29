# 安装sdcc

## 选项1:apt方式

Ubuntu20.04自带的sdcc版本为3.8.0, 可以直接通过`apt install sdcc`安装
```bash
# 查看版本
apt-cache show sdcc
# 安装
sudo apt install sdcc
```

## 选项2:编译方式

sdcc的安装说明在 http://sdcc.sourceforge.net/doc/sdccman.pdf 

1. 前往 https://sourceforge.net/projects/sdcc/files/sdcc/ 当前最新版本为4.1.0, 下载最新的4.1.0源码. 
1. 解压`tar -xvjf sdcc-src-4.1.0.tar.bz2`
1. 配置`./configure`, 过程中提示gputils需要安装, 通过`apt install gputils`安装, 再次`./configure`未再报错, 但是提示这个gputils比较旧, 有些设备不支持, 先忽略
1. 编译`make`, 过程中提示缺texinfo, 通过`apt install texinfo`安装, 然后再make. 需要说一下的是编译时间很长, 如果仅仅需要编译C51, 可以在配置时禁掉其他一些不需要的芯片.
1. 安装`sudo make install`

### 检查和测试安装好的sdcc

1. 执行`sdcc --version`看看输出是否正确, 执行`sdcc --print-search-dirs`查看库文件的位置. 默认的8051的库文件位置为`/usr/local/share/sdcc/include/mcs51/`
2. 写一段代码test001.c, 
```c
char test;

void main(void) {
  test = 0;
}
```
用sdcc编译, 如果生成结果文件正常没有报错, 就说明安装没问题
```bash
# 这一步会产生test001.asm等文件
sdcc -c test001.c
# 这一步会产生test001.ihx等文件
sdcc test001.c
```

# 安装stcgal

根据Github上项目首页的说明, 直接用`pip3 install stcgal`安装, 然后执行`stcgal -h`查看输出

### 测试安装好的stcgal
烧录使用stcgal, [这个页面](https://github.com/grigorig/stcgal/blob/master/doc/USAGE.md)下有详细的使用方法, 对于STC89C52使用`-P stc89`, 对于STC12C5A60S2系列, 使用`-P stc12`
```bash
stcgal -P stc12 test002.ihx 

Waiting for MCU, please cycle power: done # 这里要关闭再打开电源
Target model:
...
Writing flash: 640 Bytes [00:00, 1844.10 Bytes/s]                                             
Setting options: done
Disconnected!
```
烧录完就会自动运行. 

### 使用不同的烧录波特率

默认的波特率为19200, 写入较慢, 对于STC89C52RC/STC12C5A60S2系列可以直接使用115200的波特率, 用`-b`参数指定
```bash
stcgal -P stc89 -b 115200 test002.ihx
```

### 使用不同的COM口

如果同时有多个com口, 用`-p`指定端口
```bash
stcgal -P stc89 -b 115200 dist/89/89.hex -p /dev/ttyUSB1
```

### 显示更多提示

使用`-D`参数能显示出串口的交互信息


# 编译测试封装库

Git导出到本地
```bash
git clone https://github.com/IOsetting/HML_FwLib_STC12.git
```
编译, 默认MCU为STC12C5A60S2
```bash
cd HML_FwLib_STC12/usr/
make
```
如果您的MCU是其它型号, 需要自行修改usr目录下的`Makefile.config`文件, 将下面这行修改为您的MCU型号
```
MCU       ?= STC12C5A60S2
```
连接好USB2TTL至开发板后, 烧录
```bash
stcgal -P stc12 -b 115200 --protocol stc12 ../obj/output.ihx
```
烧录完成后, 可以通过Cutecom连接串口, 波特率使用9600, 如果一切正常, 可以看到MCU每隔0.5秒输出的"Hello World!".

