通过WOL(Wake On Lan)启动电脑，实现语音开机

电脑需事先设置WOL，具体流程可参照[这里](http://www.iplaysoft.com/wol.html)

参考项目：[Python WOL/WakeOnLan/网络唤醒数据包发送工具](http://iplayit.blog.51cto.com/7753603/1576048)

## 交互示例

- 用户：打开电脑
- 悟空：启动成功

## 配置

需自定义广播IP及电脑MAC地址

``` yml
# WOL启动
wol:
    ip: '局域网广播地址或指定电脑IP地址'
    mac: '电脑MAC地址'
```

## 说明

- 设置为局域网广播地址与电脑IP地址有什么区别？
  - 使用广播地址可向当前局域网广播Magic Packet，无需指定电脑IP，适用于动态IP(DHCP)环境，故推荐使用
- 如何查看局域网广播地址？
  - 若网段为192.168.1.1-192.168.1.255，则广播地址为192.168.1.255(即当前子网的最后一个IP地址)
- 如何查看电脑IP&MAC地址？
  - 参照[这里](http://www.iplaysoft.com/wol.html)，MAC地址应使用XX:XX:XX:XX:XX:XX或XX-XX-XX-XX-XX-XX格式
- 为什么提示启动成功却并未启动？
  - 电脑需支持网络唤醒并进行[设置](http://www.iplaysoft.com/wol.html)，若确认支持且已设置，请尝试重新安装网卡驱动

~相关教程：[【插件使用】如何愉快地让悟空帮你开电脑](http://bbs.hahack.com/forum.php?mod=viewthread&tid=2)~