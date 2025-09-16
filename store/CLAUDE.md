[根目录](../CLAUDE.md) > **store**

# Store 状态管理模块文档

## 变更记录 (Changelog)

### 2025-09-16 20:26:47
- 🆕 首次模块文档生成
- 📊 覆盖 Vuex 状态管理完整实现
- 🎯 兼容 Vue2 和 Vue3

## 模块职责

Store 模块负责管理 uni-app 应用的全局状态，使用 Vuex 实现状态管理，支持用户登录状态、主题配置、一键登录、页面导航状态等全局数据的统一管理。

## 入口与启动

### 初始化配置
```javascript
// Vue2 方式
import Vue from 'vue'
import Vuex from 'vuex'
Vue.use(Vuex)

// Vue3 方式
import { createStore } from 'vuex'
```

### Store 注入
- 在 `main.js` 中注册到 Vue 实例
- 通过 `this.$store` 在组件中访问
- 支持 mapState、mapMutations、mapActions 等辅助函数

## 对外接口

### State 状态树
```javascript
{
  // 用户认证相关
  hasLogin: false,              // 是否已登录
  isUniverifyLogin: false,      // 是否使用一键登录
  loginProvider: "",            // 登录提供商
  openid: null,                 // 用户openid
  univerifyErrorMsg: '',        // 一键登录错误信息

  // 主题配置
  colorIndex: 0,                // 当前颜色索引
  colorList: ['#FF0000', '#00FF00', '#0000FF'], // 颜色列表

  // 页面导航状态
  active: 'componentPage',      // 当前活跃页面
  leftWinActive: '/pages/component/view/view', // 左侧窗口活跃页面
  activeOpen: '',               // 当前打开的菜单
  menu: [],                     // 菜单数据
  noMatchLeftWindow: true,      // 是否匹配左侧窗口

  // 测试数据
  testvuex: false,              // Vuex测试标志
  username: "foo",              // 测试用户名
  sex: "男",                   // 测试性别
  age: 10                      // 测试年龄
}
```

### Mutations 同步操作
```javascript
// 用户认证
login(state, provider)          // 设置登录状态
logout(state)                   // 退出登录
setOpenid(state, openid)        // 设置用户openid
setUniverifyLogin(state, payload) // 设置一键登录状态
setUniverifyErrorMsg(state, payload) // 设置一键登录错误信息

// 主题配置
setColorIndex(state, index)     // 设置当前颜色索引

// 页面导航
setActive(state, tabPage)       // 设置活跃页面
setLeftWinActive(state, leftWinActive) // 设置左侧窗口活跃页面
setActiveOpen(state, activeOpen) // 设置当前打开菜单
setMenu(state, menu)            // 设置菜单数据
setMatchLeftWindow(state, matchLeftWindow) // 设置左侧窗口匹配状态

// 测试相关
setTestTrue(state) / setTestFalse(state) // 设置测试标志
increment(state)                // 年龄递增
incrementTen(state, payload)    // 年龄增加指定数值
resetAge(state)                // 重置年龄
```

### Actions 异步操作
```javascript
// 获取用户OpenID（异步）
getUserOpenId({ commit, state })

// 获取手机号（一键登录）
getPhoneNumber({ commit }, univerifyInfo)

// 测试异步操作
incrementAsync(context, payload)
```

### Getters 计算属性
```javascript
currentColor(state)  // 获取当前主题颜色
doubleAge(state)     // 获取年龄的两倍值
```

## 关键依赖与配置

### Vuex 版本兼容
- **Vue2**: 使用 Vuex 3.x
- **Vue3**: 使用 Vuex 4.x
- 通过条件编译实现兼容性

### 平台集成
- uni-app API 集成 (uni.login, uni.request)
- 一键登录服务集成
- 本地存储集成

## 数据模型

### 用户模型
```javascript
{
  hasLogin: Boolean,           // 登录状态
  loginProvider: String,       // 登录方式：'univerify', 'weixin'等
  openid: String,             // 用户唯一标识
  isUniverifyLogin: Boolean   // 是否为一键登录
}
```

### 主题模型
```javascript
{
  colorIndex: Number,         // 颜色索引 0-2
  colorList: Array<String>    // RGB颜色值数组
}
```

### 导航模型
```javascript
{
  active: String,             // 当前Tab页面标识
  leftWinActive: String,      // 左侧菜单活跃项路径
  activeOpen: String,         // 展开的菜单项
  menu: Array                 // 菜单数据结构
}
```

## 测试与质量

### 测试覆盖
- 状态变更测试：mutations 的正确性
- 异步操作测试：actions 的异步流程
- 计算属性测试：getters 的计算逻辑
- 组件集成测试：在实际组件中的使用

### 状态持久化
- 关键状态可通过 uni.setStorageSync 持久化
- 用户登录状态在应用启动时恢复
- 主题配置保存到本地存储

## 常见问题 (FAQ)

### Q: 如何在组件中使用 Store？
A: 通过 `this.$store.state.xxx` 访问状态，使用 `this.$store.commit()` 提交变更。

### Q: Vue3 中如何使用？
A: 使用 `useStore()` composables API 或继续使用选项式 API。

### Q: 一键登录如何实现？
A: 调用 `getPhoneNumber` action，传入一键登录授权信息。

### Q: 如何添加新的状态？
A: 在 state 中添加新字段，编写对应的 mutations 和 actions。

## 相关文件清单

### 主要文件
- `store/index.js` - Vuex store 主文件，包含完整的状态管理逻辑
- `store/counter.js` - 计数器相关的状态管理（如存在）

### 集成文件
- `main.js` - Store 注册和注入
- `App.vue` - 应用级别的状态初始化
- `pages/template/global/global.vue` - 全局数据示例页面
- `pages/template/vuex-vue/vuex-vue.vue` - Vuex 使用示例
- `pages/template/pinia/pinia.vue` - Pinia 使用示例（Vue3）

### 测试文件
- `pages/template/vuex.test.js` - Vuex 功能测试
- `pages/template/pinia/pinia.test.js` - Pinia 功能测试