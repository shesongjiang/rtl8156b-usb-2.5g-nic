# 【USB 网卡】USB3.0 的 2.5G 速率 USB 网卡

> **立创开源平台项目地址(含完整 EDA 工程、附件资料):**
> <https://oshwhub.com/ssj1322320585/rtl8156b>

基于 Realtek RTL8156B 的 USB 3.0 接口 2.5G 以太网网卡。

## 实物图片

![](https://image.lceda.cn/oshwhub/2b263e40f4bc40edb247af6989047c76.jpg)
![](https://image.lceda.cn/oshwhub/3cd8e1c458a04c29b5d95e7b7e5419ff.jpg)

## 硬件设计

### 接口设计

- **USB 接口**:采用 USB 3.0 接口,确保提供足够的带宽以支持 2.5Gbps 的网络传输速度,兼容主流操作系统和 USB 标准
- **网络接口**:选择一体式变压器,适配 2.5Gbps 传输速度,支持全双工通信和自协商功能

### 主控芯片

Realtek RTL8156B-CG / RTL8156BS-CG 是 10/100/1000M/2.5G 以太网控制器,结合四速 IEEE 802.3 兼容 MAC(带四速以太网收发器)、USB 3.0 总线控制器和嵌入式存储器,采用先进的数字信号处理器技术和混合模式信号技术。

![](https://image.lceda.cn/oshwhub/2e188e6e8e78407fa36995936bf301e1.png)

主要特性:

1. 通过 5 类 UTP 电缆(或 3 类 UTP,仅限 10Mbps)提供高速有线网络传输
2. 支持交叉检测和自动校正、极性校正、MDI 交换、自适应均衡、串扰消除、回声消除、定时恢复、射频干扰保护、环回诊断和纠错功能
3. RTL8156B-CG 嵌入式 OTP 可替代外部 EEPROM(93C46/93C56/93C66);RTL8156BS-CG 提供内置开关调节器
4. USB 3.0 提供更高带宽和改进的数据协议
5. 符合 IEEE 802.3u / 802.3ab / 802.3bz(2500Mbps)规范
6. 支持远程唤醒(AMD Magic Packet、Microsoft 唤醒框架)、ACPI 和 APM 环境
7. 支持微软唤醒包检测(WPD),防止睡眠中的计算机意外/未授权唤醒
8. 支持 "RealWoW!" 低功耗睡眠特性与协议卸载(ARP/NS 可在 D3 状态卸载)

### SOC 模块

参考以下开源项目进行主芯片设计并做了修改:

- <https://oshwhub.com/vvwall/tao_net>
- <https://oshwhub.com/gamefunc/rtl8156-vl822-fe2.1-quan-yan-zheng-wan-bi>

![](https://image.lceda.cn/oshwhub/cb82b99108e84975bad964a47738436c.png)

### USB 接口模块

使用 USB 3.0-A 接口,无外围元器件,RX/TX 直接连接 SOC 的 TX/RX(SOC 端有串联电容)。

### 网络接口模块

- 网口使用独立式变压器 + RJ45,成本更低(会增加画板难度,但比一体化变压器+RJ45 便宜很多)
- 网口差分阻抗 90Ω:线宽 9.3mil、线间距 5mil、包地间距 5mil(线宽根据实际走线窄一点)

### PCB 设计

2 层板设计,使用共面阻抗包地实现阻抗控制(免费打样无法实测阻抗)。共面阻抗与走线宽度、包地间距关系很大:包地间距越小、走线越宽,分布电容越小,阻抗越大。

### 供电设计

采用一个 DC-DC 和一个 LDO 实现 SOC 所需电源:

- DC-DC 使用 RT8096 输出 0.9V(0.9 = 0.6×(1+5/10));电感 3.3uH(实际 0.9V 用 1uH 更优);输出电容按规格书 10uF 即可
- LDO 使用 RT9080-33GJ5 固定输出 3.3V,无需其他外围器件

![](https://image.lceda.cn/oshwhub/222fc8fedee7440aa4bd3baa83a275ff.png)

### 外观设计

暂无外观设计,外壳还在设计当中。

## 预期成果

- 一款稳定可靠的 USB 2.5G 网卡产品,满足高速网络传输需求
- 详细的硬件设计文档和测试报告,供开发者参考和学习
- 开放的硬件设计平台和社区支持

## 工程文件

完整的嘉立创 EDA 工程(SCH/PCB/BOM 等)请在立创开源平台项目页登录后查看并下载:

<https://oshwhub.com/ssj1322320585/rtl8156b>
