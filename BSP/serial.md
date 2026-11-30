# 串口

# 1、/dev/ttySx
计算串口通信字节间隔时间：
``
cat /dev/ttyS2 | while IFS= read -r -n1 c; do
  printf '%s %02x\n' "$(date +%s.%N)" "'$c"
done | head -100

dd if=/dev/ttyS2 bs=1 count=100 2>/dev/null | hexdump -v -e '%T %.12t  %02x\n'

stty -F /dev/ttyS2 raw
dd if=/dev/ttyS2 bs=1 2>/dev/null | pv -B1 | while read -r -n1 -d '' b; do
    printf "%s %02x\n" "$(date +%s.%N)" "'$b"
done | head -n100
```
- `-n1`：**一次只读 1 个字节（1 字符）**
- `IFS=`：关掉默认的空白分割，防止空格、制表符被吃掉
- `-r`：不把反斜杠 `\` 当成转义符
- `date +%s.%N`：时间戳，**秒。纳秒**，用来标记这个字节收到的精确时刻

# 2、stty命令
全称：**set tty**，作用是**设置 / 查询终端（TTY、串口）的内核线路规程参数**，Linux/Android 自带，专门管串口、伪终端的底层行为。

`stty` 不是读写串口数据，**是改内核怎么收发、解析串口字节的规则**。
```
stty -a -F /dev/ttyS2
speed 115200 baud; rows 0; columns 0; line = 0;
intr = ^C; quit = ^\; erase = ^?; kill = ^U; eof = ^D; eol = <undef>;
eol2 = <undef>; swtch = <undef>; start = ^Q; stop = ^S; susp = ^Z; rprnt = ^R;
werase = ^W; lnext = ^V; discard = ^O; min = 1; time = 0;
-parenb -parodd -cmspar cs8 hupcl -cstopb cread -clocal -crtscts
-ignbrk -brkint -ignpar -parmrk -inpck -istrip -inlcr -igncr icrnl ixon -ixoff
-iuclc -ixany -imaxbel -iutf8
opost -olcuc -ocrnl onlcr -onocr -onlret -ofill -ofdel nl0 cr0 tab0 bs0 vt0 ff0
isig icanon iexten echo echoe echok -echonl -noflsh -xcase -tostop -echoprt
echoctl echoke -flusho -extproc
```

1. 查询当前串口配置：`stty -a -F /dev/ttyS2`
2. 设置波特率：`stty -F /dev/ttyS2 115200`
3. 设置帧格式：数据位、校验位、停止位 `cs8 -parenb -cstopb`（8N1）
4. 开关流控：硬件流控 `crtscts` / 软件流控 `ixon`
5. 切换 **canonical（行模式） /raw（原始二进制模式）**
6. 开关字符自动转换：`icrnl`（\r→\n）、回显 echo、信号捕获 isig 等
7. 设置 `min / time`：控制 read () 系统调用什么时候返回数据

# 3、串口小板
**最常用的 USB 转串口小板（CH340、CP2102、PL2303），引出引脚一般是：VCC、GND、RX、TX，这四个是标配，但要注意两个大坑：**

1. 小板上的 **TX = 小板发送 → 接目标 MCU 的 RX**
小板上的 **RX = 小板接收 → 接目标 MCU 的 TX**
交叉连接！
2. **VCC 是可选供电，不是必须接**

# 4、GND
**GND（地）是整个电路的电压参考零点，不是 “接到大地”，是电路内部的公共参考节点；所有芯片、串口小板、外设的 GND 接在一起，代表它们共用同一个电压标尺。**

平时说的接地，嵌入式里绝大多数是**信号地（SGND）**，不是电网那种保护大地。