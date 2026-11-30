# BSP开发工程师

## 1、介绍


## 2、串口
更多见：D:\Github\GitBook\USBDevice\common.md

## 3、读写寄存器值
```
md.l 0xff8000b4 1   # AO_SEC_SD_CFG15 地址，具体地址因芯片型号而异

store read misc 0x1000000 0x0 0x440
md.b 0x1000000 0x440
```

## 4、logcat执行后dmsg命令才有日志
由于开启日志的方式是：setenv initargs $initargs printk.devkmsg=on;saveenv;reset。
```
console:/ # getprop ro.test.normal

console:/ # getprop -Z ro.test.normal
u:object_r:default_prop:s0
console:/ # getprop | grep ro.test.normal
1|console:/ # setprop ro.test.normal 123
console:/ # setprop ro.test.boottime 1234
console:/ # dmesg -wT
^C
130|console:/ # logcat
console:/ # dmesg -wT
[Tue Dec 31 23:01:16 2019] hejian bootanim * hejian bootanim *
[Tue Dec 31 23:01:33 2019] logd: logdr: UID=0 GID=2000 PID=7194 b tail=0 logMask=99 pid=0 start=0ns timeout=0ns
[Tue Dec 31 23:01:54 2019] hejian bootanim *
[Tue Dec 31 23:02:16 2019] logd: logdr: UID=0 GID=2000 PID=8786 b tail=0 logMask=99 pid=0 start=0ns timeout=0ns
[Tue Dec 31 23:02:47 2019] hejian ro.test.normal hejian ro.test.boottime
[Tue Dec 31 23:03:07 2019] logd: logdr: UID=0 GID=2000 PID=10625 b tail=0 logMask=99 pid=0 start=0ns timeout=0ns

130|console:/ # getprop -Z ro.test.normal
u:object_r:default_prop:s0
console:/ # getprop -Z ro.test.boottime
u:object_r:boottime_prop:s0
console:/ # find / -name "vendor_prop*" 2>/dev/null
/vendor/etc/selinux/vendor_property_contexts
^C
130|console:/ # cat /vendor/etc/selinux/vendor_property_contexts | head
#line 1 "device/amlogic/common/sepolicy/property_contexts"
ro.test.boottime     u:object_r:boottime_prop:s0
ro.test.normal       u:object_r:default_prop:s0
media.                  u:object_r:media_prop:s0
ro.media.               u:object_r:media_prop:s0
```

## 5、SOC
SoC（System on Chip）

efuse 电子熔丝

## 6、24MHz 晶振（24MHz Crystal Oscillator，常简称 24M 晶振）
一句话：**振荡频率固定为 24MHz 的石英晶体谐振器，给芯片提供精准的时钟基准信号**。

> MHz = 兆赫兹，24MHz = 每秒振荡 2400 万次。

MCU、SOC、USB PHY、蓝牙、WiFi、串口、内核 PLL 都需要一个稳定的时钟源，晶振就是 “心跳”：
芯片内部 PLL（锁相环）基于这个基准倍频，生成内部各种工作时钟。

1. **无源晶振（Crystal，XTAL）**
只一个石英片，**需要芯片内部自带振荡电路配合**，只有 2 引脚，最常见。
原理图标注：`XTAL 24MHz`，接芯片 XTAL_IN / XTAL_OUT，旁边配负载电容。
2. **有源晶振（Oscillator，OSC）**
内部自带振荡电路，4 脚，供电就直接输出 24MHz 方波，稳定性更好、价格贵，直接给时钟输入脚（CLK_IN）。

- 8M：老 51 单片机经典
- 12M：早期 USB、51
- **24M**：USB、很多 SOC/MCU（PY32、GD32、Amlogic 部分子系统）
- 26M：WiFi / 蓝牙超级常用
- 32.768K：RTC 实时时钟（慢时钟）