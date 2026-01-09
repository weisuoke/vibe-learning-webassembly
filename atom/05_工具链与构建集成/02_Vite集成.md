# Vite 集成

> WebAssembly 学习 - 工具链与构建集成 - 知识点 02

---

## 【30字核心】

**Vite 是现代前端构建工具，通过原生 ESM 和插件系统，让 WebAssembly 模块像普通 JS 一样导入使用，实现极速开发体验。**

---

## 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是用类比或经验推断。

### Vite 集成 WebAssembly 的第一性原理 🎯

#### 1. 最基础的定义

**Vite + WASM = 在现代前端工具链中无缝使用 WebAssembly**

Vite 解决了两个问题：
1. **开发时**：让 WASM 模块能被 `import` 语句直接加载
2. **构建时**：正确处理 WASM 文件的打包和优化

仅此而已！没有更基础的了。

#### 2. 为什么需要 Vite 集成？

**核心问题：浏览器不能直接 `import` WASM 文件**

```javascript
// ❌ 浏览器不支持
import { add } from './math.wasm';

// ✅ 需要手动处理
const response = await fetch('./math.wasm');
const buffer = await response.arrayBuffer();
const { instance } = await WebAssembly.instantiate(buffer);
const { add } = instance.exports;
```

**传统方式的问题：**
- 每次都要写大量样板代码
- 没有 TypeScript 类型支持
- 没有热更新（HMR）
- 路径处理复杂

**Vite 的解决方案：**

```javascript
// ✅ 有了 Vite 插件后
import init, { add } from './math-wasm';
await init();
console.log(add(1, 2));
```

#### 3. Vite 集成的三层价值

##### 价值1：开发体验一致性

让 WASM 模块和普通 JS 模块的使用方式完全一致：

```javascript
// 普通 JS 模块
import { helper } from './utils.js';

// WASM 模块（有了 Vite 后）
import init, { wasmHelper } from './wasm-utils';
await init();
```

##### 价值2：原生 ESM 加速

Vite 利用浏览器原生 ES Module：
- 开发服务器启动极快（毫秒级）
- 按需编译，只处理当前页面需要的模块
- WASM 文件也享受这个优势

```
传统打包工具（Webpack）：
启动 → 打包所有文件 → 启动服务器 → 可访问
（可能需要几十秒）

Vite：
启动 → 直接启动服务器 → 按需编译
（几百毫秒）
```

##### 价值3：生产构建优化

- WASM 文件自动被正确处理
- 支持代码分割（Code Splitting）
- 自动处理 MIME 类型
- 支持 CDN 路径

#### 4. 从第一性原理推导配置

**推理链：**

```
1. 我想在前端项目中使用 WASM
   ↓
2. 直接 import WASM 文件浏览器不支持
   ↓
3. 需要工具帮我处理 WASM 的加载
   ↓
4. Vite 是现代前端构建工具，支持插件扩展
   ↓
5. vite-plugin-wasm 让 Vite 能处理 WASM
   ↓
6. 配置好后，WASM 像普通模块一样使用
   ↓
7. 开发体验和 JS 完全一致，同时享受高性能
```

#### 5. 一句话总结第一性原理

**Vite 集成解决的核心问题是"让 WebAssembly 融入现代前端开发流程"，通过插件系统屏蔽了 WASM 加载的复杂性，让开发者专注于业务逻辑而非底层细节。**

---

## 【3个核心概念】

### 核心概念1：vite-plugin-wasm 插件 🔌

**这是让 Vite 支持 WebAssembly 的核心插件。**

**安装：**
```bash
npm install vite-plugin-wasm vite-plugin-top-level-await --save-dev
```

**为什么需要两个插件？**

| 插件 | 作用 |
|------|------|
| `vite-plugin-wasm` | 处理 WASM 文件的导入 |
| `vite-plugin-top-level-await` | 支持顶层 await（WASM 初始化需要） |

**基础配置：**

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [
    wasm(),
    topLevelAwait()
  ]
});
```

**配置后的使用方式：**

```typescript
// src/main.ts
import init, { add, multiply } from './wasm/my-math';

// 初始化 WASM 模块
await init();

// 使用 WASM 函数
console.log(add(1, 2));      // 3
console.log(multiply(3, 4)); // 12
```

**插件工作原理：**

```
原始代码：
import init, { add } from './wasm/my-math';

           ↓ vite-plugin-wasm 处理

转换后：
1. 检测到 WASM 相关导入
2. 在开发模式下：配置正确的 MIME 类型，让浏览器能加载 .wasm
3. 在构建模式下：将 WASM 文件正确打包到产物中
4. 确保 init() 函数能正确找到 .wasm 文件路径
```

**在 WebAssembly 实战中的应用：**

```typescript
// vite.config.ts - 完整配置
import { defineConfig } from 'vite';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [
    react(),            // React 支持
    wasm(),             // WASM 支持
    topLevelAwait()     // 顶层 await 支持
  ],
  build: {
    target: 'esnext'    // 确保支持最新特性
  }
});
```

---

### 核心概念2：项目结构组织 📁

**合理的项目结构让 WASM 集成更清晰。**

**推荐的项目结构：**

```
my-vite-wasm-project/
├── src/
│   ├── main.ts                 # 入口文件
│   ├── App.tsx                 # 主组件
│   ├── components/             # UI 组件
│   │   └── ImageProcessor.tsx
│   └── wasm/                   # WASM 模块目录
│       ├── image-processor/    # wasm-pack 输出
│       │   ├── image_processor.js
│       │   ├── image_processor.d.ts
│       │   ├── image_processor_bg.wasm
│       │   └── package.json
│       └── index.ts            # WASM 模块统一导出
├── rust/                       # Rust 源码（可选）
│   ├── image-processor/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       └── lib.rs
│   └── build.sh                # 构建脚本
├── vite.config.ts
├── package.json
└── tsconfig.json
```

**WASM 模块统一导出：**

```typescript
// src/wasm/index.ts
export * from './image-processor/image_processor';
export { default as initImageProcessor } from './image-processor/image_processor';

