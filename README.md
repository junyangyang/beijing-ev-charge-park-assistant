# 北京新能源车充电停车空间智能助手

高德空间智能开发者大赛 · 探图者计划 V2 作品。

## 功能
- 北京城六区充电站 / 停车场 / 充停一体点位智能推荐（综合评分）
- 关键词搜索、区域筛选、类型筛选、按评分/距离排序
- 浏览器定位后按距离排序
- 点位详情、一键导航（高德 URI API navigation）
- 周边真实 POI 查看（高德 URI API search）、点位打开（marker）
- 可选填入高德 Web端 JS API Key + 安全密钥，启用站内地图（AMap.Map）、标记与 PlaceSearch 实时 POI 搜索

## 高德开放平台能力调用说明
1. **URI API（默认启用，无需 Key）**：`uri.amap.com/navigation` 一键驾车导航、`uri.amap.com/search` POI 搜索、`uri.amap.com/marker` 地图标记，均带 `src=tantuzhe-v2`，`callnative=1` 唤起高德 App。
2. **JS API 2.0（填 Key 后启用）**：`webapi.amap.com/maps?v=2.0` 加载 `AMap.Map / Marker / PlaceSearch / Scale / ToolBar`，Key 仅存用户浏览器 localStorage。
3. 坐标系：GCJ-02（高德坐标系）。

> 说明：开发者账号已完成个人认证；因 Key 需在控制台创建应用并配置域名白名单，作品默认走 URI API 真实调用保证开箱可用，填入 Key 后自动升级为 JS API 站内地图。

## V1 分析衔接
城六区充电站约 6,500 个、停车场约 14,000 个，设施基数大但供需错配显著；海淀为首选试点。MVP：可信供给聚合、智能推荐、一键导航。首月验证：搜索转化率、导航点击率、充停一体占比。

## 运行
直接打开 `index.html`，或部署到 GitHub Pages / Vercel / Cloudflare Pages（纯静态，无构建）。
