<div align="center">

![超市购物小程序：商品、分类与购物车主题示意](docs/assets/readme-banner.svg)

# 超市购物小程序 · litemall-wx

**把逛超市的熟悉体验，搬进微信里的四个入口。**

首页发现 · 分类选购 · 购物车 · 个人中心

![WeChat](https://img.shields.io/badge/WeChat-原生小程序-07c160?logo=wechat&logoColor=white)
![Pages](https://img.shields.io/badge/Routes-19-d97706)
![Scope](https://img.shields.io/badge/Repository-Frontend-3f6212)
[![License](https://img.shields.io/badge/License-Apache_2.0-2563eb)](LICENSE)

[项目亮点](#highlights) · [功能状态](#features) · [快速开始](#quickstart) · [页面目录](#pages) · [开发方向](#roadmap)

</div>

## 从商品浏览，到购物状态管理

这是围绕超市网购场景整理的微信原生小程序前端：用首页轮播与分类入口组织商品发现，用商品详情承接收藏和加购，再通过购物车与个人中心展示用户购物状态。

项目采用 `Page + WXML + WXSS + JSON` 的原生页面结构，保留集中式 API 配置、Promise 请求工具和本地登录态。适合学习小程序业务页面组织、接口对接，以及从课程或竞赛原型继续迭代商城的过程。

**当前公开仓库提供前端源码与静态素材。** 配套 Java 后端、JAR 和 SQL 不在本仓库中；结算、支付、搜索及部分规格逻辑仍有占位，不能直接作为已完成交易闭环的商城上线。

<a id="highlights"></a>
## 先看这四处

### 01 · 四个 Tab，承接清晰的购物路径

```mermaid
flowchart LR
    A[首页：轮播 / 分类 / 推荐] --> B[分类与商品列表]
    B --> C[商品详情]
    C --> D[收藏 / 加入购物车]
    D --> E[购物车：勾选 / 数量 / 编辑]
    C --> F[浏览足迹]
    G[个人中心] --> H[订单 / 地址 / 收藏 / 足迹]
    E -. 后续需补齐 .-> I[结算 / 支付]
```

### 02 · 业务接口集中管理

[config/api.js](config/api.js) 按首页、认证、商品、购物车、地址、订单、足迹等业务分组声明端点。更换联调环境时可先从 API 根地址和图片根地址入手，无需逐页查找请求域名。

### 03 · 从请求到页面更新，保留直观的数据链

[utils/util.js](utils/util.js) 对 `wx.request` 做 Promise 包装，并注入 `X-Litemall-Token`。典型业务写法是请求成功后 `setData`，再刷新列表；购物车勾选与数量更新、收藏切换等逻辑都可以沿这条链阅读。

### 04 · 能力与缺口都能沿源码找到

这里既有商品、购物车、订单、地址等业务入口，也保留了尚未完成的方法。文档将二者区分，便于从一个具体模块开始补全，而不必先理解整套电商系统。

<a id="features"></a>
## 功能与实现状态

| 模块 | 当前内容 | 联调与完成边界 |
| --- | --- | --- |
| 首页 | 轮播、分类入口、新品/推荐商品请求 | 依赖后端返回商品与图片数据 |
| 分类 | 分类切换、分类商品列表、详情跳转 | 有业务请求和页面绑定 |
| 商品详情 | 详情读取、收藏切换、足迹记录、加购请求 | 规格选择未完整贯通；加购仍有固定规格值 |
| 购物车 | 查看/编辑模式、单选/全选、数量更新请求 | 批量删除 ID 收集有缺口；结算跳转未完成 |
| 登录与账号 | 微信登录、账号登录、注册、重置等页面入口 | 接口可用性、短信与会话行为需配套后端验证 |
| 订单 | 按状态查询、订单详情、删除等入口 | 不代表支付和退款闭环已完成 |
| 地址 | 地址列表、详情、保存与删除请求 | 表单输入和地区选择存在空方法，需继续补齐 |
| 收藏与足迹 | 列表展示及相关操作请求 | 需要后端及登录用户数据 |
| 搜索 | 页面与 API 常量 | 业务逻辑未完成，部分端点拼接仍需核对 |
| 结算 / 支付结果 | 页面路由和方法框架 | 多个方法为空，未完成真实微信支付 |

页面总数为 [app.json](app.json) 注册的 **19 个路由**，其中 **4 个 Tab**。路由存在不等于功能完成。

## 架构与数据流

```mermaid
flowchart TB
    UI[WXML + WXSS 页面] --> P[Page：data / 事件 / 生命周期]
    P --> R[util.request Promise 封装]
    API[config/api.js] --> R
    STORE[微信本地存储：token / userInfo 等] --> R
    R --> WX[wx.request]
    WX -. 独立配套服务 .-> BE[商城后端 /wx]
    BE --> R
    R --> SD[setData / 刷新列表]
    SD --> UI
```

源码还包含 [wxParse](lib/wxParse) 富文本库和 [行政区划数据](utils/area.js)。这些依赖与素材应按各自来源和许可证使用；库文件存在不表示所有业务页面都已调用。

<a id="quickstart"></a>
## 快速开始

### 1. 下载与导入

```bash
git clone https://github.com/zhen666555-sketch/litemall-wx.git
```

在微信开发者工具中导入克隆后的 `litemall-wx` 根目录，选择小程序项目，并填写自己的 AppID。当前前端没有 npm 依赖清单，不需要为启动页面额外执行 `npm install`。

### 2. 配置 API 与商品图片地址

编辑 [config/api.js](config/api.js)：

```js
// 本地开发示例；端口和路径需与自己的服务一致
var WxApiRoot = 'http://127.0.0.1:8080/wx';
var WxImgApi = 'http://127.0.0.1:8080';
```

API 地址与图片地址分别配置。仓库不提供可直接使用的公共后端，需自行准备与现有端点兼容的服务或开发 Mock。

### 3. 编译并查看页面

在开发者工具中编译，按“首页 → 分类 → 商品详情 → 购物车”逐步检查页面和网络请求。无后端时，依赖 API 的商品和列表不会自动获得真实数据。

本地 HTTP 调试需按开发者工具设置处理域名与 HTTPS 校验。手机上的 `127.0.0.1` 指向手机自身，真机联调应改为手机可访问的测试服务；正式环境使用配置合规的 HTTPS 域名。

### 4. 确认配置职责

- [app.json](app.json)：页面、TabBar、窗口和网络超时。
- [project.config.json](project.config.json)：开发者工具的工程编译配置。
- [project.private.config.json](project.private.config.json)：本机调试覆盖，跨设备时先核对。
- [sitemap.json](sitemap.json)：页面索引策略。

<a id="pages"></a>
## 页面与目录导航

```text
.
├── app.js / app.json / app.wxss
├── config/api.js             # 业务 API 与图片地址
├── pages/
│   ├── index/                # 首页
│   ├── catalog/              # 分类 Tab
│   ├── category/             # 分类商品列表
│   ├── goods/                # 商品详情
│   ├── cart/                 # 购物车 Tab
│   ├── search/               # 搜索框架
│   ├── checkout/             # 结算框架
│   ├── payResult/            # 支付结果框架
│   ├── auth/                 # 登录、账号登录、注册、重置
│   └── ucenter/              # 我的、地址、收藏、足迹、订单
├── utils/                    # 请求、用户、校验、行政区划
├── lib/                      # wxParse、ZanUI 相关文件
└── static/                   # 图标及商城展示素材
```

推荐从这些文件开始：

1. [首页脚本](pages/index/index.js)：首页业务接口如何装配到页面。
2. [商品脚本](pages/goods/goods.js)：详情、收藏、足迹与加购请求。
3. [购物车脚本](pages/cart/cart.js)：勾选、全选、编辑与数量变更。
4. [订单列表](pages/ucenter/order/order.js)：状态参数与列表查询。
5. [请求工具](utils/util.js) / [用户工具](utils/user.js)：接口包装与本地用户状态。

## 配套后端说明

原项目另有 Java 后端归档材料，包含 Spring Boot、MyBatis / MyBatis-Plus、MySQL、Shiro、Druid、AOP 与文件处理相关组件。已核对归档中 **25 个建表定义、25 份 Mapper XML**，覆盖商品、分类、购物车、订单、地址、收藏、足迹和权限等数据域。

这些归档材料不随此公开仓库分发，不能通过克隆本仓库得到 `后台服务/`、JAR 或 SQL。上述结构信息只说明配套材料范围，不代表当前所有端点已经启动验收，也不作为本仓库作者独立原创全部框架的声明。

<a id="roadmap"></a>
## 建议的完善顺序

- [ ] 规范商品规格与数量状态，去除固定规格参数。
- [ ] 补齐购物车删除 ID 收集、数量边界和失败提示。
- [ ] 补齐地址输入、地区选择与表单校验。
- [ ] 实现搜索请求，检查 API 路径拼接。
- [ ] 完成结算、订单提交及服务端金额校验。
- [ ] 接入真实支付、回调验签、幂等与退款后，再验收交易闭环。
- [ ] 增加分页、空状态、加载失败和重复提交处理。

## 常见问题

**页面空白或商品图不显示？** 分别检查 API 请求结果、图片根地址和图片返回路径，不要只检查页面样式。

**为什么点结算或支付没有效果？** 当前对应方法有空实现，需继续开发；有按钮和页面不代表已接通支付。

**为什么登录后又回到未登录？** 先核对 [app.js](app.js) 的启动/显示逻辑、服务端会话与本地 token。当前请求工具在 `errno: 501` 时清理会话并导航登录，但该分支未完成 Promise 的 resolve/reject，调用方可能持续等待，应在后续完善。

**是否可以直接上线运营？** 当前适合学习与原型迭代，正式运营前仍需补齐交易链路、服务端校验与运行验收。

## 交流与许可

欢迎通过 [Issues](https://github.com/zhen666555-sketch/litemall-wx/issues) 反馈具体页面、操作步骤和脱敏响应，也欢迎提交聚焦单一功能的 PR。

根目录许可证为 [Apache License 2.0](LICENSE)。项目保留 litemall、wxParse 等既有命名和库文件；使用时请保留适用的原作者声明及第三方许可，不将通用框架或素材表述为全部原创。