// 便捷的初始化函数
let initialized = false;

export async function initAllWasm() {
  if (initialized) return;

  const { default: initImageProcessor } = await import('./image-processor/image_processor');
  await initImageProcessor();

  initialized = true;
}
```

**在组件中使用：**

```typescript
// src/components/ImageProcessor.tsx
import { useEffect, useState } from 'react';
import { initAllWasm } from '../wasm';
import { grayscale, blur } from '../wasm';

export function ImageProcessor() {
  const [ready, setReady] = useState(false);

  useEffect(() => {
    initAllWasm().then(() => setReady(true));
  }, []);

  if (!ready) return <div>Loading WASM...</div>;

  // 使用 WASM 函数
  // ...
}
```

**Rust 源码与前端项目的关系：**

```bash
# 方式1：Rust 项目在前端项目内
my-vite-wasm-project/
├── rust/
│   └── my-wasm/
│       └── Cargo.toml
└── package.json

# 方式2：独立的 Rust 项目
my-rust-wasm/         # 独立的 Rust 项目
├── Cargo.toml
└── src/
    └── lib.rs

my-vite-project/      # 前端项目
├── src/
│   └── wasm/         # 复制或链接 wasm-pack 输出
└── package.json
```

**构建脚本示例：**

```bash
#!/bin/bash
# rust/build.sh

# 进入 Rust 项目目录
cd rust/image-processor

# 构建 WASM
wasm-pack build --target bundler --out-dir ../../src/wasm/image-processor

echo "WASM build complete!"
```

---

### 核心概念3：开发模式 vs 生产模式 🔄

**Vite 在两种模式下处理 WASM 的方式不同。**

**开发模式（dev）特点：**

```bash
npm run dev
# 或
vite
```

- 使用原生 ESM，不打包
- WASM 文件直接由浏览器加载
- 支持热更新（修改 JS 代码后自动刷新）
- 启动极快（毫秒级）

```typescript
// 开发模式下，Vite 会：
// 1. 启动开发服务器
// 2. 配置正确的 MIME 类型（application/wasm）
// 3. 按需编译 TypeScript/JSX
// 4. WASM 文件直接提供，无需预处理
```

**生产模式（build）特点：**

```bash
npm run build
# 或
vite build
```

- 完整打包，生成优化后的产物
- WASM 文件被复制到 `dist/assets/`
- 文件名添加 hash（如 `xxx_bg-abc123.wasm`）
- JS 代码被压缩混淆

```typescript
// 生产构建后的目录结构：
// dist/
// ├── index.html
// ├── assets/
// │   ├── index-xxx.js       # 打包后的 JS
// │   ├── index-xxx.css      # 打包后的 CSS
// │   └── image_processor_bg-xxx.wasm  # WASM 文件
```

**配置差异：**

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [
    wasm(),
    topLevelAwait()
  ],
  // 开发服务器配置
  server: {
    port: 3000,
    // 开发时可能需要的 headers
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp'
    }
  },
  // 生产构建配置
  build: {
    target: 'esnext',
    // 确保 WASM 文件被正确处理
    rollupOptions: {
      output: {
        // 自定义 WASM 文件名
        assetFileNames: (assetInfo) => {
          if (assetInfo.name?.endsWith('.wasm')) {
            return 'assets/wasm/[name]-[hash][extname]';
          }
          return 'assets/[name]-[hash][extname]';
        }
      }
    }
  }
});
```

**预览生产构建：**

```bash
npm run build
npm run preview
# 或
vite build && vite preview
```

---

### 扩展概念：TypeScript 类型支持

**wasm-pack 自动生成 `.d.ts` 类型定义文件。**

**类型定义示例：**

```typescript
// src/wasm/image-processor/image_processor.d.ts（自动生成）

/**
 * 灰度化图像
 * @param data - RGBA 像素数据
 */
export function grayscale(data: Uint8Array): void;

/**
 * 模糊图像
 * @param data - RGBA 像素数据
 * @param width - 图像宽度
 * @param height - 图像高度
 * @returns 处理后的像素数据
 */
export function blur(data: Uint8Array, width: number, height: number): Uint8Array;

/**
 * 初始化 WASM 模块
 */
export default function init(
  input?: RequestInfo | URL | Response | BufferSource | WebAssembly.Module
): Promise<void>;
```

**在 TypeScript 中使用：**

```typescript
// src/main.ts
import init, { grayscale, blur } from './wasm/image-processor/image_processor';

async function processImage(imageData: ImageData) {
  await init();

  // 类型安全：TypeScript 知道参数类型
  const data = new Uint8Array(imageData.data);
  grayscale(data);  // ✅ 类型检查通过

  // grayscale("invalid");  // ❌ 类型错误
}
```

