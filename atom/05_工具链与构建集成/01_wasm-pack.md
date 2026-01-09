# wasm-pack

> WebAssembly 学习 - 工具链与构建集成 - 知识点 01

---

## 【30字核心】

**wasm-pack 是 Rust 到 WebAssembly 的官方构建工具，一键完成编译、优化、打包，生成可直接在 JS 中使用的 npm 包。**

---

## 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是用类比或经验推断。

### wasm-pack 的第一性原理 🎯

#### 1. 最基础的定义

**wasm-pack = Rust → WebAssembly 的"翻译官 + 打包员"**

它做两件事：
1. **翻译**：把 Rust 代码编译成 WebAssembly 二进制
2. **打包**：生成 JavaScript 胶水代码和类型定义，让 JS 能直接使用

仅此而已！没有更基础的了。

#### 2. 为什么需要 wasm-pack？

**核心问题：Rust 编译出的 .wasm 文件，JavaScript 不能直接用**

```
Rust 源码 (.rs)
    ↓ rustc 编译
WebAssembly (.wasm)
    ↓ ???
JavaScript 能用的模块
```

这个 `???` 就是问题所在。原生 .wasm 文件：
- 没有 JavaScript 入口
- 没有类型定义
- 没有模块化封装
- 需要手动处理内存、字符串转换

**wasm-pack 的解决方案：**

```
Rust 源码 (.rs)
    ↓ wasm-pack build
生成一个完整的 npm 包：
├── xxx.wasm          # 编译后的 WebAssembly
├── xxx.js            # JavaScript 胶水代码
├── xxx.d.ts          # TypeScript 类型定义
└── package.json      # npm 包配置
```

#### 3. wasm-pack 的三层价值

##### 价值1：零配置编译

不需要手动调用 `rustc`、`wasm-bindgen`、`wasm-opt`，一个命令搞定：

```bash
wasm-pack build
```

相当于：
```bash
# 手动流程（wasm-pack 帮你做的）
cargo build --target wasm32-unknown-unknown --release
wasm-bindgen target/wasm32-unknown-unknown/release/xxx.wasm --out-dir pkg
wasm-opt -O3 pkg/xxx_bg.wasm -o pkg/xxx_bg.wasm
# 生成 package.json...
# 生成类型定义...
```

##### 价值2：多目标支持

同一份 Rust 代码，可以编译成不同环境的包：

| 目标 | 用途 | 模块系统 |
|------|------|----------|
| `web` | 浏览器直接使用 | ES Module |
| `bundler` | Webpack/Vite 等打包工具 | ES Module |
| `nodejs` | Node.js 服务端 | CommonJS |
| `no-modules` | 无模块化环境 | 全局变量 |

```bash
wasm-pack build --target web      # 浏览器
wasm-pack build --target bundler  # 打包工具
wasm-pack build --target nodejs   # Node.js
```

##### 价值3：完整的开发生态

- **测试**：`wasm-pack test` 在浏览器中运行 Rust 测试
- **发布**：`wasm-pack publish` 直接发布到 npm
- **模板**：`wasm-pack new` 创建项目模板

#### 4. 从第一性原理推导工作流

**推理链：**

```
1. 前端需要高性能计算
   ↓
2. WebAssembly 提供接近原生的性能
   ↓
3. Rust 是编写 WASM 的最佳语言
   ↓
4. 但 Rust 编译产物不能直接在 JS 中使用
   ↓
5. 需要工具生成胶水代码和类型定义
   ↓
6. wasm-pack 是官方解决方案
   ↓
7. 学会 wasm-pack = 能把 Rust 能力带到前端
```

#### 5. 一句话总结第一性原理

**wasm-pack 解决的核心问题是"让 Rust 编译的 WebAssembly 能够无缝集成到 JavaScript 生态"，它是连接 Rust 世界和 JavaScript 世界的桥梁。**

---

## 【3个核心概念】

### 核心概念1：构建目标（Build Target）🎯

**wasm-pack 支持四种输出目标，决定了生成的包如何被使用。**

```bash
# 四种目标
wasm-pack build --target web       # 浏览器直接使用
wasm-pack build --target bundler   # Webpack/Vite（默认）
wasm-pack build --target nodejs    # Node.js
wasm-pack build --target no-modules # 无模块化
```

**各目标对比：**

| 目标 | 模块系统 | 初始化方式 | 使用场景 |
|------|----------|-----------|----------|
| `web` | ES Module | `await init()` | 浏览器 `<script type="module">` |
| `bundler` | ES Module | 打包工具处理 | Vite、Webpack、Rollup |
| `nodejs` | CommonJS | `require()` | Node.js 服务端 |
| `no-modules` | 全局变量 | `<script>` 标签 | 传统网页、无构建工具 |

**web 目标示例：**

```rust
// src/lib.rs
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}
```

```bash
wasm-pack build --target web
```

```html
<!-- index.html -->
<script type="module">
  import init, { greet } from './pkg/my_wasm.js';

  async function main() {
    await init();  // 初始化 WASM 模块
    console.log(greet("World"));  // "Hello, World!"
  }
  main();
</script>
```

**bundler 目标示例（用于 Vite/Webpack）：**

```bash
wasm-pack build --target bundler
```

```javascript
// 在 Vite/Webpack 项目中
import init, { greet } from 'my-wasm';

async function main() {
  await init();
  console.log(greet("Vite"));
}
```

**nodejs 目标示例：**

```bash
wasm-pack build --target nodejs
```

```javascript
// Node.js 中使用
const { greet } = require('./pkg/my_wasm.js');
console.log(greet("Node"));  // 不需要 init()
```

**在 WebAssembly 实战中的应用：**

```bash
# 开发时用 web 目标，方便直接在浏览器测试
wasm-pack build --target web --dev

# 集成到前端项目用 bundler 目标
wasm-pack build --target bundler --release

# 服务端渲染用 nodejs 目标
wasm-pack build --target nodejs
```

---

