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

