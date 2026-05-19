# AGENTS.md — madoka-blog

Vue 3 创意项目，可拖拽图片视窗展示。项目处于早期阶段。

## 技术栈

- **框架**: Vue 3.5 + TypeScript 6.0 + Vite 8
- **样式**: Less（`scoped`）
- **状态**: Pinia 3（已安装，尚未使用）
- **路由**: Vue Router 5（已安装，尚未使用）
- **动画**: GSAP 3
- **工具**: Lodash, @vueuse/core

## 命令

```bash
npm run dev      # 开发服务器
npm run build    # 类型检查 + 构建
npm run preview  # 预览构建产物
```

## 路径别名

| 别名 | 路径 |
|------|------|
| `@/` | `src/` |
| `@apps/` | `src/views/apps/` |
| `@wails/` | `bindings/` |

## 自动导入

`unplugin-auto-import` 已配置，以下无需手动 import：

- `vue` / `vue-router` / `@vueuse/core` / `vue/macros` 的全部导出
- `src/utils/global/` 下的导出（目录尚不存在）

## 架构约定

### 响应式模块模式（IIFE）

业务逻辑封装为 IIFE，响应式状态放在 `reactive()` 的 `s` 对象中：

```ts
const Module = (() => {
  const someMethod = () => { /* ... */ };
  const s = reactive({
    state: "",
    someMethod,
  });
  return s;
})();
```

模板中通过 `Module.xxx` 访问。

### 自定义指令

指令放在 `src/directive/` 下，每个指令一个子目录，用 `as Directive<HTMLElement>` 标注类型。

### 样式

- Less + `scoped`
- 类名 kebab-case，BEM 用 `__` 分隔（如 `slice-window__viewport`）

### TypeScript

- `erasableSyntaxOnly: true` — 类型导入必须用 `import type`
- `noUnusedLocals` / `noUnusedParameters` 开启 — 未使用变量会报错
- Props 用 `defineProps<{ ... }>()` 泛型写法