**tsconfig.json 配置：**

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "types": ["vite/client"],
    // 确保能找到 WASM 模块的类型定义
    "paths": {
      "@wasm/*": ["./src/wasm/*"]
    }
  },
  "include": ["src"]
}
```

---

## 【最小可用】

掌握以下 **20% 的核心知识**，就能解决 **80% 的 Vite + WASM 集成问题**：

### 4.1 最小化配置

**步骤1：创建 Vite 项目**

```bash
npm create vite@latest my-wasm-app -- --template vanilla-ts
cd my-wasm-app
npm install
```

**步骤2：安装 WASM 插件**

```bash
npm install vite-plugin-wasm vite-plugin-top-level-await -D
```

**步骤3：配置 Vite**

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [wasm(), topLevelAwait()]
});
```

**步骤4：添加 WASM 模块**

```bash
# 假设你有一个 Rust WASM 项目
cd my-rust-project
wasm-pack build --target bundler --out-dir ../my-wasm-app/src/wasm/my-module
```

**步骤5：使用 WASM**

```typescript
// src/main.ts
import init, { add } from './wasm/my-module/my_module';

async function main() {
  await init();
  console.log('1 + 2 =', add(1, 2));
}

main();
```

### 4.2 完整示例项目

**package.json：**

```json
{
  "name": "vite-wasm-demo",
  "private": true,
  "version": "0.0.1",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "build:wasm": "cd rust/my-wasm && wasm-pack build --target bundler --out-dir ../../src/wasm/my-wasm"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vite": "^5.0.0",
    "vite-plugin-top-level-await": "^1.4.0",
    "vite-plugin-wasm": "^3.3.0"
  }
}
```

**src/main.ts：**

```typescript
import init, { greet, add, fibonacci } from './wasm/my-wasm/my_wasm';

async function main() {
  // 初始化 WASM
  await init();
  console.log('WASM 模块已加载！');

  // 测试函数调用
  document.getElementById('app')!.innerHTML = `
    <h1>Vite + WebAssembly</h1>
    <p>${greet('Vite')}</p>
    <p>1 + 2 = ${add(1, 2)}</p>
    <p>fib(10) = ${fibonacci(10)}</p>
  `;
}

main();
```

### 4.3 常用配置选项

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [wasm(), topLevelAwait()],

  // 开发服务器
  server: {
    port: 3000,
    open: true,  // 自动打开浏览器
  },

  // 构建选项
  build: {
    target: 'esnext',
    sourcemap: true,  // 生成 sourcemap
  },

  // 路径别名
  resolve: {
    alias: {
      '@': '/src',
      '@wasm': '/src/wasm',
    }
  }
});
```

### 4.4 解决常见问题

**问题1：SharedArrayBuffer 不可用**

某些 WASM 功能需要 SharedArrayBuffer，需要设置特殊 headers：

```typescript
// vite.config.ts
export default defineConfig({
  server: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp'
    }
  }
});
```

**问题2：生产环境 WASM 路径错误**

确保 `base` 配置正确：

```typescript
export default defineConfig({
  base: '/my-app/',  // 如果部署在子路径
});
```

**这些知识足以：**
- 创建一个支持 WASM 的 Vite 项目
- 正确配置开发和生产环境
- 解决常见的集成问题

---

## 【1个类比】

### 类比1：Vite = 同声传译 🎙️

**日常类比（10岁小朋友能懂）：**

想象你在一个国际会议上：

```
┌─────────────────────────────────────┐
│  问题：会议上有说各种语言的人       │
│  - 中文演讲者                       │
│  - 英文演讲者                       │
│  - WebAssembly 演讲者（机器语言）   │
│                                     │
│  你（浏览器）只懂 JavaScript        │
└─────────────────────────────────────┘
```

**Vite 就是同声传译系统：**

| 角色 | 类比 |
|------|------|
| Vite | 同声传译系统 |
| vite-plugin-wasm | WebAssembly 翻译员 |
| TypeScript | 中文翻译员 |
| 浏览器 | 只懂 JavaScript 的听众 |

```javascript
// 开发模式 = 现场同传
// 演讲者说一句，翻译一句，你立刻能听懂

// 生产模式 = 提前录制带字幕的视频
// 所有内容都预先翻译好，播放流畅
```

---

### 类比2：Vite vs Webpack = 点餐 vs 自助餐 🍽️

**日常类比：**

| 概念 | Webpack | Vite |
|------|---------|------|
| 启动方式 | 自助餐（先把所有菜做好） | 点餐（点什么做什么） |
| 启动速度 | 慢（要准备所有菜） | 快（只准备你要的） |
| 热更新 | 重新上一整桌菜 | 只换你点的那道菜 |
| WASM 处理 | 需要复杂配置 | 插件即用 |

```javascript
// Webpack 方式（自助餐）
// 1. 打包所有模块
// 2. 包括 WASM、TypeScript、CSS...
// 3. 全部打包完才能启动服务器
// 启动时间：30秒 ~ 几分钟

// Vite 方式（点餐）
// 1. 立刻启动服务器
// 2. 你访问哪个页面，就编译哪些文件
// 3. WASM 直接交给浏览器加载
// 启动时间：几百毫秒
```

---

### 类比3：前端类比 - ES Module 原生支持 📦

**前端开发者熟悉的概念：**

| Vite 特性 | 前端类比 |
|-----------|----------|
| 原生 ESM | `<script type="module">` |
| vite-plugin-wasm | 让 WASM 也能 import |
| 开发服务器 | 带有 HMR 的 live server |
| 生产构建 | Rollup 打包 |

**代码对比：**

```html
<!-- 传统方式（无 Vite）-->
<script type="module">
  // WASM 不能直接 import
  const response = await fetch('./math.wasm');
  const buffer = await response.arrayBuffer();
  const { instance } = await WebAssembly.instantiate(buffer);
  const { add } = instance.exports;
