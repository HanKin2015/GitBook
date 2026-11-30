# 命令

# 1、devmem
**busybox 自带调试工具，直接在 shell 读写【物理地址（MMIO 寄存器）】，底层依靠 `/dev/mem` + mmap，不需要写驱动**

```
devmem 物理地址 [位宽 [写入值]]

- 位宽：`8 / 16 / 32`；**不写默认 32bit（word）**，正好适配 SOC 寄存器
- 只给地址 = **读**；给地址 + 位宽 + 数值 = **写寄存器**

# 读 0xfe066000 这个32bit寄存器
devmem 0xfe066000
# 写：把0xfe066000写0x1234ABCD
devmem 0xfe066000 32 0x1234ABCD
```