### 核心概念2：输出目录结构（pkg 目录）📦

**wasm-pack 在 `pkg/` 目录生成一个完整的 npm 包。**

```bash
wasm-pack build --target web
```

生成的目录结构：

```
pkg/
├── my_wasm_bg.wasm      # 编译后的 WebAssembly 二进制
├── my_wasm_bg.wasm.d.ts # WASM 文件的类型定义
├── my_wasm.js           # JavaScript 胶水代码（入口）
├── my_wasm.d.ts         # 主模块的 TypeScript 类型定义
├── package.json         # npm 包配置
└── README.md            # 自动生成的文档
```

**各文件作用：**

| 文件 | 作用 | 你需要关注？ |
|------|------|-------------|
| `*_bg.wasm` | WebAssembly 二进制 | 通常不直接操作 |
| `*.js` | JavaScript 入口，处理初始化和导出 | **主要使用** |
| `*.d.ts` | TypeScript 类型定义 | IDE 自动补全 |
| `package.json` | npm 包信息 | 发布到 npm 时需要 |

**JavaScript 入口文件解析：**

```javascript
// pkg/my_wasm.js（简化版）

// 1. 导入 WASM 相关内容
import * as wasm from './my_wasm_bg.wasm';

// 2. 内存和类型处理
let cachedTextDecoder = new TextDecoder('utf-8');
let cachedTextEncoder = new TextEncoder();

// 3. 字符串传递辅助函数
function getStringFromWasm0(ptr, len) {
    return cachedTextDecoder.decode(
        new Uint8Array(wasm.memory.buffer, ptr, len)
    );
}

// 4. 导出的函数封装
export function greet(name) {
    // 把 JS 字符串转成 WASM 能理解的格式
    const ptr = passStringToWasm0(name);
    // 调用 WASM 函数
    const ret = wasm.greet(ptr, name.length);
    // 把结果转回 JS 字符串
    return getStringFromWasm0(ret, wasm.__wbindgen_export_0.value);
}

// 5. 初始化函数
export default async function init(input) {
    const imports = { /* ... */ };
    const { instance, module } = await load(input, imports);
    wasm = instance.exports;
    init.__wbindgen_wasm_module = module;
    return wasm;
}
```

**TypeScript 类型定义示例：**

```typescript
// pkg/my_wasm.d.ts

/**
 * 向某人打招呼
 * @param {string} name - 名字
 * @returns {string} 问候语
 */
export function greet(name: string): string;

/**
 * 初始化 WebAssembly 模块
 */
export default function init(
    input?: RequestInfo | URL | Response | BufferSource | WebAssembly.Module
): Promise<void>;
```

**在 WebAssembly 实战中的应用：**

```javascript
// 直接使用 pkg 目录
import init, { greet } from './pkg/my_wasm.js';

// 或者复制到项目中使用
// cp -r pkg/ src/wasm/
import init, { greet } from '@/wasm/my_wasm.js';
```

---

### 核心概念3：Cargo.toml 配置 ⚙️

**Cargo.toml 是 Rust 项目的配置文件，决定了 wasm-pack 的行为。**

**完整配置示例：**

```toml
# Cargo.toml

[package]
name = "my-wasm"
version = "0.1.0"
authors = ["Your Name <your@email.com>"]
edition = "2021"
description = "A WebAssembly library built with Rust"
repository = "https://github.com/yourname/my-wasm"
license = "MIT"

# ===== 关键配置1：库类型 =====
[lib]
crate-type = ["cdylib", "rlib"]
# cdylib: 生成动态库（WASM 需要）
# rlib:   生成 Rust 库（用于测试）

# ===== 关键配置2：依赖 =====
[dependencies]
wasm-bindgen = "0.2"           # 核心：JS ↔ Rust 绑定
js-sys = "0.3"                 # JS 标准库绑定
web-sys = { version = "0.3", features = ["console", "Window"] }

# 可选：更好的错误处理
console_error_panic_hook = { version = "0.1", optional = true }

# 可选：WASM 专用随机数
getrandom = { version = "0.2", features = ["js"] }

# ===== 关键配置3：特性 =====
[features]
default = ["console_error_panic_hook"]

# ===== 关键配置4：发布优化 =====
[profile.release]
opt-level = "s"     # 优化体积（"s" = size, "z" = 更小）
lto = true          # 链接时优化
codegen-units = 1   # 单线程编译，更好优化

# ===== 关键配置5：包元数据（发布到 npm）=====
[package.metadata.wasm-pack.profile.release]
wasm-opt = ["-O4"]  # wasm-opt 优化级别

[package.metadata.wasm-pack.profile.dev]
wasm-opt = false    # 开发时跳过优化（更快）
```

**配置项详解：**

| 配置 | 作用 | 推荐值 |
|------|------|--------|
| `crate-type = ["cdylib"]` | 生成 WASM 兼容的动态库 | 必须 |
| `opt-level = "s"` | 体积优化 | `"s"` 或 `"z"` |
| `lto = true` | 链接时优化，减小体积 | 开启 |
| `wasm-opt` | wasm-opt 工具优化 | `-O4` 或 `-Os` |

**web-sys features 常用列表：**

```toml
[dependencies.web-sys]
version = "0.3"
features = [
    # DOM 操作
    "Document",
    "Element",
    "HtmlElement",
    "Node",
    "Window",

    # 事件
    "Event",
    "MouseEvent",
    "KeyboardEvent",

    # Canvas
    "HtmlCanvasElement",
    "CanvasRenderingContext2d",
    "WebGlRenderingContext",

    # 网络
    "Request",
    "Response",
    "Headers",

    # 其他
    "console",
    "Performance",
]
```

**在 WebAssembly 实战中的应用：**

```toml
# 图像处理项目配置
[dependencies]
wasm-bindgen = "0.2"
image = "0.24"  # 图像处理库

[profile.release]
opt-level = "s"  # 体积优先
lto = true

# 游戏项目配置
[dependencies]
wasm-bindgen = "0.2"
web-sys = { version = "0.3", features = [
    "HtmlCanvasElement",
    "CanvasRenderingContext2d",
    "Window",
    "Performance",
]}

[profile.release]
opt-level = 3  # 性能优先
lto = true
```

