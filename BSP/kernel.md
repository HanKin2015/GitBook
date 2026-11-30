# 内核

# 1、内核日志
查看内核日志级别：
```
cat /proc/sys/kernel/printk
1       4       1       7

```

修改内核日志级别：
```
echo 8 > /proc/sys/kernel/printk
echo "8 4 1 7" > /proc/sys/kernel/printk
8       4       1       7
```

# 2、pr_debug级别
为何还是不能打印pr_debug日志？`pr_debug` **不是只受 printk 日志级别控制**
```
current console_loglevel=8
default=4
minimum=1
boot=7
```

重点查看**当前正在运行内核的编译配置（.config）**：
```
mount -t debugfs none /sys/kernel/debug
zcat /proc/config.gz | grep DYNAMIC_DEBUG
```
`/proc/config.gz` 是内核在运行时导出的压缩版内核配置文件，只有开启 `CONFIG_IKCONFIG=y` 和 `CONFIG_IKCONFIG_PROC=y` 才会存在。