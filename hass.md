# Hass

用于控制接入HomeAssistant的设备

## 示例

- 用户：“开启助手”
- 悟空：“开始家庭助手控制”
- 用户：“请在滴一声后说明内容”
- 用户：“开始浇水”
- 悟空：“执行成功”

## 配置

``` yml
homeassistant:
    url: "http://127.0.0.1"    #切记加上http://，ip或者域名为你的homeassistant的主机
    port: "8123"               # 端口为你的homeassistant的端口
    password: ""               # 建议加上密码，增加安全性
``` 

## HomeAssistant配置

configuration.yaml相同目录下添加customize.yaml并include进配置文件。

查看状态类的设备(传感器等)将命令写成list；控制类的设备命令写成dict，控制命令为key，动作为value。

如下是示例的部分配置：

``` yml
sensor.tempareture:
  friendly_name: "环境温度"
  wukong: ["查看环境温度", "当前环境温度", "环境温度"]
sensor.humidity:
  friendly_name: "环境湿度"
  wukong: ["查看环境湿度度", "当前环境湿度", "环境湿度"]
switch.light:
  friendly_name: "补光"
  wukong: {"开始补光":"turn_on", "补光":"turn_on", "停止补光":"turn_off", "结束补光":"turn_off"}
switch.pump:
  friendly_name: "浇水"
  wukong: {"开始浇水":"turn_on", "浇水":"turn_on", "停止浇水":"turn_off", "结束浇水":"turn_off"}  
``` 