</script>

<!-- 有 Vite 后 -->
<script type="module">
  // 像普通模块一样 import
  import init, { add } from './wasm/math';
  await init();
  console.log(add(1, 2));
</script>
```

---

### 类比4：插件系统 = 乐高积木 🧱

**日常类比：**

```
┌─────────────────────────────────────┐
│  Vite = 乐高底板                     │
│                                     │
│  插件 = 不同功能的乐高块             │
│  - vite-plugin-wasm: WASM 功能块    │
│  - @vitejs/plugin-react: React 块  │
│  - vite-plugin-pwa: PWA 块         │
│                                     │
│  组合起来 = 完整的应用              │
└─────────────────────────────────────┘
```

```typescript
// 像拼乐高一样组合功能
export default defineConfig({
  plugins: [
    react(),      // React 支持
    wasm(),       // WASM 支持
    pwa(),        // PWA 支持
    // 想要什么功能，加什么插件
  ]
});
```

---

### 类比总结表

| 概念 | 日常类比 | 前端类比 | 作用 |
|------|----------|----------|------|
| Vite | 同声传译系统 | 原生 ESM 开发服务器 | 快速开发体验 |
| vite-plugin-wasm | WASM 翻译员 | WASM loader | 处理 WASM 导入 |
| 开发模式 | 点餐 | HMR + 按需编译 | 极速启动 |
| 生产模式 | 预制餐 | Rollup 打包 | 优化产物 |
| 插件系统 | 乐高积木 | 中间件 | 扩展功能 |

---

## 【反直觉点】

### 误区1：Vite 自动支持 WASM ❌

**错误观点：**
> "Vite 是现代构建工具，肯定原生支持 WebAssembly"

**为什么错？**

Vite 核心不包含 WASM 支持，需要安装插件：

```bash
# ❌ 只安装 Vite
npm install vite

# 然后导入 WASM 会报错
# Error: Failed to parse source for import analysis

# ✅ 需要安装插件
npm install vite-plugin-wasm vite-plugin-top-level-await -D
```

**为什么人们容易这样错？**

Vite 宣传"开箱即用"，支持 TypeScript、JSX、CSS Modules 等，给人一种"什么都支持"的印象。但 WASM 是特殊格式，需要额外插件。

**正确理解：**

```typescript
// vite.config.ts
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [wasm(), topLevelAwait()]  // 必须配置！
});
```

---

### 误区2：wasm-pack 的 web 目标最适合 Vite ❌

**错误观点：**
> "Vite 是给浏览器用的，所以 wasm-pack 用 --target web"

**为什么错？**

| 目标 | 适合 Vite？ | 原因 |
|------|------------|------|
| `--target web` | 可以，但不推荐 | 需要手动处理 init() 的 WASM 路径 |
| `--target bundler` | **推荐** | 让 Vite 处理 WASM 文件路径 |

**为什么人们容易这样错？**

"web" 这个词太直观了。但 `--target bundler` 才是给打包工具（包括 Vite）设计的。

**正确理解：**

```bash
# ✅ Vite 项目推荐
wasm-pack build --target bundler --out-dir src/wasm/my-module

# web 目标需要额外处理
wasm-pack build --target web --out-dir src/wasm/my-module
# 然后需要手动指定 WASM 路径
import init from './wasm/my-module/my_module';
await init('./wasm/my-module/my_module_bg.wasm');  // 需要手动指定
```

---

### 误区3：WASM 模块支持热更新 ❌

**错误观点：**
> "Vite 支持 HMR，所以修改 Rust 代码后 WASM 会自动更新"

**为什么错？**

Vite 的 HMR 只处理 JavaScript/TypeScript 文件。WASM 文件是二进制的，需要：

1. 重新运行 `wasm-pack build`
2. 刷新浏览器

**为什么人们容易这样错？**

HMR 体验太好了，容易认为所有文件都支持。但 WASM 的编译过程在 Vite 之外（由 wasm-pack 完成）。

**正确理解：**

```bash
# 开发流程
# 终端1：Vite 开发服务器
npm run dev

# 终端2：监听 Rust 文件变化，自动重新构建
# 可以用 cargo-watch 或 watchexec
cargo watch -s "wasm-pack build --target bundler --out-dir ../frontend/src/wasm/my-module"

# 或者写个 npm script
# package.json
{
  "scripts": {
    "dev": "vite",
    "dev:wasm": "cargo watch -C rust/my-module -s 'wasm-pack build --target bundler --out-dir ../../src/wasm/my-module'"
  }
}
```

---

## 【实战代码】

### 示例1：完整的 Vite + WASM 项目

**项目结构：**

```
vite-wasm-demo/
├── src/
│   ├── main.ts
│   ├── wasm/
│   │   └── calculator/
│   │       ├── calculator.js
│   │       ├── calculator.d.ts
│   │       ├── calculator_bg.wasm
│   │       └── package.json
│   └── style.css
├── rust/
│   └── calculator/
│       ├── Cargo.toml
│       └── src/
│           └── lib.rs
├── index.html
├── package.json
├── vite.config.ts
└── tsconfig.json
```

**rust/calculator/Cargo.toml：**

```toml
[package]
name = "calculator"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wasm-bindgen = "0.2"