---

### 扩展概念：wasm-pack 命令详解

**常用命令：**

```bash
# ===== 1. 构建 =====
wasm-pack build                      # 默认 release + bundler
wasm-pack build --target web         # web 目标
wasm-pack build --dev                # 开发模式（快速编译）
wasm-pack build --release            # 发布模式（优化）
wasm-pack build --out-dir dist/wasm  # 自定义输出目录
wasm-pack build --scope @myorg       # npm scope

# ===== 2. 测试 =====
wasm-pack test --chrome              # Chrome 中测试
wasm-pack test --firefox             # Firefox 中测试
wasm-pack test --headless            # 无头模式（CI 用）
wasm-pack test --node                # Node.js 中测试

# ===== 3. 发布 =====
wasm-pack publish                    # 发布到 npm
wasm-pack publish --access public    # 公开发布（scope 包需要）

# ===== 4. 其他 =====
wasm-pack new my-project             # 创建新项目
wasm-pack login                      # npm 登录
```

**构建模式对比：**

| 模式 | 命令 | 特点 |
|------|------|------|
| 开发 | `--dev` | 快速编译，无优化，保留调试信息 |
| 发布 | `--release` | 完整优化，体积小，性能好 |
| 性能分析 | `--profiling` | 保留符号，便于性能分析 |

---

## 【最小可用】

掌握以下 **20% 的核心知识**，就能解决 **80% 的 wasm-pack 使用问题**：

### 4.1 项目初始化

```bash
# ===== 方式1：使用模板（推荐）=====
wasm-pack new my-wasm-project
cd my-wasm-project

# ===== 方式2：手动创建 =====
cargo new --lib my-wasm-lib
cd my-wasm-lib
```

**手动创建时的最小 Cargo.toml：**

```toml
[package]
name = "my-wasm-lib"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wasm-bindgen = "0.2"
```

**最小 src/lib.rs：**

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

### 4.2 常用构建命令

```bash
# 开发时：快速编译，用于浏览器
wasm-pack build --target web --dev

# 集成到 Vite/Webpack：
wasm-pack build --target bundler --release

# 自定义输出目录：
wasm-pack build --target web --out-dir ../frontend/src/wasm
```

### 4.3 在项目中使用

**浏览器直接使用（web 目标）：**

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>WASM Demo</title>
</head>
<body>
  <script type="module">
    import init, { add } from './pkg/my_wasm_lib.js';

    async function main() {
      await init();
      console.log('1 + 2 =', add(1, 2));
    }
    main();
  </script>
</body>
</html>
```

**Vite 项目中使用（bundler 目标）：**

```typescript
// src/main.ts
import init, { add } from '../wasm/pkg/my_wasm_lib';

async function main() {
  await init();
  console.log('1 + 2 =', add(1, 2));
}
main();
```

### 4.4 调试与错误处理

**启用 panic 错误输出：**

```toml
# Cargo.toml
[dependencies]
console_error_panic_hook = "0.1"

[features]
default = ["console_error_panic_hook"]
```

```rust
// src/lib.rs
use wasm_bindgen::prelude::*;

#[wasm_bindgen(start)]
pub fn init_panic_hook() {
    #[cfg(feature = "console_error_panic_hook")]
    console_error_panic_hook::set_once();
}
```

**这些知识足以：**
- 创建一个 Rust WASM 项目
- 构建并在浏览器中运行
- 集成到现代前端构建工具
- 调试常见问题

---

## 【1个类比】

### 类比1：wasm-pack = 出国翻译 + 签证代办 🌍

**日常类比（10岁小朋友能懂）：**

想象你（Rust 代码）要去另一个国家（JavaScript 环境）工作：

```
┌─────────────────────────────────────┐
│  你（Rust）想去 JavaScript 国工作   │
│                                     │
│  问题：                             │
│  1. 语言不通（类型系统不同）        │
│  2. 没有签证（模块格式不兼容）      │
│  3. 没有介绍信（缺少类型定义）      │
└─────────────────────────────────────┘
```

**wasm-pack 就是你的"出国服务代理"：**

| 服务 | wasm-pack 做的事 |
|------|-----------------|
| 翻译 | 把 Rust 代码翻译成 WASM |
| 签证代办 | 生成正确格式的 JS 入口文件 |
| 写介绍信 | 生成 TypeScript 类型定义 |
| 行李打包 | 把所有文件组织成 npm 包 |

```bash
# 一键"出国"
wasm-pack build --target web
# 输出完整的"出国套餐"：
# - 翻译好的身份证（.wasm）
# - 签证（.js）
# - 介绍信（.d.ts）
# - 行李清单（package.json）
```

---

### 类比2：wasm-pack vs cargo build = 半成品 vs 成品 🏭

**日常类比：**

| 概念 | 工厂类比 |
|------|---------|
| `cargo build` | 生产零件（半成品 .wasm） |
| `wasm-pack build` | 生产成品（可用的 npm 包） |
| `--target web` | 出口欧洲（适配浏览器） |
| `--target nodejs` | 出口亚洲（适配 Node.js） |

```bash
# cargo build：只生产零件
cargo build --target wasm32-unknown-unknown --release
# 产出：target/.../my_lib.wasm（裸 WASM，不能直接用）

# wasm-pack build：生产成品
wasm-pack build --target web
# 产出：pkg/（完整的、可用的 npm 包）
```

---

### 类比3：前端类比 - npm publish 流程 📦

**前端开发者熟悉的概念：**

| wasm-pack 流程 | npm 包发布流程 |
|----------------|---------------|
| Rust 源码 | JavaScript 源码 |
| wasm-pack build | npm run build |
| pkg/ 目录 | dist/ 目录 |
| wasm-pack publish | npm publish |
| --target web | umd/esm 格式选择 |

**代码对比：**

```bash
# JavaScript 包发布流程
npm init
npm install
npm run build        # 编译 TypeScript、打包
npm publish          # 发布到 npm

