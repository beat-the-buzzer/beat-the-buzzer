<div align="center">

# ✨ Markdown Magic Show ✨

> 一份展示 Markdown 炫酷渲染效果的演示文档 —— 所见即所得。

![vue3](https://img.shields.io/badge/Vue-3.4-42b883?logo=vuedotjs&logoColor=white)
![vite](https://img.shields.io/badge/Vite-5.x-646cff?logo=vite&logoColor=white)
![ts](https://img.shields.io/badge/TypeScript-5.x-3178c6?logo=typescript&logoColor=white)
![license](https://img.shields.io/badge/License-MIT-green)
![stars](https://img.shields.io/badge/⭐-100%2B-yellow)

</div>

---

## 📑 目录

- [🌈 炫酷徽章](#-炫酷徽章)
- [🎨 文本特效](#-文本特效)
- [📊 表格魔法](#-表格魔法)
- [💻 代码高亮](#-代码高亮)
- [📈 Mermaid 图表](#-mermaid-图表)
- [📐 数学公式](#-数学公式)
- [📦 折叠面板](#-折叠面板)
- [✅ 任务列表](#-任务列表)
- [📏 进度条](#-进度条)

---

## 🌈 炫酷徽章

用 `img.shields.io` 生成状态徽章，一行一个，组合起来就是项目名片：

| 类别 | 效果 |
|------|------|
| 构建状态 | ![build](https://img.shields.io/badge/build-passing-brightgreen) |
| 覆盖率 | ![cov](https://img.shields.io/badge/coverage-92%25-success) |
| 版本 | ![ver](https://img.shields.io/badge/version-v1.2.0-blue) |
| 下载量 | ![dl](https://img.shields.io/badge/downloads-12k%2Fmonth-ff69b4) |

---

## 🎨 文本特效

Markdown 原生支持的行内样式，搭配扩展语法能玩出花：

- **粗体** 和 *斜体* 以及 ~~删除线~~
- ==高亮文本==（需要渲染器支持）
- 上标：E = mc^2^ ，下标：H~2~O
- `行内代码` 与 <kbd>Ctrl</kbd> + <kbd>C</kbd> 按键样式
- [超链接](https://vuejs.org) 与 脚注[^1]

[^1]: 这是一个脚注，点击可以跳回正文。

> 💡 **提示**：引用块可以嵌套
> > 用来强调重点、放金句，或者展示对话。

---

## 📊 表格魔法

基础表格加上对齐方式和 Emoji，立刻生动起来：

| 功能 | 左对齐 | 居中 | 右对齐 |
|:-----|:------:|:----:|-------:|
| 登录 | ✅ | ⚡ | 12ms |
| 搜索 | ✅ | ⚡ | 8ms |
| 上传 | 🚧 | 🐢 | 1.2s |
| 删除 | ❌ | — | — |

---

## 💻 代码高亮

多语言语法高亮 + 行号，是技术文档的灵魂：

```typescript
// composables/useCounter.ts
import { ref, computed } from 'vue'

export function useCounter(initial = 0) {
  const count = ref(initial)
  const doubled = computed(() => count.value * 2)

  function increment() {
    count.value++
  }

  return { count, doubled, increment }
}
```

```bash
# 一键启动项目
pnpm install && pnpm dev
```

```diff
- const title = 'Hello'
+ const title = 'Hello, Vue 3!'
```

---

## 📈 Mermaid 图表

纯文本绘制流程图、时序图、甘特图，告别截图：

### 流程图

```mermaid
flowchart LR
    A[📥 请求进入] --> B{是否登录?}
    B -- 是 --> C[🛡 校验权限]
    B -- 否 --> D[🔑 跳转登录]
    C --> E[⚙️ 业务处理]
    E --> F[📤 返回结果]
    D --> F
```

### 时序图

```mermaid
sequenceDiagram
    participant U as 用户
    participant V as Vue 组件
    participant P as Pinia
    participant A as API

    U->>V: 点击按钮
    V->>P: dispatch(action)
    P->>A: fetch('/data')
    A-->>P: 返回 JSON
    P-->>V: 更新 state
    V-->>U: 视图刷新
```

### 饼图

```mermaid
pie title 技术栈占比
    "Vue 3" : 45
    "TypeScript" : 25
    "Vite" : 15
    "其他" : 15
```

---

## 📐 数学公式

用 KaTeX 渲染数学公式，写算法文档超方便：

行内公式：当 $a \ne 0$ 时，方程 $ax^2 + bx + c = 0$ 有两个解。

块级公式：

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

矩阵：

$$
\begin{pmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{pmatrix}
$$

---

## 📦 折叠面板

用 `<details>` 把长内容收起来，保持文档清爽：

<details>
<summary>🔧 点击展开：环境配置完整步骤</summary>

### 1. 安装依赖
```bash
pnpm install
```

### 2. 启动开发服务器
```bash
pnpm dev
```

### 3. 构建生产包
```bash
pnpm build
```

> ✅ 完成后访问 http://localhost:5173

</details>

<details>
<summary>❓ 常见问题 FAQ</summary>

- **Q: 端口被占用怎么办？**
  A: 修改 `vite.config.ts` 中的 `server.port`。

- **Q: 如何开启 TS 严格模式？**
  A: 在 `tsconfig.json` 中设置 `"strict": true`。

</details>

---

## ✅ 任务列表

用任务清单跟踪进度，一目了然：

- [x] 项目初始化
- [x] 集成 Vue Router
- [x] 集成 Pinia 状态管理
- [x] 配置 ESLint + Prettier
- [ ] 单元测试覆盖
- [ ] CI/CD 流水线
- [ ] 文档站点部署

---

## 📏 进度条

用 Emoji 拼出直观的进度展示：

| 模块 | 进度 | 可视化 |
|------|------|--------|
| 登录注册 | 100% | 🟩🟩🟩🟩🟩 |
| 首页 | 80% | 🟩🟩🟩🟩⬜ |
| 详情页 | 60% | 🟩🟩🟩⬜⬜ |
| 个人中心 | 40% | 🟩🟩⬜⬜⬜ |
| 设置页 | 0% | ⬜⬜⬜⬜⬜ |

---

<div align="center">

### 🎉 恭喜你看到了最后！

> 以上效果均可在支持 GFM / Mermaid / KaTeX 的 Markdown 渲染器中呈现。
> 复制这份文件，开始装扮你的项目文档吧 🚀

---

*Made with ❤️ using Markdown · 最后更新 2026-12-11*

</div>
