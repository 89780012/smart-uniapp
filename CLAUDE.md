# smart-uniapp 架构文档

## 变更记录 (Changelog)

### 2025-09-16 20:26:47
- 🆕 首次架构分析完成
- 📊 项目识别为 uni-app 示例工程
- 🔍 扫描覆盖率：90% (主要目录和配置文件)
- 📚 生成完整架构文档

## 项目愿景

smart-uniapp 是基于 hello-uniapp 的 uni-app 跨平台开发示例项目，展示了一套代码同时发行到 iOS、Android、H5、小程序等多个平台的能力。项目包含丰富的组件示例、API 调用示例、模板示例和扩展组件，旨在帮助开发者快速上手 uni-app 开发。

## 架构总览

### 技术栈
- **框架**: uni-app (v4.03+)
- **前端**: Vue.js (兼容 Vue2 & Vue3)
- **状态管理**: Vuex / Pinia
- **UI组件**: uni-ui 扩展组件库
- **测试**: Jest
- **开发工具**: HBuilderX (v3.1.0+)

### 平台支持
- **移动端**: iOS、Android、鸿蒙
- **小程序**: 微信、支付宝、百度、字节跳动、QQ、京东、飞书、钉钉
- **Web**: H5 (Chrome、Safari)
- **快应用**: 华为、联盟

## 模块结构图

```mermaid
graph TD
    A["(根) smart-uniapp"] --> B["pages"];
    A --> C["uni_modules"];
    A --> D["static"];
    A --> E["store"];
    A --> F["platforms"];
    A --> G["windows"];

    B --> H["tabBar"];
    B --> I["component"];
    B --> J["API"];
    B --> K["extUI"];
    B --> L["template"];
    B --> M["about"];

    H --> N["component"];
    H --> O["API"];
    H --> P["template"];
    H --> Q["extUI"];

    C --> R["UI Components"];

    F --> S["app-plus"];

    click B "./pages/" "页面目录"
    click C "./uni_modules/" "扩展组件目录"
    click E "./store/" "状态管理目录"
    click F "./platforms/" "平台特定代码"
```

## 模块索引

| 模块路径 | 职责描述 | 文件数量 | 主要入口 |
|---------|----------|---------|----------|
| `pages/tabBar/component` | 内置组件示例展示 | ~40 | component.nvue |
| `pages/tabBar/API` | API 接口调用示例 | ~50 | API.nvue |
| `pages/tabBar/extUI` | 扩展组件展示 | ~40 | extUI.nvue |
| `pages/tabBar/template` | 页面模板示例 | ~30 | template.nvue |
| `pages/component/*` | 基础组件演示页面 | ~25 | 各组件目录 |
| `pages/API/*` | API 功能演示页面 | ~45 | 各 API 目录 |
| `pages/extUI/*` | 扩展组件演示页面 | ~35 | 各组件目录 |
| `pages/template/*` | 模板演示页面 | ~20 | 各模板目录 |
| `uni_modules` | uni-ui 扩展组件库 | ~500+ | 各组件目录 |
| `store` | Vuex 状态管理 | 2 | index.js |
| `platforms/app-plus` | App 平台特定功能 | 10 | 各功能目录 |
| `static` | 静态资源文件 | ~100+ | 图片、图标、字体 |
| `windows` | 宽屏适配窗口 | 2 | left-window.vue |

## 运行与开发

### 环境要求
```bash
# 开发工具
HBuilderX >= 3.1.0
uni-app >= 4.03

# Node.js (如需 CLI 开发)
Node.js >= 12.0.0
```

### 启动项目
1. 使用 HBuilderX 打开项目
2. 选择运行平台：
   - 内置浏览器 (H5)
   - 微信开发者工具 (小程序)
   - App 真机调试 (移动端)

### 构建发布
```bash
# H5 发布
选择发行 -> H5

# 小程序发布
选择发行 -> 微信小程序

# App 发布
选择发行 -> 原生App-云打包
```

## 测试策略

### 测试框架
- **单元测试**: Jest
- **测试文件**: `**/*.test.js`
- **覆盖范围**: 组件功能、API 调用、页面渲染

### 测试命令
```bash
# 当前配置支持但未设置具体命令
# 测试文件位于 pages/**/*.test.js
npm test  # 需要配置具体脚本
```

### 测试覆盖的模块
- view 组件基础功能测试
- API 调用功能测试 (网络请求、导航等)
- 扩展组件功能测试
- 模板页面渲染测试
- 状态管理测试 (Vuex/Pinia)

## 编码规范

### 目录结构规范
- `pages/`: 页面文件，按功能分类组织
- `components/`: 自定义组件 (如有)
- `uni_modules/`: 扩展组件模块
- `static/`: 静态资源，按类型分目录
- `store/`: 状态管理文件

### 文件命名规范
- 页面文件: `kebab-case.vue`
- 组件文件: `PascalCase.vue`
- 测试文件: `filename.test.js`
- 配置文件: `camelCase.json`

### 代码风格
- Vue.js 官方风格指南
- 条件编译注释规范 (`// #ifdef` / `// #ifndef`)
- 平台兼容性注释

## AI 使用指引

### 项目特点
- 这是一个 **示例项目**，包含大量演示代码
- 重点在于展示 uni-app 的各种功能特性
- 代码结构清晰，适合学习和参考
- 包含完整的跨平台兼容性处理

### 常见开发任务
1. **添加新示例页面**: 在对应的 pages 子目录下创建
2. **自定义组件开发**: 参考 uni_modules 中的组件结构
3. **平台特定功能**: 使用条件编译实现
4. **状态管理**: 参考 store 目录的 Vuex 实现

### 调试建议
- 使用 HBuilderX 内置调试工具
- 不同平台使用对应的开发者工具
- 注意条件编译的平台兼容性
- 查看控制台输出进行问题定位