[profile.release]
opt-level = "s"
lto = true
```

**rust/calculator/src/lib.rs：**

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn add(a: f64, b: f64) -> f64 {
    a + b
}

#[wasm_bindgen]
pub fn subtract(a: f64, b: f64) -> f64 {
    a - b
}

#[wasm_bindgen]
pub fn multiply(a: f64, b: f64) -> f64 {
    a * b
}

#[wasm_bindgen]
pub fn divide(a: f64, b: f64) -> Result<f64, JsValue> {
    if b == 0.0 {
        Err(JsValue::from_str("Cannot divide by zero"))
    } else {
        Ok(a / b)
    }
}

#[wasm_bindgen]
pub fn power(base: f64, exp: i32) -> f64 {
    base.powi(exp)
}

#[wasm_bindgen]
pub fn sqrt(n: f64) -> Result<f64, JsValue> {
    if n < 0.0 {
        Err(JsValue::from_str("Cannot calculate square root of negative number"))
    } else {
        Ok(n.sqrt())
    }
}
```

**package.json：**

```json
{
  "name": "vite-wasm-demo",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "build:wasm": "cd rust/calculator && wasm-pack build --target bundler --out-dir ../../src/wasm/calculator"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "vite": "^5.0.0",
    "vite-plugin-top-level-await": "^1.4.0",
    "vite-plugin-wasm": "^3.3.0"
  }
}
```

**vite.config.ts：**

```typescript
import { defineConfig } from 'vite';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [
    wasm(),
    topLevelAwait()
  ],
  build: {
    target: 'esnext'
  }
});
```

**tsconfig.json：**

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "module": "ESNext",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src"]
}
```

**index.html：**

```html
<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vite + WASM Calculator</title>
</head>
<body>
  <div id="app"></div>
  <script type="module" src="/src/main.ts"></script>
</body>
</html>
```

**src/main.ts：**

```typescript
import './style.css';
import init, { add, subtract, multiply, divide, power, sqrt } from './wasm/calculator/calculator';

// 初始化 WASM 模块
await init();
console.log('WASM Calculator loaded!');

// 创建 UI
document.querySelector<HTMLDivElement>('#app')!.innerHTML = `
  <div class="container">
    <h1>🧮 WASM Calculator</h1>

    <div class="calculator">
      <input type="number" id="num1" placeholder="Number 1" value="10">
      <input type="number" id="num2" placeholder="Number 2" value="3">

      <div class="buttons">
        <button data-op="add">+</button>
        <button data-op="subtract">-</button>
        <button data-op="multiply">×</button>
        <button data-op="divide">÷</button>
        <button data-op="power">^</button>
        <button data-op="sqrt">√</button>
      </div>

      <div class="result">
        <span>Result: </span>
        <span id="result">-</span>
      </div>
    </div>

    <div class="benchmark">
      <button id="benchmark">Run Benchmark (1M operations)</button>
      <div id="benchmark-result"></div>
    </div>
  </div>
`;

// 获取元素
const num1Input = document.getElementById('num1') as HTMLInputElement;
const num2Input = document.getElementById('num2') as HTMLInputElement;
const resultSpan = document.getElementById('result')!;
const benchmarkBtn = document.getElementById('benchmark')!;
const benchmarkResult = document.getElementById('benchmark-result')!;

// 操作函数映射
const operations: Record<string, (a: number, b: number) => number | string> = {
  add: (a, b) => add(a, b),
  subtract: (a, b) => subtract(a, b),
  multiply: (a, b) => multiply(a, b),
  divide: (a, b) => {
    try {
      return divide(a, b);
    } catch (e) {
      return `Error: ${e}`;
    }
  },
  power: (a, b) => power(a, Math.floor(b)),
  sqrt: (a, _) => {
    try {
      return sqrt(a);
    } catch (e) {
      return `Error: ${e}`;
    }
  }
};

// 绑定按钮事件
document.querySelectorAll('button[data-op]').forEach(btn => {
  btn.addEventListener('click', () => {
    const op = btn.getAttribute('data-op')!;
    const a = parseFloat(num1Input.value);
    const b = parseFloat(num2Input.value);
    const result = operations[op](a, b);
    resultSpan.textContent = String(result);
  });
});

// 性能基准测试
benchmarkBtn.addEventListener('click', () => {
  const iterations = 1_000_000;

  // WASM 测试
  const wasmStart = performance.now();
  let wasmResult = 0;
  for (let i = 0; i < iterations; i++) {
    wasmResult += add(i, i + 1);
  }
  const wasmTime = performance.now() - wasmStart;

  // JavaScript 测试
  const jsStart = performance.now();
  let jsResult = 0;
  for (let i = 0; i < iterations; i++) {
    jsResult += i + (i + 1);
  }
  const jsTime = performance.now() - jsStart;

  benchmarkResult.innerHTML = `
    <p>WASM: ${wasmTime.toFixed(2)}ms (result: ${wasmResult})</p>
    <p>JavaScript: ${jsTime.toFixed(2)}ms (result: ${jsResult})</p>
    <p>Ratio: ${(jsTime / wasmTime).toFixed(2)}x</p>
  `;
});
```

**src/style.css：**

```css
:root {
  font-family: Inter, system-ui, sans-serif;
  background: #1a1a2e;
  color: #eee;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.container {
  text-align: center;
  padding: 2rem;
}

