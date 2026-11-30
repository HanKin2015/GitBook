# 节点学习说明

# 1、按键adc电压
```
cat /sys/bus/iio/devices/iio\:device0/in_voltage3_input
```

# 2、调试节点
前提条件内核编译需要添加参数才能创建/sys/kernel/debug文件夹
```
mount debugfs none /sys/kernel/debug
```

# 3、gpio
```
cd /sys/class/gpio
echo 234 > export
echo out > gpio234/direction
echo 0 > gpio234/value

cat /d/gpio

on property:sys.hankin.reset=1
    write /sys/class/gpio/export 234
    write /sys/class/gpio/gpio234/direciton out
    write /sys/class/gpio/gpio234/value 0
```

# 4、内核编译参数
```
zcat /proc/config.gz
```

# 5、寄存器节点
打印寄存器值：
```
for offset in $(seq 0 4 0x0F); do
addr=$((0xfe066000 + offset))
printf "A[0x%02X] = 0x%08X\n" $offset $(devmem $addr)
done

i=0; while [ $i -le 72 ]; do reg=$(printf "0xfe0660%02x" $i); echo $reg > /d/aml_reg/paddr; echo -n "$reg : "; cat /d/aml_reg/paddr; i=$((i+4)); done
```

# 6、
```
cat /proc/iomem
```

它是内核导出的**系统物理内存资源分布图**，展示整个物理地址空间的分配情况：哪些物理地址被谁占用、是 MMIO 寄存器还是 DDR 内存。

全部都是**物理地址**，不是虚拟地址。