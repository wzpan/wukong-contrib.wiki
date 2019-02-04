# 通过Mqtt协议与其他开发板通讯传递数据。<br>
注：1.目前处于开发阶段，难免会有一些BUG，以后功能还会慢慢加。<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.需要paho-mqtt的支持<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.原来action.txt应该为action.json，格式为json格式，如下所示<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"开发板一": ["浇水","补光"],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"开发板二": ["环境温度","环境湿度"],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"开发板三": ["土壤湿度"]<br>
}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.悟空回答的信息需要在下位机生成，也就是说悟空say的内容为其他开发板返回的内容，本程序不会对此内容封装，因为回答有很多很多种类，按照每个人喜欢的形式，比如有人喜欢傲娇的、有人喜欢女王范、有人喜欢抖M的。。。。。。<br>

# 交互实例1：<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 用户：环境温度<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 悟空：已经接收到指令<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 悟空：当前环境温度26℃

# 交互示例2（RaspberryPi & Arduino）<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 用户：补光<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 悟空：已经接收到指令<br>
然后此时Arduino控制灯光等补光，为了防止补光时长过量或不足，补光时长和光强量为开发者在Arduino中设定的根据当前环境确定的范围

# 交互示例3（RaspberryPi & Arduino & Nodemcu & ......）<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 用户：浇水<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 悟空：开发板X1已经接收到指令<br>
(可以看到浇水开始)<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 用户：土壤湿度<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 悟空：当前开发板X2土壤湿度为xxx<br>
注：所执行的动作都有阈值，比如浇水，为了防止浇水过量或不足，浇水量为开发者在开发板X1中设定的根据当前土壤湿度确定的浇水范围。<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;这里的开发板Xn是所希望动作的实际施行者(也就是对应的下位机)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;每个命令都建立一个进程，不同的命令理论上不会因为前一个出现堵塞而后一个不能执行

# 配置：<br>
#使用mqtt与其他设备连接，作为Publisher<br>
mqttPub:<br>
&nbsp;&nbsp;&nbsp;&nbsp;host: 'mqtt代理器的地址'<br>
&nbsp;&nbsp;&nbsp;&nbsp;port: 'mqtt代理器的端口'<br>
&nbsp;&nbsp;&nbsp;&nbsp;topic_s: '订阅的主题'