h1 {
  color: #00d4ff;
}

.calculator {
  background: #16213e;
  padding: 2rem;
  border-radius: 1rem;
  margin: 1rem 0;
}

input {
  padding: 0.8rem;
  margin: 0.5rem;
  border: none;
  border-radius: 0.5rem;
  font-size: 1.2rem;
  width: 120px;
  text-align: center;
}

.buttons {
  margin: 1rem 0;
}

button {
  padding: 1rem 1.5rem;
  margin: 0.3rem;
  border: none;
  border-radius: 0.5rem;
  font-size: 1.2rem;
  cursor: pointer;
  background: #00d4ff;
  color: #1a1a2e;
  transition: transform 0.1s;
}

button:hover {
  transform: scale(1.05);
}

button:active {
  transform: scale(0.95);
}

.result {
  font-size: 1.5rem;
  margin-top: 1rem;
}

#result {
  color: #00d4ff;
  font-weight: bold;
}

.benchmark {
  margin-top: 2rem;
}

#benchmark {
  background: #e94560;
}

#benchmark-result {
  margin-top: 1rem;
  text-align: left;
  font-family: monospace;
}
```

**运行步骤：**

```bash
# 1. 构建 WASM
npm run build:wasm

# 2. 启动开发服务器
npm run dev

# 3. 打开浏览器访问 http://localhost:5173
```

---

### 示例2：与 React 集成

**vite.config.ts：**

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [
    react(),
    wasm(),
    topLevelAwait()
  ],
  build: {
    target: 'esnext'
  }
});
```

**src/hooks/useWasm.ts：**

```typescript
import { useState, useEffect } from 'react';

type WasmModule = {
  greet: (name: string) => string;
  calculate: (a: number, b: number) => number;
};

let wasmModule: WasmModule | null = null;
let initPromise: Promise<WasmModule> | null = null;

export function useWasm() {
  const [isReady, setIsReady] = useState(wasmModule !== null);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    if (wasmModule) {
      setIsReady(true);
      return;
    }

    if (!initPromise) {
      initPromise = (async () => {
        const { default: init, greet, calculate } = await import(
          '../wasm/my-module/my_module'
        );
        await init();
        wasmModule = { greet, calculate };
        return wasmModule;
      })();
    }

    initPromise
      .then(() => setIsReady(true))
      .catch((e) => setError(e));
  }, []);

  return {
    isReady,
    error,
    wasm: wasmModule
  };
}
```

**src/components/WasmDemo.tsx：**

```tsx
import { useState } from 'react';
import { useWasm } from '../hooks/useWasm';

export function WasmDemo() {
  const { isReady, error, wasm } = useWasm();
  const [name, setName] = useState('React');
  const [a, setA] = useState(10);
  const [b, setB] = useState(20);

  if (error) {
    return <div className="error">Failed to load WASM: {error.message}</div>;
  }

  if (!isReady || !wasm) {
    return <div className="loading">Loading WASM module...</div>;
  }

  return (
    <div className="wasm-demo">
      <h2>WASM Demo with React</h2>

      <div className="section">
        <h3>Greet Function</h3>
        <input
          value={name}
          onChange={(e) => setName(e.target.value)}
          placeholder="Enter name"
        />
        <p>Result: {wasm.greet(name)}</p>
      </div>

      <div className="section">
        <h3>Calculate Function</h3>
        <input
          type="number"
          value={a}
          onChange={(e) => setA(Number(e.target.value))}
        />
        <span> + </span>
        <input
          type="number"
          value={b}
          onChange={(e) => setB(Number(e.target.value))}
        />
        <p>Result: {wasm.calculate(a, b)}</p>
      </div>
    </div>
  );
}
```

**src/App.tsx：**

```tsx
import { WasmDemo } from './components/WasmDemo';

function App() {
  return (
    <div className="app">
      <h1>Vite + React + WebAssembly</h1>
      <WasmDemo />
    </div>
  );
}

export default App;
```

---

### 示例3：图像处理应用

**src/App.tsx：**

