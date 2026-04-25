# 高德地图 MCP 服务器

集成高德地图 Web 服务 API 的 MCP 服务器，提供地理编码、POI 搜索、路径规划等功能。

## 功能

### 工具 (Tools)

1. **geocode** - 地理编码
   - 将地址转换为经纬度坐标
   - 示例：`北京市朝阳区阜通东大街6号`

2. **regeo** - 逆地理编码
   - 将经纬度坐标转换为地址
   - 示例：`116.481488,39.990464`

3. **search_poi** - POI 搜索
   - 搜索地点、商家等兴趣点
   - 示例：搜索北京的肯德基

4. **route_plan** - 路径规划
   - 计算两点之间的驾车路线
   - 返回距离、时间和详细步骤

5. **weather** - 天气查询
   - 查询指定城市的实时天气
   - 示例：北京、上海

## 安装

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 获取高德地图 API Key

1. 访问 [高德开放平台](https://lbs.amap.com/)
2. 注册并登录账号
3. 进入控制台创建应用
4. 选择 "Web 服务" 类型
5. 获取 API Key

### 3. 配置 API Key

**方式一：环境变量（推荐）**

Windows:
```bash
set AMAP_API_KEY=你的API密钥
```

Linux/macOS:
```bash
export AMAP_API_KEY=你的API密钥
```

**方式二：修改代码**

在 `amap_server.py` 中直接设置：
```python
AMAP_API_KEY = "你的API密钥"
```

## 运行

```bash
python amap_server.py
```

## 配置 Claude Desktop

编辑配置文件：

**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`

添加配置：

```json
{
  "mcpServers": {
    "amap": {
      "command": "python",
      "args": ["D:\\claude code\\amap_server.py"],
      "env": {
        "AMAP_API_KEY": "你的API密钥"
      }
    }
  }
}
```

重启 Claude Desktop 后即可使用。

## 使用示例

在 Claude Desktop 中可以这样使用：

1. **地理编码**
   - "帮我查询北京市朝阳区阜通东大街6号的坐标"

2. **逆地理编码**
   - "116.481488,39.990464 这个坐标是什么地址？"

3. **POI 搜索**
   - "帮我在北京搜索肯德基"
   - "上海有哪些星巴克？"

4. **路径规划**
   - "从 116.481488,39.990464 到 116.434446,39.90816 怎么走？"

5. **天气查询**
   - "北京现在天气怎么样？"
   - "查询上海的天气"

## API 限额

高德地图个人开发者账号：
- 每日调用量：30万次
- 每秒并发量：根据账号等级不同

建议合理使用，避免超出限额。

## 注意事项

1. 请妥善保管 API Key，不要泄露
2. 坐标格式为：经度,纬度（注意顺序）
3. 城市名称支持中文和城市编码
4. 路径规划目前仅支持驾车模式

## 扩展

你可以根据 [高德地图 API 文档](https://lbs.amap.com/api/webservice/summary) 添加更多功能：
- 公交路线规划
- 步行路线规划
- 周边搜索
- IP 定位
- 行政区域查询
