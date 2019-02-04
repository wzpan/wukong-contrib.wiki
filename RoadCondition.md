# RoadCondition

通过和悟空进行交互，询问道路，可以返回当前道路的路况，计划出行。插件利用高德地图API。用户需要在高德地图开放平台注册创建应用以获取app key。

# 交互示例
* 用户：路况
* 悟空：哪条道路
* 用户：龙岗大道
* 悟空：双向畅通

# 配置

`roadcondition:`
<br>&ensp;&ensp;&ensp;`app_key: “高德app key”`  #http://lbs.amap.com/api/</br>
<br>&ensp;&ensp;&ensp;`adcode: "城市码"`  #http://lbs.amap.com/api/javascript-api/example/amap-ui-districtexplorer/group/</br>