```tsx
import { useState, useRef, useEffect } from 'react';
import init, { grayscale, invert, brightness } from './wasm/image-processor/image_processor';

function App() {
  const [wasmReady, setWasmReady] = useState(false);
  const [imageLoaded, setImageLoaded] = useState(false);
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const originalDataRef = useRef<ImageData | null>(null);

  // 初始化 WASM
  useEffect(() => {
    init().then(() => {
      setWasmReady(true);
      console.log('Image processor WASM loaded');
    });
  }, []);

  // 加载图片
  const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    const img = new Image();
    img.onload = () => {
      const canvas = canvasRef.current!;
      canvas.width = img.width;
      canvas.height = img.height;
      const ctx = canvas.getContext('2d')!;
      ctx.drawImage(img, 0, 0);
      originalDataRef.current = ctx.getImageData(0, 0, canvas.width, canvas.height);
      setImageLoaded(true);
    };
    img.src = URL.createObjectURL(file);
  };

  // 应用滤镜
  const applyFilter = (filter: 'grayscale' | 'invert' | 'brightness') => {
    if (!canvasRef.current || !imageLoaded) return;

    const ctx = canvasRef.current.getContext('2d')!;
    const imageData = ctx.getImageData(
      0, 0,
      canvasRef.current.width,
      canvasRef.current.height
    );

    // 调用 WASM 函数
    switch (filter) {
      case 'grayscale':
        grayscale(imageData.data);
        break;
      case 'invert':
        invert(imageData.data);
        break;
      case 'brightness':
        brightness(imageData.data, 1.3);
        break;
    }

    ctx.putImageData(imageData, 0, 0);
  };

  // 重置
  const reset = () => {
    if (!canvasRef.current || !originalDataRef.current) return;
    const ctx = canvasRef.current.getContext('2d')!;
    ctx.putImageData(originalDataRef.current, 0, 0);
  };

  return (
    <div className="app">
      <h1>🖼️ WASM Image Processor</h1>

      {!wasmReady && <p>Loading WASM module...</p>}

      {wasmReady && (
        <>
          <input type="file" accept="image/*" onChange={handleFileChange} />

          {imageLoaded && (
            <div className="controls">
              <button onClick={() => applyFilter('grayscale')}>Grayscale</button>
              <button onClick={() => applyFilter('invert')}>Invert</button>
              <button onClick={() => applyFilter('brightness')}>Brighten</button>
              <button onClick={reset}>Reset</button>
            </div>
          )}

          <canvas ref={canvasRef} />
        </>
      )}
    </div>
  );
}

export default App;
```

---

## 【面试必问】

### 问题1："为什么选择 Vite 来集成 WebAssembly？有什么优势？"

**普通回答（❌ 不出彩）：**
> "Vite 比较快，而且配置简单。"

**出彩回答（✅ 推荐）：**

> **Vite 是目前最适合 WASM 开发的前端工具，有四个核心优势：**
>
> **1. 开发速度快：**
> - 使用原生 ES Module，不需要预打包
> - 启动毫秒级，而 Webpack 可能需要几十秒
> - 这对 WASM 开发很重要：我可能频繁修改 Rust 代码，每次都要重新测试
>
> **2. 配置简单：**
> ```typescript
> // 只需要两行配置
> plugins: [wasm(), topLevelAwait()]
> ```
> 对比 Webpack，需要配置 loader、experiments.asyncWebAssembly 等多个选项
>
> **3. 开发体验一致：**
> - WASM 模块的导入语法和 JS 模块完全一致
> - TypeScript 类型支持开箱即用
> - 调试体验流畅
>
> **4. 生产构建优化：**
> - 使用 Rollup，产物体积更小
> - WASM 文件自动处理 hash 和路径
> - 支持代码分割，可以按需加载 WASM
>
> 在我的项目中，从 Webpack 迁移到 Vite 后，开发服务器启动时间从 30 秒缩短到 300 毫秒。

**为什么这个回答出彩？**
1. ✅ 有数据对比（毫秒 vs 几十秒）
2. ✅ 有代码示例
3. ✅ 对比了竞品（Webpack）
4. ✅ 有实际项目经验

---

### 问题2："Vite 中如何处理 WASM 模块的热更新？"

**普通回答（❌ 不出彩）：**
> "Vite 支持 HMR，会自动更新 WASM。"

**出彩回答（✅ 推荐）：**

> **这是一个很好的问题，其实 WASM 本身不支持热更新，但我们可以通过工作流优化来改善开发体验：**
>
> **1. WASM 不能真正热更新的原因：**
> - WASM 是二进制文件，编译过程在 Vite 之外
> - wasm-pack 需要重新运行才能生成新的 .wasm
> - 浏览器需要重新加载整个 WASM 模块
>
> **2. 我的解决方案：**
>
> ```bash
> # 终端1：Vite 开发服务器
> npm run dev
>
> # 终端2：监听 Rust 文件变化
> cargo watch -s "wasm-pack build --target bundler --out-dir ../frontend/src/wasm/module"
> ```
>
> **3. 优化建议：**
> - 把业务逻辑放在 TypeScript 中，WASM 只处理计算密集的部分
> - 这样大部分修改只涉及 TS 文件，可以享受 HMR
> - WASM 模块变化时，页面会自动刷新（不是热更新，但可以接受）
>
> **4. 如果用 Turborepo 或 Nx：**
> - 可以配置 watch 任务，自动触发 wasm-pack build
> - 通过 monorepo 管理 Rust 和 TypeScript 代码

**为什么这个回答出彩？**
1. ✅ 诚实说明技术限制
2. ✅ 提供了实际可行的解决方案
3. ✅ 有优化建议
4. ✅ 提到了高级工具（Turborepo）

---

## 【化骨绵掌】

将 Vite 集成拆成 **10 个 2 分钟知识卡片**：

---

### 卡片1：为什么用 Vite 🚀

**一句话：** Vite 是下一代前端构建工具，比 Webpack 快 10-100 倍。

**核心优势：**
- 原生 ES Module，无需预打包
- 毫秒级启动
- 按需编译
- 配置简单

**对 WASM 的价值：** 让 WASM 开发体验和普通 JS 开发一样流畅。

---

### 卡片2：安装 WASM 插件 📦

**一句话：** Vite 需要插件才能支持 WASM。

```bash
npm install vite-plugin-wasm vite-plugin-top-level-await -D
```

**为什么需要两个？**
- `vite-plugin-wasm`：处理 .wasm 文件
- `vite-plugin-top-level-await`：支持顶层 await（初始化需要）

---

### 卡片3：最小配置 ⚙️