# Rust WASM 包发布流程
cargo new --lib my-wasm
wasm-pack build      # 编译 Rust、生成 JS 胶水代码
wasm-pack publish    # 发布到 npm
```

**package.json 自动生成：**

```json
// wasm-pack 自动生成的 pkg/package.json
{
  "name": "my-wasm",
  "version": "0.1.0",
  "files": ["my_wasm_bg.wasm", "my_wasm.js", "my_wasm.d.ts"],
  "module": "my_wasm.js",
  "types": "my_wasm.d.ts",
  "sideEffects": false
}
```

---

### 类比4：四种目标 = 四种交通工具 🚗

**日常类比：**

| 目标 | 交通工具 | 适用场景 |
|------|---------|----------|
| `web` | 自驾车 | 浏览器直接用，自己掌控初始化 |
| `bundler` | 公共汽车 | 打包工具统一调度 |
| `nodejs` | 火车 | 服务端轨道，CommonJS 规范 |
| `no-modules` | 步行 | 最基础，无模块化依赖 |

---

### 类比总结表

| 概念 | 日常类比 | 前端类比 | 作用 |
|------|----------|----------|------|
| wasm-pack | 出国服务代理 | npm 工具链 | 完整的构建发布流程 |
| --target | 出口目的地 | 模块格式选择 | 适配不同运行环境 |
| pkg/ 目录 | 出国行李箱 | dist/ 目录 | 可分发的产物 |
| .wasm 文件 | 身份证（护照） | 编译后的 JS | 核心代码 |
| .js 胶水代码 | 翻译+签证 | 入口文件 | 连接 JS 和 WASM |
| .d.ts 类型 | 介绍信 | 类型定义 | IDE 支持 |

---

## 【反直觉点】

### 误区1：wasm-pack build 直接编译 Rust ❌

**错误观点：**
> "wasm-pack build 就是 cargo build 的 WASM 版本"

**为什么错？**

wasm-pack build 不只是编译，它是一个**多步骤的流水线**：

```
wasm-pack build 实际执行：
  ↓
1. cargo build --target wasm32-unknown-unknown
   （编译 Rust → WASM）
  ↓
2. wasm-bindgen xxx.wasm --out-dir pkg
   （生成 JS 胶水代码和类型定义）
  ↓
3. wasm-opt -O xxx_bg.wasm（可选）
   （优化 WASM 体积）
  ↓
4. 生成 package.json 等元数据
```

**为什么人们容易这样错？**

名字里有 "build"，很容易类比成 `cargo build`。但 wasm-pack 是**更高级的抽象**，封装了整个工具链。

**正确理解：**

```bash
# 如果你手动做 wasm-pack 的工作：
cargo build --target wasm32-unknown-unknown --release
wasm-bindgen target/wasm32-unknown-unknown/release/my_lib.wasm \
    --out-dir pkg --target web
wasm-opt -O3 pkg/my_lib_bg.wasm -o pkg/my_lib_bg.wasm

# wasm-pack 一键搞定：
wasm-pack build --target web --release
```

---

### 误区2：--target web 是唯一正确选择 ❌

**错误观点：**
> "浏览器项目就应该用 --target web"

**为什么错？**

`--target web` 和 `--target bundler` 都可以在浏览器中使用，但：

| 场景 | 推荐目标 | 原因 |
|------|---------|------|
| 纯静态页面 | web | 直接用，无需构建工具 |
| Vite/Webpack 项目 | bundler | 打包工具能更好地处理依赖和优化 |
| 需要 Tree Shaking | bundler | web 目标不支持 |

**为什么人们容易这样错？**

"web" 这个词太直观了，浏览器 = web，所以就选 web。但现代前端开发几乎都用构建工具，bundler 才是主流选择。

**正确理解：**

```bash
# 场景1：无构建工具的静态页面
wasm-pack build --target web
# 生成的 JS 包含初始化逻辑，可直接用

# 场景2：Vite 项目（推荐）
wasm-pack build --target bundler
# 生成的 JS 更简洁，交给 Vite 处理
```

---

### 误区3：wasm-pack 只能用 wasm-bindgen ❌

**错误观点：**
> "不用 wasm-bindgen 就不能用 wasm-pack"

**为什么错？**

wasm-pack 确实深度集成 wasm-bindgen，但：

1. 你可以写纯 WASM 接口（只用数字类型）
2. 你可以用其他工具处理 wasm-pack 的输出
3. wasm-bindgen 是默认选择，但不是唯一选择

**为什么人们容易这样错？**

所有 wasm-pack 教程都用 wasm-bindgen，给人一种"必须搭配"的印象。

**正确理解：**

```rust
// 纯 WASM 接口（不用 wasm-bindgen 的类型转换）
#[no_mangle]
pub extern "C" fn add(a: i32, b: i32) -> i32 {
    a + b
}

// 但如果你需要：
// - 字符串参数
// - 复杂类型
// - JS 对象交互
// 那就必须用 wasm-bindgen
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}
```

---

## 【实战代码】

### 示例1：从零创建 WASM 项目

**步骤1：创建项目**

```bash
# 创建 Rust 库项目
cargo new --lib my-wasm-calculator
cd my-wasm-calculator
```

**步骤2：配置 Cargo.toml**

```toml
# Cargo.toml
[package]
name = "my-wasm-calculator"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib", "rlib"]

[dependencies]
wasm-bindgen = "0.2"

# 开发时的错误提示
console_error_panic_hook = { version = "0.1", optional = true }

[features]
default = ["console_error_panic_hook"]

[profile.release]
opt-level = "s"
lto = true
```

**步骤3：编写 Rust 代码**

```rust
// src/lib.rs
use wasm_bindgen::prelude::*;

