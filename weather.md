# Weather

用于查询天气情况。数据来自 [心知天气API](https://www.seniverse.com/doc)。

## 交互示例

- 用户：天气
- 悟空：深圳天气。今天：晴。最高气温：25～30摄氏度；明天：晴。26～31摄氏度；后天：小雨。最高气温：23～29摄氏度。

## 配置

``` yml
# 天气
# 使用心知天气的接口
# https://www.seniverse.com/
weather:
    key: '心知天气 API Key'
    location: '深圳'
```