**一句话：** 三行代码配置 Vite 支持 WASM。

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [wasm(), topLevelAwait()]
});
```

---

### 卡片4：导入 WASM 模块 📥

**一句话：** 像导入 JS 模块一样导入 WASM。

```typescript
import init, { add, multiply } from './wasm/calculator/calculator';

// 初始化
await init();

// 使用
console.log(add(1, 2));
```

**关键点：** 必须先调用 `init()` 再使用其他函数。

---

### 卡片5：项目结构建议 📁

**一句话：** 合理的结构让开发更清晰。

```
src/
├── main.ts
├── wasm/
│   ├── module-a/    # wasm-pack 输出
│   ├── module-b/
│   └── index.ts     # 统一导出
└── components/
```

**建议：** 用 `src/wasm/index.ts` 统一管理初始化和导出。

---

### 卡片6：wasm-pack 目标选择 🎯

**一句话：** Vite 项目用 `--target bundler`。

```bash
# ✅ 推荐
wasm-pack build --target bundler --out-dir src/wasm/my-module

# ❌ 不推荐（需要手动处理路径）
wasm-pack build --target web
```

**原因：** bundler 目标让 Vite 自动处理 WASM 文件路径。

---

### 卡片7：TypeScript 类型支持 📝

**一句话：** wasm-pack 自动生成 TypeScript 类型定义。

```typescript
// 自动生成的 .d.ts
export function add(a: number, b: number): number;
export function greet(name: string): string;
export default function init(): Promise<void>;
```

**效果：**
- IDE 智能提示
- 编译时类型检查
- 文档自动生成

---

### 卡片8：开发与生产模式 🔄

**一句话：** 两种模式处理 WASM 的方式不同。

| 模式 | 命令 | WASM 处理方式 |
|------|------|--------------|
| 开发 | `npm run dev` | 直接由浏览器加载 |
| 生产 | `npm run build` | 打包到 dist/assets/ |

```bash
# 开发
npm run dev

# 生产构建
npm run build && npm run preview
```

---

### 卡片9：与 React/Vue 集成 ⚛️

**一句话：** 在 React/Vue 项目中使用 WASM 只需添加插件。

```typescript
// vite.config.ts
import react from '@vitejs/plugin-react';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [
    react(),          // 框架插件
    wasm(),           // WASM 支持
    topLevelAwait()
  ]
});
```

**建议：** 用自定义 Hook 封装 WASM 初始化逻辑。

---

### 卡片10：常见问题速查 ❓

**问题1：WASM 文件 404**
```typescript
// 确保使用 bundler 目标
wasm-pack build --target bundler
```

**问题2：顶层 await 报错**
```typescript
// 添加 vite-plugin-top-level-await
plugins: [wasm(), topLevelAwait()]
```

**问题3：生产环境路径错误**
```typescript
// 检查 base 配置
export default defineConfig({
  base: '/my-app/'  // 如果部署在子路径
});
```

---

## 【一句话总结】

**Vite 通过 vite-plugin-wasm 插件让 WebAssembly 模块像普通 ES Module 一样导入使用，结合原生 ESM 的毫秒级启动和按需编译特性，为 WASM 开发提供了与 JavaScript 完全一致的流畅开发体验，是现代前端项目集成 WebAssembly 的首选构建工具。**

---

## 学习检查清单

完成本知识点学习后，你应该能够：

- [ ] 创建一个支持 WASM 的 Vite 项目
- [ ] 正确安装和配置 vite-plugin-wasm
- [ ] 理解为什么需要 vite-plugin-top-level-await
- [ ] 组织合理的项目结构
- [ ] 在 TypeScript 中使用 WASM 模块的类型定义
- [ ] 理解开发模式和生产模式的区别
- [ ] 将 WASM 集成到 React/Vue 项目
- [ ] 解决常见的 Vite + WASM 问题

---

## 下一步学习

掌握 Vite 集成后，建议继续学习：

1. **部署配置** - 在生产环境正确部署 WASM 应用
2. **性能优化** - WASM 文件的压缩和加载优化

---

## 快速参考卡

```bash
# ===== 创建项目 =====
npm create vite@latest my-app -- --template vanilla-ts
cd my-app

# ===== 安装插件 =====
npm install vite-plugin-wasm vite-plugin-top-level-await -D
```

```typescript
// ===== vite.config.ts =====
import { defineConfig } from 'vite';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [wasm(), topLevelAwait()],
  build: { target: 'esnext' }
});
```

```bash
# ===== 构建 WASM =====
wasm-pack build --target bundler --out-dir ../frontend/src/wasm/my-module
```

```typescript
// ===== 使用 WASM =====
import init, { myFunction } from './wasm/my-module/my_module';
await init();
console.log(myFunction());
```

---

## 常见错误与解决方案

| 错误信息 | 原因 | 解决方案 |
|----------|------|----------|
| `Failed to parse source` | 缺少 WASM 插件 | 安装 `vite-plugin-wasm` |
| `Top-level await not supported` | 缺少顶层 await 支持 | 安装 `vite-plugin-top-level-await` |
| `WASM file 404` | 路径错误或目标错误 | 使用 `--target bundler` |
| `MIME type incorrect` | 服务器配置问题 | 开发模式用 Vite，生产环境配置服务器 |
| `SharedArrayBuffer unavailable` | 需要特殊 headers | 配置 COOP/COEP headers |

---

**版本：** v1.0
**创建日期：** 2025-01-09
**分类：** 05_工具链与构建集成