// ===== 1. 初始化 panic hook =====
#[wasm_bindgen(start)]
pub fn init() {
    #[cfg(feature = "console_error_panic_hook")]
    console_error_panic_hook::set_once();
}

// ===== 2. 基础运算 =====
#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[wasm_bindgen]
pub fn subtract(a: i32, b: i32) -> i32 {
    a - b
}

#[wasm_bindgen]
pub fn multiply(a: i32, b: i32) -> i32 {
    a * b
}

#[wasm_bindgen]
pub fn divide(a: i32, b: i32) -> Result<i32, JsValue> {
    if b == 0 {
        Err(JsValue::from_str("除数不能为零"))
    } else {
        Ok(a / b)
    }
}

// ===== 3. 高级计算 =====
#[wasm_bindgen]
pub fn factorial(n: u32) -> u64 {
    if n <= 1 {
        1
    } else {
        (2..=n as u64).product()
    }
}

#[wasm_bindgen]
pub fn fibonacci(n: u32) -> u64 {
    if n <= 1 {
        return n as u64;
    }
    let mut prev = 0u64;
    let mut curr = 1u64;
    for _ in 2..=n {
        let next = prev + curr;
        prev = curr;
        curr = next;
    }
    curr
}

// ===== 4. 数组处理 =====
#[wasm_bindgen]
pub fn sum_array(arr: &[i32]) -> i32 {
    arr.iter().sum()
}

#[wasm_bindgen]
pub fn average(arr: &[f64]) -> f64 {
    if arr.is_empty() {
        return 0.0;
    }
    arr.iter().sum::<f64>() / arr.len() as f64
}
```

**步骤4：构建**

```bash
# 安装 wasm-pack（如果还没有）
cargo install wasm-pack

# 构建（web 目标）
wasm-pack build --target web --release
```

**步骤5：在浏览器中使用**

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="UTF-8">
    <title>WASM Calculator</title>
    <style>
        body { font-family: Arial; padding: 20px; }
        .result { background: #f0f0f0; padding: 10px; margin: 10px 0; }
    </style>
</head>
<body>
    <h1>WebAssembly 计算器</h1>
    <div id="results"></div>

    <script type="module">
        import init, {
            add, subtract, multiply, divide,
            factorial, fibonacci,
            sum_array, average
        } from './pkg/my_wasm_calculator.js';

        async function main() {
            // 初始化 WASM 模块
            await init();
            console.log('WASM 模块已加载！');

            const results = document.getElementById('results');

            // ===== 基础运算 =====
            results.innerHTML = `
                <div class="result">
                    <h3>基础运算</h3>
                    <p>10 + 5 = ${add(10, 5)}</p>
                    <p>10 - 5 = ${subtract(10, 5)}</p>
                    <p>10 × 5 = ${multiply(10, 5)}</p>
                    <p>10 ÷ 5 = ${divide(10, 5)}</p>
                </div>
            `;

            // ===== 高级计算 =====
            results.innerHTML += `
                <div class="result">
                    <h3>高级计算</h3>
                    <p>10! = ${factorial(10)}</p>
                    <p>fibonacci(20) = ${fibonacci(20)}</p>
                </div>
            `;

            // ===== 数组处理 =====
            const arr = new Int32Array([1, 2, 3, 4, 5]);
            const floatArr = new Float64Array([1.5, 2.5, 3.5, 4.5]);

            results.innerHTML += `
                <div class="result">
                    <h3>数组处理</h3>
                    <p>sum([1,2,3,4,5]) = ${sum_array(arr)}</p>
                    <p>average([1.5,2.5,3.5,4.5]) = ${average(floatArr)}</p>
                </div>
            `;

            // ===== 错误处理 =====
            try {
                divide(10, 0);
            } catch (e) {
                results.innerHTML += `
                    <div class="result">
                        <h3>错误处理</h3>
                        <p>10 ÷ 0 抛出错误: ${e}</p>
                    </div>
                `;
            }
        }

        main();
    </script>
</body>
</html>
```

**步骤6：运行**

```bash
# 启动本地服务器（需要支持 WASM MIME 类型）
npx serve .
# 或
python3 -m http.server 8000
```

**运行输出：**

```
基础运算
10 + 5 = 15
10 - 5 = 5
10 × 5 = 50
10 ÷ 5 = 2

高级计算
10! = 3628800
fibonacci(20) = 6765

数组处理
sum([1,2,3,4,5]) = 15
average([1.5,2.5,3.5,4.5]) = 3

错误处理
10 ÷ 0 抛出错误: 除数不能为零
```

---

### 示例2：图像处理 WASM 模块

**Cargo.toml：**

```toml
[package]
name = "image-processor"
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

**src/lib.rs：**

```rust
use wasm_bindgen::prelude::*;

// ===== 1. 灰度化 =====
#[wasm_bindgen]
pub fn grayscale(data: &mut [u8]) {
    // RGBA 数据，每4字节一个像素
    for chunk in data.chunks_exact_mut(4) {
        let r = chunk[0] as f32;
        let g = chunk[1] as f32;
        let b = chunk[2] as f32;
        // 标准灰度公式
        let gray = (0.299 * r + 0.587 * g + 0.114 * b) as u8;
        chunk[0] = gray;
        chunk[1] = gray;
        chunk[2] = gray;
        // alpha 不变
    }
}

// ===== 2. 反转颜色 =====
#[wasm_bindgen]
pub fn invert(data: &mut [u8]) {
    for chunk in data.chunks_exact_mut(4) {
        chunk[0] = 255 - chunk[0];  // R
        chunk[1] = 255 - chunk[1];  // G
        chunk[2] = 255 - chunk[2];  // B
        // alpha 不变
    }
}

// ===== 3. 调整亮度 =====
#[wasm_bindgen]
pub fn brightness(data: &mut [u8], factor: f32) {
    for chunk in data.chunks_exact_mut(4) {
        chunk[0] = ((chunk[0] as f32 * factor).min(255.0)) as u8;
        chunk[1] = ((chunk[1] as f32 * factor).min(255.0)) as u8;
        chunk[2] = ((chunk[2] as f32 * factor).min(255.0)) as u8;
    }
}

