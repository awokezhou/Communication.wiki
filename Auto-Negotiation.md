# Summary

在今天的计算机网络中，AN(Auto-Negotiation，自协商)是一种非常重要的即插即用技术。AN作为一种算法被定义在 IEEE 802.3 Section 28 中，并于1997年首次作为 IEEE 802.3u standard Fast Ethernet 的一部分被包含。AN非常好的后向兼容了以前的协议标准。在1999年推出的IEEE 802.3ab standard Gigabit Ethernet 中，AN被增强用以支持千兆以太网。

AN为在同一个传输媒介上的两台网络设备共同协商速率(speed)、双工模式(duplex)和控制方式定义了很好的协议。其存在于ISO/OSI协议层的PHY层，由软件、硬件或软硬件共同实现。

![The OSI Stack](https://github.com/awokezhou/communication/blob/master/res/img/proto_AN_01.png)

MDI(Medium Dependent Interface)

MII(Media Independent Interface)

AUTONEG(Auto-Negotiation)

PCS(Physical Coding Sublayer)

PMA(Physical Medium Attachment)

PHY(Physical Layer Device)

PMD(Physical Medium Dependent)

AN可以通过PMA的业务接口消息PMA_LINK.request和PMA_LINK.indicate和PMA层通信


# 自协商简介

## 为什么使用自协商

在AN还未出现以前，有两个阶段。第一个阶段是单速率，即100Mb/s速率标准还未推出，以太网速率统一为10Mb/s，这时两个设备放在一起，它们可以工作，但是如果双工模式不匹配，会有很多丢包。第二个阶段是多速率，即100Mb/s推出后，甚至是Gigabit速率推出后，需要手动对通信双方的速率和双工模式进行配置，如果不匹配，网络无法连通。

IEEE 802.3u 100Mb/s和IEEE 802.3ab standard Gigabit Ethernet推出后，网络设备工作在多种多样的速率和双工模式下，每种都有自己的信令类型，比如10BASE-T Half和Full Duplex模式使用曼彻斯特编码，100BASE-TX Half和Full模式使用三电平编码，100BASE-T4使用8BT6编码，100BASE-T2使用2dPAM-5编码，1000BASE-T Half和Full模式使用4dPAM-5编码。由于不同速率不同双工不同速率和双工模式之间使用不同的编码格式和信令，它们无法直接进行通信。

设备的速率和双工模式变得越来越多，越来越复杂，为什么要让用户来配置这么麻烦的事情？复杂的配置已经把用户搞得晕头转向，更不用说要配置48 port或者96 port 交换机的网络管理人员！设计一种在通信双方自动协商出最佳速率最佳双工模式的协议，可以大大减少用户和网络管理者的配置工作，也减少配置出错的可能性。

## 自协商如何工作

