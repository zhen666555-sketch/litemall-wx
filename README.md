# litemall-wx · 超市网购小程序

<div align="center">

**原生微信小程序 · 企业级电商前端架构**

[![WeChat MiniProgram](https://img.shields.io/badge/WeChat-MiniProgram-07C160?logo=wechat&logoColor=white)](https://developers.weixin.qq.com/miniprogram/dev/framework/)
[![libVersion](https://img.shields.io/badge/libVersion-3.10.0-07C160)](https://developers.weixin.qq.com/miniprogram/dev/framework/)
[![Architecture](https://img.shields.io/badge/Architecture-MVVM-FF6B6B)](https://developers.weixin.qq.com/miniprogram/dev/framework/)
[![HTTP Layer](https://img.shields.io/badge/HTTP-Promise%20%2B%20Middleware-4A90D9)]()

</div>

---

## 项目概述

一款面向 **全国大学生计算机设计大赛** 的超市在线购物微信小程序，基于 WeChat Native MINA 框架构建，采用 **MVVM 分层架构**与 **Promise 中间件模式** 实现了从认证授权、商品浏览、购物车管理到订单履约的完整电商业务闭环。

### 核心亮点

- **自研 HTTP 请求中间件层** — Promise 封装 `wx.request`，支持 Token 自动注入、会话过期拦截、统一错误降级
- **多策略认证体系** — 同时支持微信 OAuth 一键登录 + 账号密码登录 + 短信验证码注册/重置，Session 自动续期检测
- **wxParse 富文本渲染管线** — 集成 HTML Parser → AST → JSON → WXML 编译链，支持 Markdown 降级渲染与图片自适应
- **状态驱动的购物车引擎** — 浏览/编辑双模式切换，全选联动算法，单品/批量状态管理与服务端同步
- **三级行政区划级联选择器** — 基于 3295 行全国省市区静态数据集，O(1) 键值查找
- **浏览足迹时间线** — 自动埋点采集 + `createTime` 差异比对实现按日期分组可视化

---

## 技术架构

```
┌─────────────────────────────────────────────────────────────┐
│                    View Layer (WXML + WXSS)                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────┐  │
│  │  Index   │ │ Catalog  │ │   Cart   │ │   UCenter     │  │
│  │  首页     │ │  分类     │ │  购物车   │ │   个人中心     │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────┐  │
│  │  Goods   │ │ Checkout │ │  Search  │ │ Auth (×4)     │  │
│  │  商品详情  │ │  结算     │ │  搜索     │ │  认证模块      │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                  ViewModel Layer (Page JS)                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  this.data  ⇄  this.setData()  ⇄  WXML Data Binding  │   │
│  └──────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│                    Service Layer (utils/)                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │ util.js  │ │ user.js  │ │ check.js │ │  area.js     │   │
│  │ HTTP MW  │ │ Auth Svc │ │Validator │ │  Region DS   │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │
├─────────────────────────────────────────────────────────────┤
│                     Config Layer (config/)                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  api.js — 中心化 API Endpoint Registry (30+ routes)   │   │
│  └──────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│              3rd-Party Integration (lib/)                     │
│  ┌──────────────────┐  ┌──────────────────────────────┐     │
│  │  wxParse         │  │  ZanUI WeApp                 │     │
│  │  HTML→WXML Engine│  │  Capsule Component           │     │
│  └──────────────────┘  └──────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────────┐
              │   Spring Boot + MyBatis +      │
              │   Apache Shiro (RBAC) + MySQL   │
              │   RESTful API Server            │
              └───────────────────────────────┘
```

---

## 目录结构

```
litemall-wx/
├── app.js                          # 应用入口 · 生命周期 · 版本更新管理
├── app.json                        # 全局配置 · 路由注册 · TabBar · 窗口样式
├── app.wxss                        # 全局样式 (Flexbox 布局体系 + PingFang 字体栈)
│
├── config/
│   └── api.js                      # 🔌 API Endpoint Registry (30+ 路由, 单例模式)
│
├── utils/                          # 🧰 服务层 (Service Layer)
│   ├── util.js                     #   · HTTP 请求中间件 (Promise + Token Injection)
│   ├── user.js                     #   · 认证服务 (OAuth + Session + Account)
│   ├── check.js                    #   · 输入校验器 (手机号正则)
│   └── area.js                     #   · 全国行政区划数据集 (3295 行, O(1) 查找)
│
├── lib/                            # 📦 第三方集成
│   ├── wxParse/                    #   · 富文本渲染引擎
│   │   ├── wxParse.js              #     渲染入口 · 图片自适应 · 事件绑定
│   │   ├── html2json.js            #     HTML → AST 转换器
│   │   ├── htmlparser.js           #     HTML Tokenizer
│   │   ├── showdown.js             #     Markdown → HTML 编译器 (72KB)
│   │   └── wxDiscode.js            #     HTML 实体解码器
│   └── zanui-weapp/               #   · ZanUI 组件库
│       └── capsule/                #     Capsule 状态徽标组件
│
├── pages/                          # 🖥️ 页面模块 (21 页)
│   ├── index/                      # 首页 — 轮播图 · 分类入口 · 新品首发 · 人气推荐
│   ├── catalog/                    # 分类目录 — 左侧一级分类 · 右侧二级分类 · 双层联动
│   ├── category/                   # 分类商品 — 水平子分类导航 · 商品网格 · 触底加载
│   ├── goods/                      # 商品详情 — 轮播图 · SKU 选择面板 · wxParse 富文本
│   ├── cart/                       # 购物车 — 查看/编辑双模式 · 全选联动 · 数量步进
│   ├── checkout/                   # 订单结算 — 地址选择 · 订单确认 · 提交
│   ├── search/                     # 商品搜索 — 关键词搜索 · 历史记录
│   ├── payResult/                  # 支付结果 — 成功/失败状态展示
│   ├── auth/                       # 🔐 认证模块 (4 页)
│   │   ├── login/                  #   微信 OAuth 一键登录
│   │   ├── accountLogin/           #   账号密码登录 + 错误计数
│   │   ├── register/               #   手机号注册 + 验证码
│   │   └── reset/                  #   密码重置 (手机验证码 + 双重确认)
│   └── ucenter/                    # 👤 用户中心模块 (6 页)
│       ├── index/                  #   个人中心 — 订单状态看板 · 快捷入口
│       ├── order/                  #   订单列表 — 按状态 Tab 筛选 (待付款/待发货/待收货)
│       ├── orderDetail/            #   订单详情 — 完整订单信息展示
│       ├── collect/                #   商品收藏 — 列表管理 · 触底加载
│       ├── footprint/              #   浏览足迹 — 按日期分组时间线
│       ├── address/                #   收货地址 — 列表管理 · 滑动删除
│       └── addressAdd/             #   地址编辑 — 三级行政区划级联选择
│
└── static/                         # 🎨 静态资源
    ├── images/                     # 56+ 图标/图片资源
    └── lite/                       # Banner · 分类图标 · 商品图
```

---

## 核心技术深度解析

### 1. HTTP 请求中间件层

自研的 Promise 化 HTTP 客户端，实现了类似 Axios 拦截器模式的请求/响应中间件：

```javascript
// utils/util.js — 核心实现
function request(url, data = {}, method = "GET") {
  return new Promise(function(resolve, reject) {
    wx.request({
      url: url,
      data: data,
      method: method,
      header: {
        'Content-Type': 'application/json',
        'X-Litemall-Token': wx.getStorageSync('token')  // ⬅ Token 自动注入
      },
      success: function(res) {
        if (res.statusCode == 200) {
          if (res.data.errno == 501) {                    // ⬅ 会话过期拦截
            wx.removeStorageSync('userInfo');
            wx.removeStorageSync('token');
            wx.navigateTo({ url: '/pages/auth/login/login' });
          } else {
            resolve(res.data);                            // ⬅ 自动解包
          }
        } else {
          reject(res.errMsg);
        }
      },
      fail: function(err) { reject(err) }
    })
  });
}
```

**设计要点：**
- **Token 透传** — 每次请求从 `wx.getStorageSync` 自动注入 `X-Litemall-Token`，业务代码零感知
- **会话过期自动降级** — 后端返回 `errno: 501` 时，清除本地凭证并 redirect 至登录页，形成完整的鉴权闭环
- **Promise 化包装** — 将微信回调式 API 转换为标准 Promise，支持 `.then().catch()` 链式调用与 `async/await`
- **API 端点中心化** — 所有 30+ 路由统一在 `config/api.js` 注册，杜绝硬编码，实现配置与逻辑分离

---

### 2. 多策略认证体系

实现了三种认证方式的完整前端流程：

```
┌──────────────────────────────────────────────────────────────┐
│                     Authentication Flow                        │
│                                                               │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    │
│  │ WeChat OAuth │    │   Account    │    │ SMS Register │    │
│  │  微信一键登录  │    │  账号密码登录  │    │  手机号注册   │    │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘    │
│         │                   │                   │             │
│         ▼                   ▼                   ▼             │
│  wx.login()           POST /auth/login    POST /auth/register│
│  → /auth/             → token             → /auth/login      │
│    login_by_weixin       ↓                                    │
│         │            wx.setStorageSync('token')               │
│         ▼            wx.setStorageSync('userInfo')            │
│  ┌──────────────────────────────────────────────────────┐    │
│  │          wx.setStorageSync 持久化凭证                   │    │
│  │          app.globalData.hasLogin = true               │    │
│  └──────────────────────────────────────────────────────┘    │
│         │                                                     │
│         ▼                                                     │
│  ┌──────────────────────────────────────────────────────┐    │
│  │     checkLogin() → checkSession() 会话有效性校验        │    │
│  │     App.onShow() 生命周期自动检测登录态                   │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

**安全设计：**
- `appid` / `secret` 凭据仅在后端持有，客户端传输空字符串，遵循安全最佳实践
- Token + UserInfo 双重校验（`checkLogin` 同时验证二者存在 + Session 有效性）
- `App.onLaunch` 清除旧凭证，`App.onShow` 重新验证，防止残留状态

---

### 3. wxParse 富文本渲染管线

针对微信小程序无法直接渲染 HTML 的痛点，集成了完整的 **HTML → WXML** 编译管线：

```
┌───────────────────────────────────────────────────────────┐
│              wxParse Rendering Pipeline                     │
│                                                            │
│  HTML String          Markdown String                      │
│      │                      │                              │
│      ▼                      ▼                              │
│  htmlparser.js        showdown.js                          │
│  (Tokenizer)          (MD → HTML Compiler)                 │
│      │                      │                              │
│      └──────────┬───────────┘                              │
│                 ▼                                          │
│          html2json.js                                      │
│          (HTML DOM → JSON AST)                             │
│                 │                                          │
│                 ▼                                          │
│          wxParse.js                                        │
│          (AST → WXML Data Binding)                         │
│                 │                                          │
│      ┌──────────┼──────────┐                              │
│      ▼          ▼          ▼                              │
│  文本节点    图片节点    复合节点                           │
│  (text)    (image)    (view)                              │
│      │          │          │                              │
│      └──────────┴──────────┘                              │
│                 │                                          │
│                 ▼                                          │
│        wxParse.wxml                                        │
│        (递归模板渲染)                                       │
│                 │                                          │
│                 ▼                                          │
│     ┌───────────────────────┐                             │
│     │  图片自适应计算         │                             │
│     │  wxAutoImageCal()     │                             │
│     │  device.windowWidth   │                             │
│     └───────────────────────┘                             │
│                 │                                          │
│                 ▼                                          │
│     ┌───────────────────────┐                             │
│     │  图片点击预览           │                             │
│     │  wx.previewImage()    │                             │
│     └───────────────────────┘                             │
└───────────────────────────────────────────────────────────┘
```

**技术特点：**
- **多格式输入** — 同时支持原始 HTML 字符串与 Markdown 文本（通过 Showdown 编译器转译）
- **设备适配** — `wxAutoImageCal` 根据 `windowWidth` 与图片原始尺寸计算 rpx 显示宽度，防止横向溢出
- **图片预览** — 绑定 `wx.previewImage` 事件，支持点击放大与多图滑动浏览
- **模板递归** — WXML `<template>` 递归渲染 JSON AST，最小化模板体积

---

### 4. 购物车状态引擎

实现了完整的电商购物车逻辑，包括双模式切换与全选联动算法：

```
┌────────────────────────────────────────────┐
│           Cart State Machine                │
│                                             │
│   ┌───────────┐      bianji()             │
│   │  VIEW 模式 │ ◄──────────────► │ EDIT 模式 │
│   │  (浏览)    │    bianji 标志位   │  (编辑)    │
│   └─────┬─────┘                   └─────┬───┘
│         │                               │
│    · 显示商品名 ×N            · 显示 "已选择>"
│    · 勾选框 (选择下单)        · 数量步进器 (+/-)
│    · "下单" 按钮             · "删除" 按钮
│    · isChecked 联动          · deleteid 收集
│
├────────────────────────────────────────────┤
│        checkedAll 全选联动算法               │
│                                             │
│  doCheckedAll():                            │
│    isChecked ← 0                            │
│    forEach cartGoods:                      │
│      if any item.status == 0:              │
│        isChecked ← 1  (存在未选 → 未全选)    │
│                                             │
│  checkedAll():                              │
│    翻转 isChecked (0⇄1)                     │
│    POST /cart/checked ← isChecked           │
│    → getCartList() 刷新列表                 │
└────────────────────────────────────────────┘
```

---

### 5. 数据层设计

#### API Endpoint Registry 模式

```javascript
// config/api.js — 单例配置中心
var WxApiRoot = 'http://127.0.0.1:8080/wx';

module.exports = {
  // 首页
  BannerUrl:    WxApiRoot + '/rotationChart/getAllRotationChart',
  HomeCategory: WxApiRoot + '/ProductCategory/categoryEight',
  HomeNewGoods: WxApiRoot + '/product/stauts',

  // 认证 (4 routes)
  AuthLoginByWeixin:  WxApiRoot + '/auth/login_by_weixin',
  AuthLoginByAccount: WxApiRoot + '/auth/login',
  AuthRegister:       WxApiRoot + '/auth/register',
  AuthReset:          WxApiRoot + '/auth/reset',

  // 商品 (3 routes)
  GoodsList:   WxApiRoot + '/product/detailList',
  GoodsDetail: WxApiRoot + '/product/detail',
  GoodsCategory: WxApiRoot + '/ProductCategory/GoodsCategory',

  // 购物车 (5 routes) · 收藏 (2 routes) · 地址 (4 routes)
  // 订单 (5 routes)    · 足迹 (3 routes) · 搜索 (4 routes)
  // ... 30+ endpoints total
};
```

#### 状态持久化策略

| 存储 Key | 类型 | 作用域 | 生命周期 |
|----------|------|--------|----------|
| `token` | `string` | 全局 | 登录 → 退出/过期 |
| `userInfo` | `object` | 全局 | 登录 → 退出/过期 |
| `userId` | `number` | 全局 | 登录 → 退出/过期 |
| `nickname` | `string` | 全局 | 登录 → 退出/过期 |

采用 `wx.setStorageSync` / `wx.getStorageSync` 同步 API（容量上限 10MB，微信本地存储），配合 `wx.checkSession` 确保会话有效性。

---

## 业务功能矩阵

| 模块 | 功能点 | 技术实现 |
|------|--------|----------|
| **首页** | Banner 轮播 (2s 自动切换) | `<swiper>` + `wx:for` 数据驱动 |
| | 8 宫格分类入口 | Flexbox Grid + 动态路由跳转 |
| | 新品首发 / 人气推荐双列 | `wx:if` 条件渲染 + 骨架数据复用 |
| **分类** | 二级分类左右联动 | `scroll-view` + `fatherId` 级联请求 |
| | 分类商品网格 | `wx:navigator` 参数透传 (id, name) |
| **商品详情** | 图片轮播 + SKU 选择弹窗 | `openAttr` 状态控制 + `box[].ds` 规格索引 |
| | 富文本描述渲染 | wxParse HTML→WXML 编译链 |
| | 收藏/加购/足迹埋点 | 并行 Promise 调用 (非阻塞) |
| **购物车** | 查看/编辑双模式 | `bianji` 状态标志位切换 |
| | 单品/全选勾选联动 | `checkedItem` → `CartChecked` → `getCartList` 刷新 |
| | 数量步进器 (最小 0) | 边界判断 + 服务端同步 |
| **订单** | 按状态 Tab 筛选 | `orderFlag` 参数化查询 (-2/0/1/2) |
| | 订单详情 + 删除 | 订单号路由 + 确认弹窗 |
| **个人中心** | 登录态感知 | `wx:if` 条件 UI 切换 (未登录/已登录) |
| | 订单状态角标 | 绝对定位 + CSS Badge |
| | 快捷入口 (6 项) | 统一路由守卫 (检测 userId) |
| **地址** | 省市区三级级联 | 3295 行 `areaList` 数据集 O(1) 查找 |
| | CRUD 完整操作 | RESTful 接口 + 表单校验 |

---

## 性能与体验

### 响应式适配

- 全局采用微信 `rpx` (responsive pixel) 单位体系，以 **750rpx = 设备宽度** 为基准等比缩放
- wxParse 图片渲染时动态读取 `wx.getSystemInfoSync().windowWidth`，在服务端未返回尺寸时按屏宽等比缩放
- `PingFangSC-Light` 系统字体栈（iOS/macOS 原生中文字体），零额外字体加载开销

### 网络优化

- 全局请求超时 10s（`app.json` `networkTimeout` 配置）
- 首页 3 个 API 并行发起 (`onLoad` 中同步调用，依赖 Promise 异步回调)
- Token 在客户端持久化，减少登录请求频次
- 静态图片资源本地化（56+ 图标内嵌），零 CDN 依赖

### 生命周期管理

- `App.onLaunch` 清除旧凭证 + 注册 `UpdateManager` 版本更新检测
- `App.onShow` 自动执行 `checkLogin()` 会话校验
- 全局开启 `enablePullDownRefresh`，所有页面预置 `onPullDownRefresh` 回调
- `onReachBottom` 触底加载接口预置，支持后续分页扩展

---

## 快速开始

### 环境要求

- **微信开发者工具** ≥ 1.06.2412040
- **基础库版本** ≥ 2.4.0（兼容至 3.10.0）
- **后端服务** Spring Boot 2.x + MySQL 8.0（参见 `后台服务/` 目录）

### 本地运行

1. 克隆项目并用微信开发者工具打开 `litemall-wx/` 目录
2. 在 `project.config.json` 中替换 `appid` 为你自己的小程序 AppID
3. 修改 `config/api.js` 中的 `WxApiRoot` 指向你的后端 API 地址：

```javascript
var WxApiRoot = 'https://your-backend-domain.com/wx';
```

4. 启动后端服务（运行 `demo-0.0.1-SNAPSHOT.jar` 或导入 `shoppingmall.sql` 数据库）
5. 点击微信开发者工具「编译」按钮，即可在模拟器中预览

### 项目配置

| 配置文件 | 作用 |
|----------|------|
| `project.config.json` | 微信 IDE 编译配置 (ES6→ES5, PostCSS, 代码压缩, 文件混淆) |
| `project.private.config.json` | 本地私有覆盖配置 (热重载, 调试模式) |
| `app.json` | 页面路由注册, TabBar 配置, 全局窗口样式 |
| `sitemap.json` | 微信搜索索引策略 (所有页面允许被索引) |

---

## 后端技术栈

| 层面 | 技术 | 说明 |
|------|------|------|
| **框架** | Spring Boot 2.x | 嵌入式 Tomcat, 自动配置 |
| **安全** | Apache Shiro | RBAC 角色权限模型 (5 张权限表) |
| **持久层** | MyBatis + MySQL 8.0 | XML Mapper + 24 张业务表 |
| **切面** | Spring AOP | 操作日志自动记录 (`aspect/` 包) |
| **文件存储** | FTP | 商品图片上传 (`ftp/` 包) |
| **API 风格** | RESTful | JSON 格式, 统一 `{ errno, data, errmsg }` 响应体 |

---

## 数据库模型 (核心业务表)

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   product        │     │  product_category │     │  rotation_chart  │
│   商品表          │────→│  商品分类表         │     │  首页轮播图       │
└──────┬───────────┘     └──────────────────┘     └──────────────────┘
       │
       ├────→ product_img (商品图片, 1:N)
       ├────→ specs_product (规格关联)
       └────→ collection (收藏)

┌──────────────────┐     ┌──────────────────┐
│   cart           │     │  order_master    │
│   购物车          │     │  订单主表          │
└──────────────────┘     └────────┬─────────┘
                                  │
                                  └────→ order_slave (订单明细)

┌──────────────────┐     ┌──────────────────┐
│   footprint      │     │ receiving_goods  │
│   浏览足迹         │     │  收货地址          │
└──────────────────┘     └──────────────────┘
```

---

## 设计模式与工程实践

| 模式 | 应用场景 | 文件位置 |
|------|---------|----------|
| **中间件/拦截器** | HTTP Token 注入 + 会话过期拦截 | `utils/util.js` |
| **注册表模式** | API 端点集中管理 | `config/api.js` |
| **适配器模式** | wxParse: HTML/Markdown → WXML | `lib/wxParse/` |
| **状态机** | 购物车查看/编辑模式切换 | `pages/cart/cart.js` |
| **策略模式** | 多认证方式 (OAuth / Account / SMS) | `utils/user.js`, `pages/auth/` |
| **MVVM** | WeChat 原生数据绑定架构 | 全局页面组件 |
| **单例** | `getApp().globalData` 全局状态 | `app.js` |

---

## 开发统计

- **21** 个页面路由 (4 Tab + 17 子页面)
- **30+** API 端点集成
- **56+** 静态图片资源
- **~3,500 行** 前端业务代码
- **3,295 行** 行政区划数据集
- **24 张** MySQL 业务数据表
- **4 种** 认证方式 (微信 OAuth · 账号密码 · 注册 · 密码重置)

---

## License

本项目为全国大学生计算机设计大赛参赛作品，仅供学习交流使用。

---

<div align="center">

**Built with WeChat MINA Framework · MVVM Architecture · RESTful API Integration**

</div>