// ===== 4. 对比度调整 =====
#[wasm_bindgen]
pub fn contrast(data: &mut [u8], factor: f32) {
    let factor = (259.0 * (factor + 255.0)) / (255.0 * (259.0 - factor));
    for chunk in data.chunks_exact_mut(4) {
        chunk[0] = (factor * (chunk[0] as f32 - 128.0) + 128.0).clamp(0.0, 255.0) as u8;
        chunk[1] = (factor * (chunk[1] as f32 - 128.0) + 128.0).clamp(0.0, 255.0) as u8;
        chunk[2] = (factor * (chunk[2] as f32 - 128.0) + 128.0).clamp(0.0, 255.0) as u8;
    }
}

// ===== 5. 高斯模糊（简化版 3x3）=====
#[wasm_bindgen]
pub fn blur(data: &[u8], width: u32, height: u32) -> Vec<u8> {
    let mut output = data.to_vec();
    let w = width as usize;
    let h = height as usize;

    // 3x3 高斯核
    let kernel: [[f32; 3]; 3] = [
        [1.0/16.0, 2.0/16.0, 1.0/16.0],
        [2.0/16.0, 4.0/16.0, 2.0/16.0],
        [1.0/16.0, 2.0/16.0, 1.0/16.0],
    ];

    for y in 1..h-1 {
        for x in 1..w-1 {
            let mut r = 0.0f32;
            let mut g = 0.0f32;
            let mut b = 0.0f32;

            for ky in 0..3 {
                for kx in 0..3 {
                    let px = x + kx - 1;
                    let py = y + ky - 1;
                    let idx = (py * w + px) * 4;
                    let weight = kernel[ky][kx];
                    r += data[idx] as f32 * weight;
                    g += data[idx + 1] as f32 * weight;
                    b += data[idx + 2] as f32 * weight;
                }
            }

            let idx = (y * w + x) * 4;
            output[idx] = r as u8;
            output[idx + 1] = g as u8;
            output[idx + 2] = b as u8;
        }
    }

    output
}
```

**JavaScript 调用代码：**

```html
<!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="UTF-8">
    <title>WASM 图像处理</title>
    <style>
        canvas { border: 1px solid #ccc; margin: 10px; }
        button { margin: 5px; padding: 10px 20px; }
    </style>
</head>
<body>
    <h1>WebAssembly 图像处理</h1>
    <input type="file" id="fileInput" accept="image/*">
    <br>
    <button onclick="applyGrayscale()">灰度化</button>
    <button onclick="applyInvert()">反转颜色</button>
    <button onclick="applyBrightness(1.5)">增加亮度</button>
    <button onclick="applyContrast(50)">增加对比度</button>
    <button onclick="applyBlur()">模糊</button>
    <button onclick="resetImage()">重置</button>
    <br>
    <canvas id="canvas"></canvas>

    <script type="module">
        import init, { grayscale, invert, brightness, contrast, blur }
            from './pkg/image_processor.js';

        let wasmReady = false;
        let originalImageData = null;
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');

        // 初始化 WASM
        init().then(() => {
            wasmReady = true;
            console.log('WASM 图像处理模块已加载');
        });

        // 加载图片
        document.getElementById('fileInput').addEventListener('change', (e) => {
            const file = e.target.files[0];
            const img = new Image();
            img.onload = () => {
                canvas.width = img.width;
                canvas.height = img.height;
                ctx.drawImage(img, 0, 0);
                originalImageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
            };
            img.src = URL.createObjectURL(file);
        });

        // 导出函数到全局（供按钮调用）
        window.applyGrayscale = () => {
            if (!wasmReady || !originalImageData) return;
            const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
            grayscale(imageData.data);  // 原地修改
            ctx.putImageData(imageData, 0, 0);
            console.log('灰度化完成');
        };

        window.applyInvert = () => {
            if (!wasmReady || !originalImageData) return;
            const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
            invert(imageData.data);
            ctx.putImageData(imageData, 0, 0);
            console.log('反转完成');
        };

        window.applyBrightness = (factor) => {
            if (!wasmReady || !originalImageData) return;
            const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
            brightness(imageData.data, factor);
            ctx.putImageData(imageData, 0, 0);
            console.log('亮度调整完成');
        };

        window.applyContrast = (factor) => {
            if (!wasmReady || !originalImageData) return;
            const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
            contrast(imageData.data, factor);
            ctx.putImageData(imageData, 0, 0);
            console.log('对比度调整完成');
        };

        window.applyBlur = () => {
            if (!wasmReady || !originalImageData) return;
            const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
            const blurred = blur(imageData.data, canvas.width, canvas.height);
            const newImageData = new ImageData(
                new Uint8ClampedArray(blurred),
                canvas.width,
                canvas.height
            );
            ctx.putImageData(newImageData, 0, 0);
            console.log('模糊完成');
        };

        window.resetImage = () => {
            if (originalImageData) {
                ctx.putImageData(originalImageData, 0, 0);
                console.log('重置完成');
            }
        };
    </script>
</body>
</html>
```

---

### 示例3：不同构建目标对比

```bash
# ===== 1. web 目标 =====
wasm-pack build --target web --release

# 生成的 JS 入口：
# - 包含 init() 函数
# - 使用 ES Module
# - 适合 <script type="module">
```

```javascript
// web 目标使用方式
import init, { add } from './pkg/my_wasm.js';
await init();  // 必须调用
console.log(add(1, 2));
```

```bash
# ===== 2. bundler 目标 =====
wasm-pack build --target bundler --release

# 生成的 JS 入口：
# - 同样需要 init()
# - 但 WASM 文件会被打包工具处理
# - 适合 Vite、Webpack
```

```javascript
// bundler 目标使用方式（在 Vite 项目中）
import init, { add } from 'my-wasm';
await init();
console.log(add(1, 2));
```

```bash
# ===== 3. nodejs 目标 =====
wasm-pack build --target nodejs --release

# 生成的 JS 入口：
# - 使用 CommonJS
# - 不需要 init()
# - 同步加载
```

```javascript
// nodejs 目标使用方式
const { add } = require('./pkg/my_wasm.js');
console.log(add(1, 2));  // 直接使用，无需 init
```

---

## 【面试必问】

### 问题1："什么是 wasm-pack？它解决了什么问题？"

**普通回答（❌ 不出彩）：**
> "wasm-pack 是用来构建 Rust WebAssembly 项目的工具，可以把 Rust 编译成 WASM。"

**出彩回答（✅ 推荐）：**

> **wasm-pack 是 Rust WebAssembly 的官方构建工具，它解决了"Rust 产物无法直接在 JS 中使用"的问题。我从三个层面来解释：**
>
> **1. 核心功能：**
> wasm-pack 不只是编译器，它是一个完整的工具链：
> - 编译 Rust → WASM（调用 cargo build）
> - 生成 JS 胶水代码（调用 wasm-bindgen）
> - 优化 WASM 体积（调用 wasm-opt）
> - 生成 TypeScript 类型定义
> - 打包成 npm 包
>
> **2. 四种构建目标：**
>
> | 目标 | 场景 | 模块系统 |
> |------|------|----------|
> | web | 浏览器直接用 | ES Module |
> | bundler | Vite/Webpack | ES Module |
> | nodejs | Node.js | CommonJS |
> | no-modules | 无模块化 | 全局变量 |
>
> **3. 实际价值：**
> 在我的项目中，使用 wasm-pack 将图像处理算法从 Rust 移植到前端，性能提升了 10 倍，而且开发体验和普通 npm 包一样。
>
> 一句话总结：wasm-pack 是 Rust 生态和 JavaScript 生态之间的桥梁。

**为什么这个回答出彩？**
1. ✅ 说清了"不只是编译器"的本质
2. ✅ 列举了四种目标，展示完整知识
3. ✅ 有实际项目经验佐证
4. ✅ 最后有精炼总结

---

### 问题2："wasm-pack build 的 --target web 和 --target bundler 有什么区别？"

**普通回答（❌ 不出彩）：**
> "web 是给浏览器用的，bundler 是给打包工具用的。"

**出彩回答（✅ 推荐）：**

> **两者都能在浏览器中运行，但适用场景和加载方式不同：**
>
> **1. --target web：**
> - 生成独立的 ES Module，包含完整的 WASM 加载逻辑
> - 使用 `fetch()` 加载 `.wasm` 文件
> - 适合：无构建工具的静态页面、快速原型
>
> ```javascript
> // web 目标的使用方式
> import init, { greet } from './pkg/my_wasm.js';
> await init('./pkg/my_wasm_bg.wasm');  // 可指定 WASM 路径
> ```
>
> **2. --target bundler：**
> - 生成的代码依赖打包工具处理 WASM 文件
> - Vite/Webpack 会将 WASM 内联或单独处理
> - 支持 Tree Shaking、Code Splitting
> - 适合：现代前端项目
>
> ```javascript
> // bundler 目标的使用方式（Vite）
> import init, { greet } from 'my-wasm';
> await init();  // 打包工具处理 WASM 路径
> ```
>
> **3. 我的选择建议：**
> - 95% 的项目用 `bundler`，因为现代前端都有构建工具
> - 只有做 Demo 或简单页面时才用 `web`
>
> **核心区别：** bundler 把 WASM 文件的处理权交给打包工具，web 自己处理一切。

**为什么这个回答出彩？**
1. ✅ 指出"都能在浏览器运行"的共同点
2. ✅ 有代码示例对比
3. ✅ 给出了实际选择建议
4. ✅ 最后一句话点明核心区别

---

## 【化骨绵掌】

将 wasm-pack 拆成 **10 个 2 分钟知识卡片**：

---

### 卡片1：wasm-pack 是什么 🎯

**一句话：** wasm-pack 是 Rust → WebAssembly 的官方一站式构建工具。

**核心功能：**
- 编译 Rust 代码到 WASM
- 生成 JavaScript 胶水代码
- 生成 TypeScript 类型定义
- 打包成 npm 包

**安装：**
```bash
cargo install wasm-pack
# 或
curl https://rustwasm.github.io/wasm-pack/installer/init.sh -sSf | sh
```

**WebAssembly 应用：** 这是开发 Rust WASM 的第一步，必须先掌握。

---

### 卡片2：最小项目配置 📦

**一句话：** 两个文件就能创建 WASM 项目。

**Cargo.toml：**
```toml
[package]
name = "my-wasm"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wasm-bindgen = "0.2"
```

**src/lib.rs：**
```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

**关键点：** `crate-type = ["cdylib"]` 是必须的，告诉编译器生成动态库。

---

### 卡片3：四种构建目标 🎯

**一句话：** 不同目标适配不同运行环境。

| 目标 | 命令 | 适用场景 |
|------|------|----------|
| web | `--target web` | 浏览器直接用 |
| bundler | `--target bundler` | Vite/Webpack |
| nodejs | `--target nodejs` | Node.js |
| no-modules | `--target no-modules` | 无模块化 |

**选择建议：**
- 现代前端项目 → `bundler`
- 快速 Demo → `web`
- 服务端 → `nodejs`

---

### 卡片4：构建命令详解 🔧

**一句话：** 掌握这几个命令就够用了。

```bash
# 开发模式（快速编译，不优化）
wasm-pack build --dev

# 发布模式（完整优化）
wasm-pack build --release

# 指定目标
wasm-pack build --target web

# 自定义输出目录
wasm-pack build --out-dir dist/wasm

# 组合使用
wasm-pack build --target web --release --out-dir dist
```

**开发建议：** 开发时用 `--dev`，部署时用 `--release`。

---

### 卡片5：pkg 目录结构 📁

**一句话：** 理解输出文件，才能正确使用。

```
pkg/
├── my_wasm_bg.wasm      # WASM 二进制
├── my_wasm.js           # JS 入口（主要使用）
├── my_wasm.d.ts         # TypeScript 类型
├── package.json         # npm 配置
└── README.md            # 文档
```

**使用方式：**
```javascript
// 从 .js 入口导入
import init, { add } from './pkg/my_wasm.js';
await init();
console.log(add(1, 2));
```

---

### 卡片6：Cargo.toml 优化配置 ⚙️

**一句话：** 正确配置能显著减小 WASM 体积。

```toml
[profile.release]
opt-level = "s"     # 体积优化
lto = true          # 链接时优化
codegen-units = 1   # 单线程编译

[package.metadata.wasm-pack.profile.release]
wasm-opt = ["-O4"]  # wasm-opt 优化
```

**效果：** 这些配置可以减少 30-50% 的体积。

---

### 卡片7：错误处理与调试 🐛

**一句话：** 启用 panic hook 让错误信息更友好。

**配置：**
```toml
[dependencies]
console_error_panic_hook = "0.1"
```

**代码：**
```rust
#[wasm_bindgen(start)]
pub fn init() {
    console_error_panic_hook::set_once();
}
```

**效果：** panic 时在控制台显示完整的 Rust 错误栈，而不是 "RuntimeError: unreachable"。

---

### 卡片8：测试 WASM 代码 🧪

**一句话：** wasm-pack 支持在浏览器中运行 Rust 测试。

```bash
# Chrome 中测试
wasm-pack test --chrome

# Firefox 中测试
wasm-pack test --firefox

# 无头模式（CI 用）
wasm-pack test --headless --chrome
```

**测试代码：**
```rust
#[cfg(test)]
mod tests {
    use super::*;
    use wasm_bindgen_test::*;

    #[wasm_bindgen_test]
    fn test_add() {
        assert_eq!(add(2, 3), 5);
    }
}
```

---

### 卡片9：发布到 npm 📤

**一句话：** wasm-pack 可以直接发布到 npm。

```bash
# 登录 npm
wasm-pack login

# 构建并发布
wasm-pack build --release
wasm-pack publish

# 发布 scope 包
wasm-pack build --scope @myorg
wasm-pack publish --access public
```

**package.json 会自动生成：**
```json
{
  "name": "my-wasm",
  "module": "my_wasm.js",
  "types": "my_wasm.d.ts"
}
```

---

### 卡片10：常见问题速查 ❓

**问题1：编译错误 "can't find crate"**
```bash
# 解决：添加 wasm32 目标
rustup target add wasm32-unknown-unknown
```

**问题2：WASM 文件太大**
```toml
# 解决：优化配置
[profile.release]
opt-level = "z"
lto = true
```

**问题3：浏览器 MIME 类型错误**
```
# 解决：服务器配置 WASM MIME 类型
# application/wasm
```

**问题4：Node.js 中使用报错**
```bash
# 解决：使用 nodejs 目标
wasm-pack build --target nodejs
```

---

## 【一句话总结】

**wasm-pack 是 Rust WebAssembly 的官方构建工具，它将"Rust 编译 → JS 胶水代码生成 → 类型定义 → npm 打包"整合为一个命令，是连接 Rust 生态与 JavaScript 生态的桥梁，让前端开发者能像使用普通 npm 包一样使用 Rust 编写的高性能模块。**

---

## 学习检查清单

完成本知识点学习后，你应该能够：

- [ ] 安装和使用 wasm-pack
- [ ] 理解四种构建目标的区别
- [ ] 配置 Cargo.toml 优化 WASM 体积
- [ ] 理解 pkg 目录的文件结构
- [ ] 在浏览器中加载和使用 WASM 模块
- [ ] 启用 panic hook 进行调试
- [ ] 使用 wasm-pack test 测试代码
- [ ] 发布 WASM 包到 npm

---

## 下一步学习

掌握 wasm-pack 后，建议继续学习：

1. **Vite 集成** - 将 WASM 集成到现代前端项目
2. **部署配置** - 在生产环境正确部署 WASM 应用

---

## 快速参考卡

```bash
# ===== 安装 =====
cargo install wasm-pack

# ===== 构建 =====
wasm-pack build                      # 默认 bundler + release
wasm-pack build --target web         # 浏览器直接用
wasm-pack build --target bundler     # Vite/Webpack
wasm-pack build --target nodejs      # Node.js
wasm-pack build --dev                # 开发模式
wasm-pack build --out-dir dist       # 自定义输出

# ===== 测试 =====
wasm-pack test --chrome
wasm-pack test --headless --chrome

# ===== 发布 =====
wasm-pack login
wasm-pack publish
```

```toml
# ===== 最小 Cargo.toml =====
[lib]
crate-type = ["cdylib"]

[dependencies]
wasm-bindgen = "0.2"

[profile.release]
opt-level = "s"
lto = true
```

```rust
// ===== 最小 lib.rs =====
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn hello() -> String {
    "Hello, WASM!".to_string()
}
```

```javascript
// ===== 最小使用方式 =====
import init, { hello } from './pkg/my_wasm.js';
await init();
console.log(hello());
```

---

## 常见错误与解决方案

| 错误信息 | 原因 | 解决方案 |
|----------|------|----------|
| `error: could not find crate` | 缺少 wasm32 目标 | `rustup target add wasm32-unknown-unknown` |
| `MIME type not supported` | 服务器未配置 WASM 类型 | 配置 `application/wasm` |
| `init is not a function` | 使用了 nodejs 目标 | 改用 `--target web` 或 `--target bundler` |
| `RuntimeError: unreachable` | Rust panic | 启用 `console_error_panic_hook` |
| `wasm-opt not found` | 未安装 binaryen | `brew install binaryen` 或下载 binaryen |

---

**版本：** v1.0
**创建日期：** 2025-01-09
**分类：** 05_工具链与构建集成
