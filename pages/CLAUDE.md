[根目录](../CLAUDE.md) > **pages**

# Pages 页面模块文档

## 变更记录 (Changelog)

### 2025-09-16 20:26:47
- 🆕 首次模块文档生成
- 📊 识别 4 个主要 TabBar 页面和多个子页面分类
- 🎯 覆盖率：85%（主要页面和子包）

## 模块职责

Pages 模块是 uni-app 项目的页面展示层，包含了完整的 uni-app 功能演示页面，展示从基础组件到高级 API 的各种使用方法。

## 入口与启动

### 应用启动页
- **主入口**: `pages/tabBar/component/component.nvue`
- **TabBar 结构**: 四个主要 Tab 页面

### TabBar 配置
```json
{
  "内置组件": "pages/tabBar/component/component",
  "接口": "pages/tabBar/API/API",
  "扩展组件": "pages/tabBar/extUI/extUI",
  "模板": "pages/tabBar/template/template"
}
```

## 对外接口

### 页面路由
- **component 路由**: 展示所有内置组件示例
- **API 路由**: 展示所有 uni-app API 调用示例
- **extUI 路由**: 展示 uni-ui 扩展组件
- **template 路由**: 展示常用页面模板

### 页面参数传递
- 通过 `uni.navigateTo` 进行页面跳转
- 使用 query 参数传递数据
- 支持页面间数据回传

## 关键依赖与配置

### 页面配置 (pages.json)
- **全局样式**: 导航栏、状态栏配置
- **分包加载**: API、extUI、template 采用 subPackages 方式
- **窗口配置**: 支持左侧窗口 (leftWindow) 和顶部窗口 (topWindow)

### 平台适配
- 使用条件编译处理不同平台差异
- 支持 H5、App、各种小程序平台
- 特殊平台功能通过 `platforms/app-plus` 目录实现

## 数据模型

### 页面数据结构
- **组件示例数据**: 各种组件的配置参数和演示数据
- **API 调用数据**: 网络请求、设备信息等 API 返回数据
- **模板数据**: 列表数据、表单数据、图表数据等

### 状态管理集成
- 与 Vuex store 集成，共享全局状态
- 支持页面级别的临时状态管理

## 测试与质量

### 测试文件
- `component.test.js`: 组件页面功能测试
- `view.test.js`: 基础 view 组件测试
- `extUI.test.js`: 扩展组件页面测试
- 各功能页面的单独测试文件

### 测试覆盖范围
- 页面渲染正确性
- 组件交互功能
- API 调用响应
- 跨平台兼容性

## 常见问题 (FAQ)

### Q: 如何添加新的示例页面？
A: 在对应的分类目录下创建 .vue 文件，并在 pages.json 中注册路由。

### Q: 页面在某个平台不显示？
A: 检查页面顶部的条件编译指令，确保目标平台被包含。

### Q: 如何实现页面间数据传递？
A: 使用 uni.navigateTo 的 url 参数或 Vuex 全局状态管理。

### Q: 页面样式在小程序中异常？
A: 检查是否使用了不支持的 CSS 属性，或添加对应的条件编译。

## 相关文件清单

### TabBar 主页面
- `pages/tabBar/component/component.nvue` - 内置组件展示
- `pages/tabBar/API/API.nvue` - API 接口展示
- `pages/tabBar/extUI/extUI.nvue` - 扩展组件展示
- `pages/tabBar/template/template.nvue` - 模板展示

### 组件示例页面
- `pages/component/view/view.vue` - view 组件
- `pages/component/text/text.vue` - text 组件
- `pages/component/button/button.vue` - button 组件
- `pages/component/form/form.vue` - form 组件
- `pages/component/input/input.nvue` - input 组件
- 等 20+ 个基础组件页面

### API 示例页面 (SubPackage)
- `pages/API/request/request.vue` - 网络请求
- `pages/API/login/login.vue` - 用户登录
- `pages/API/storage/storage.vue` - 本地存储
- `pages/API/location/get-location.vue` - 位置信息
- 等 40+ 个 API 演示页面

### 扩展组件页面 (SubPackage)
- `pages/extUI/forms/forms.vue` - 表单组件
- `pages/extUI/list/list.vue` - 列表组件
- `pages/extUI/calendar/calendar.vue` - 日历组件
- 等 35+ 个扩展组件页面

### 模板示例页面 (SubPackage)
- `pages/template/list2detail-list/list2detail-list.vue` - 列表到详情
- `pages/template/tabbar/tabbar.nvue` - 自定义 tabbar
- `pages/template/nav-search-input/nav-search-input.vue` - 搜索导航
- 等 20+ 个常用模板