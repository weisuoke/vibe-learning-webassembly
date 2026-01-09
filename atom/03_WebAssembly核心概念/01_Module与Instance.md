# Module 与 Instance

> WebAssembly 学习 - WebAssembly 核心概念 - 知识点 01

---

## 【30字核心】

**Module 是 WebAssembly 的编译产物（.wasm 二进制），Instance 是 Module 的运行时实例，一个 Module 可创建多个独立 Instance。**

---

## 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是用类比或经验推断。

### Module 与 Instance 的第一性原理

#### 1. 最基础的定义

**Module = 编译后的程序代码**

WebAssembly Module 是一个二进制文件（.wasm），包含了所有的代码和元数据，但**还没有运行**。

**Instance = 运行中的程序**

Instance 是 Module 被"激活"后的状态，有自己的内存、全局变量等运行时状态。

仅此而已！没有更基础的了。

#### 2. 为什么需要 Module 和 Instance 分离？

**核心问题：如何让同一份代码在不同环境中运行？**

想象一个场景：
- 你有一个图像处理的 WASM 代码
- 需要在多个 Web Worker 中并行处理不同图片
- 每个 Worker 需要独立的内存空间

如果 Module 和 Instance 是一体的，每个 Worker 都要重新编译代码。分离后：
- 编译一次 Module（耗时操作）
- 创建多个 Instance（快速操作）
- 每个 Instance 有独立的运行时状态

#### 3. Module 与 Instance 的三层价值

##### 价值1：编译一次，多次使用

```javascript
// 编译 Module（慢，但只做一次）
const module = await WebAssembly.compileStreaming(fetch('app.wasm'));

// 创建多个 Instance（快）
const instance1 = await WebAssembly.instantiate(module, imports1);
const instance2 = await WebAssembly.instantiate(module, imports2);
const instance3 = await WebAssembly.instantiate(module, imports3);
```

##### 价值2：状态隔离

每个 Instance 有独立的：
- 线性内存（Memory）
- 全局变量（Global）
- 表（Table）

```javascript
// instance1 的操作不影响 instance2
instance1.exports.set_value(100);
console.log(instance2.exports.get_value()); // 还是初始值
```

##### 价值3：可移植性

Module 是纯粹的代码，不依赖特定的��行环境。同一个 .wasm 文件可以：
- 在浏览器中运行
- 在 Node.js 中运行
- 在 Deno 中运行
- 在边缘计算（Cloudflare Workers）中运行

#### 4. 从第一性原理推导实际应用

**推理链：**

```
1. 前端需要高性能计算（图像处理、加密等）
   ↓
2. 这些计算通常可以并行（多个 Worker）
   ↓
3. 每个 Worker 需要独立的运行环境
   ↓
4. 但不想每个 Worker 都重新编译代码
   ↓
5. 所以分离 Module（编译产物）和 Instance（运行环境）
   ↓
6. 主线程编译 Module，传给各 Worker
   ↓
7. 各 Worker 独立创建 Instance
```

#### 5. 一句话总结第一性原理

**Module 是"程序的蓝图"，Instance 是"蓝图的实现"，分离设计让 WASM 具备了高效复用和状态隔离的能力，这正是前端多 Worker 并行计算的理想架构。**

---

## 【3个核心概念】

### 核心概念1：WebAssembly.Module 🧊

**Module 是 WebAssembly 代码的编译表示，是一个无状态、可共享的对象。**

```javascript
// ===== 1. 创建 Module 的三种方式 =====

// 方式1：从 ArrayBuffer 同步编译（小文件）
const bytes = new Uint8Array([0, 97, 115, 109, ...]); // .wasm 二进制
const module1 = new WebAssembly.Module(bytes);

// 方式2：从 ArrayBuffer 异步编译（推荐）
const response = await fetch('app.wasm');
const buffer = await response.arrayBuffer();
const module2 = await WebAssembly.compile(buffer);

// 方式3：流式编译（最推荐，边下载边编译）
const module3 = await WebAssembly.compileStreaming(fetch('app.wasm'));
```

**Module 的关键特性：**

| 特性 | 说明 |
|------|------|
| **无状态** | 只包含代码和元数据，没有运行时数据 |
| **可共享** | 可以在 Worker 之间传递（postMessage） |
| **可缓存** | 可以存储在 IndexedDB 中复用 |
| **不可变** | 一旦创建，内容不会改变 |

**Module 包含什么：**

```
┌─────────────────────────────────────────┐
│           WebAssembly Module            │
├─────────────────────────────────────────┤
│  📄 类型区（Type Section）              │
│     - 函数签名定义                       │
├─────────────────────────────────────────┤
│  📥 导入区（Import Section）            │
│     - 需要从 JS 导入的函数/内存          │
├─────────────────────────────────────────┤
│  📤 导出区（Export Section）            │
│     - 暴露给 JS 的函数/内存              │
├─────────────────────────────────────────┤
│  💻 代码区（Code Section）              │
│     - 实际的 WASM 指令                   │
├─────────────────────────────────────────┤
│  📊 数据区（Data Section）              │
│     - 初始化数据                         │
└─────────────────────────────────────────┘
```

**在 WebAssembly 实战中的应用：**

```javascript
// 场景：在多个 Worker 中复用同一个 Module
const module = await WebAssembly.compileStreaming(fetch('image-processor.wasm'));

// 主线程创建 Worker 并传递 Module
const worker1 = new Worker('worker.js');
const worker2 = new Worker('worker.js');

worker1.postMessage({ type: 'init', module });
worker2.postMessage({ type: 'init', module });

// worker.js
self.onmessage = async (e) => {
    if (e.data.type === 'init') {
        // 每个 Worker 创建自己的 Instance
        const instance = await WebAssembly.instantiate(e.data.module, imports);
        self.wasmInstance = instance;
    }
};
```

---

### 核心概念2：WebAssembly.Instance 🏃

**Instance 是 Module 的运行时实例，拥有自己的内存和状态。**

```javascript
// ===== 1. 创建 Instance =====

// 准备 importObject（提供给 WASM 的外部功能）
const importObject = {
    env: {
        log: (value) => console.log('WASM says:', value),
        memory: new WebAssembly.Memory({ initial: 1 })
    }
};

// 方式1：从 Module 创建（推荐）
const module = await WebAssembly.compileStreaming(fetch('app.wasm'));
const instance = await WebAssembly.instantiate(module, importObject);

// 方式2：一步完成编译和实例化
const { module, instance } = await WebAssembly.instantiateStreaming(
    fetch('app.wasm'),
    importObject
);
```

**Instance 的结构：**

```javascript
// instance 对象结构
{
    exports: {
        // 导出的函数
        add: ƒ (a, b),
        multiply: ƒ (a, b),

        // 导出的内存
        memory: WebAssembly.Memory {},

        // 导出的全局变量
        counter: WebAssembly.Global {},

        // 导出的表
        table: WebAssembly.Table {}
    }
}
```

**调用 Instance 的导出函数：**

```javascript
// 直接调用
const result = instance.exports.add(1, 2);
console.log(result); // 3

// 访问内存
const memory = instance.exports.memory;
const view = new Uint8Array(memory.buffer);
console.log(view[0]); // 读取第一个字节
```

**在 WebAssembly 实战中的应用：**

```rust
// Rust 代码 (lib.rs)
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn fibonacci(n: u32) -> u32 {
    if n <= 1 { n }
    else { fibonacci(n - 1) + fibonacci(n - 2) }
}
```

```javascript
// JavaScript 代码
import init, { fibonacci } from './pkg/my_wasm.js';

async function main() {
    // wasm-bindgen 生成的 init() 函数处理了 Module 和 Instance 的创建
    await init();

    // 直接调用导出的函数
    console.log(fibonacci(10)); // 55
}

main();
```

---

### 核心概念3：instantiate 流程 🔄

**instantiate 是将 Module 变成可运行 Instance 的过程。**

```javascript
// ===== 完整的 instantiate 流程 =====

// 1. 下载 .wasm 文件
const response = await fetch('app.wasm');

// 2. 编译为 Module（可以边下载边编译）
const module = await WebAssembly.compileStreaming(response);

// 3. 准备 importObject
const importObject = {
    env: {
        // 提供 WASM 需要的外部函数
        print_i32: (value) => console.log(value),

        // 提供内存（如果 WASM 不自己定义）
        memory: new WebAssembly.Memory({ initial: 1 })
    }
};

// 4. 创建 Instance
const instance = await WebAssembly.instantiate(module, importObject);

// 5. 使用 Instance
const result = instance.exports.calculate(42);
```

**instantiate 期间发生了什么：**

```
┌─────────────────────────────────────────────────────────────────┐
│                    instantiate 过程                              │
├─────────────────────────────────────────────────────────────────┤
│  1. 验证 importObject                                           │
│     - 检查是否提供了 Module 需要的所有导入                        │
│     - 类型匹配检查                                               │
├─────────────────────────────────────────────────────────────────┤
│  2. 分配内存                                                     │
│     - 创建线性内存（如果 Module 定义了）                          │
│     - 初始化全局变量                                             │
│     - 创建函数表                                                 │
├─────────────────────────────────────────────────────────────────┤
│  3. 链接导入                                                     │
│     - 连接 JS 函数到 WASM 导入槽位                               │
│     - 连接内存、表等                                             │
├─────────────────────────────────────────────────────────────────┤
│  4. 执行 start 函数（如果有）                                    │
│     - 初始化代码                                                 │
├─────────────────────────────────────────────────────────────────┤
│  5. 返回 Instance 对象                                          │
│     - 包含所有导出的函数/内存/表                                  │
└─────────────────────────────────────────────────────────────────┘
```

**常见错误与解决：**

| 错误 | 原因 | 解决方案 |
|------|------|----------|
| `LinkError: import ... not found` | importObject 缺少必需的导入 | 添加对应的导入 |
| `LinkError: type mismatch` | 导入的类型不匹配 | 检查函数签名 |
| `CompileError: ...` | WASM 二进制格式错误 | 检查编译输出 |

**在 WebAssembly 实战中的应用：**

```javascript
// 完整的加载和使用流程
async function loadWasm() {
    try {
        // 使用 instantiateStreaming 一步完成（最佳实践）
        const { instance, module } = await WebAssembly.instantiateStreaming(
            fetch('calculator.wasm'),
            {
                env: {
                    log: console.log,
                    abort: () => { throw new Error('WASM abort'); }
                }
            }
        );

        console.log('WASM 加载成功');
        console.log('可用函数:', Object.keys(instance.exports));

        return instance;
    } catch (error) {
        console.error('WASM 加载失败:', error);
        throw error;
    }
}

// 使用
const wasm = await loadWasm();
const result = wasm.exports.add(10, 20);
console.log('10 + 20 =', result); // 30
```

---

### 扩展：Module 缓存策略

**利用 IndexedDB 缓存编译后的 Module：**

```javascript
// 缓存 Module 到 IndexedDB
async function cacheModule(url, module) {
    const db = await openDB('wasm-cache', 1, {
        upgrade(db) {
            db.createObjectStore('modules');
        }
    });
    await db.put('modules', module, url);
}

// 从缓存加载 Module
async function loadCachedModule(url) {
    const db = await openDB('wasm-cache', 1);
    return await db.get('modules', url);
}

// 完整的加载策略
async function loadWasmWithCache(url) {
    // 1. 尝试从缓存加载
    let module = await loadCachedModule(url);

    if (!module) {
        // 2. 缓存未命中，从网络加载
        module = await WebAssembly.compileStreaming(fetch(url));

        // 3. 存入缓存
        await cacheModule(url, module);
    }

    // 4. 创建 Instance
    return await WebAssembly.instantiate(module, importObject);
}
```

---

## 【最小可用】

掌握以下 **20% 的核心知识**，就能解决 **80% 的 WASM 加载问题**：

### 4.1 标准加载模式（一步到位）

```javascript
// 最常用的加载方式：instantiateStreaming
async function loadWasm(url) {
    const { instance } = await WebAssembly.instantiateStreaming(
        fetch(url),
        {} // importObject，没有导入时传空对象
    );
    return instance;
}

// 使用
const wasm = await loadWasm('app.wasm');
const result = wasm.exports.add(1, 2);
```

### 4.2 使用 wasm-bindgen 的标准模式

```javascript
// wasm-bindgen 生成的包会简化这个过程
import init, { greet, add } from './pkg/my_wasm.js';

async function main() {
    // init() 处理了所有的加载和实例化
    await init();

    // 直接使用导出的函数
    greet('World');     // 调用 Rust 的 greet 函数
    console.log(add(1, 2)); // 3
}

main();
```

### 4.3 带导入的加载

```javascript
// 当 WASM 需要调用 JS 函数时
const importObject = {
    env: {
        // 提供给 WASM 调用的函数
        console_log: (ptr, len) => {
            // 从内存读取字符串并打印
            const bytes = new Uint8Array(memory.buffer, ptr, len);
            console.log(new TextDecoder().decode(bytes));
        }
    }
};

const { instance } = await WebAssembly.instantiateStreaming(
    fetch('app.wasm'),
    importObject
);
```

### 4.4 在 Worker 中使用

```javascript
// main.js
const worker = new Worker('worker.js');

// 主线程编译 Module
const module = await WebAssembly.compileStreaming(fetch('app.wasm'));

// 发送给 Worker
worker.postMessage({ module }, [module]);
```

```javascript
// worker.js
self.onmessage = async (e) => {
    const { module } = e.data;

    // Worker 中创建 Instance
    const instance = await WebAssembly.instantiate(module, {});

    // 使用
    const result = instance.exports.heavy_computation(data);
    self.postMessage({ result });
};
```

**这些知识足以：**
- 加载和运行任何 .wasm 文件
- 使用 wasm-bindgen 生成的包
- 在 Worker 中运行 WASM
- 处理需要 JS 函数的 WASM 模块

---

## 【1个类比】

### 类比1：Module = npm 包，Instance = new Class() 📦

**日常类比（10岁小朋友能懂）：**

想象你有一个乐高玩具的说明书：

```
┌───────────────────────────────────────┐
│  📖 说明书 = Module                    │
│     - 写着如何搭建                      │
│     - 不是实际的玩具                    │
│     - 可以复印给朋友                    │
├───────────────────────────────────────┤
│  🧱 搭好的玩具 = Instance              │
│     - 根据说明书搭建的实物              │
│     - 可以玩                           │
│     - 可以搭多个                        │
└───────────────────────────────────────┘
```

**前端类比：**

| WebAssembly 概念 | 前端对应 | 说明 |
|------------------|----------|------|
| Module | npm 包 / ES Module 文件 | 代码定义 |
| Instance | `new Class()` 创建的对象 | 运行时实例 |
| instantiate | `import()` + `new` | 加载并创建实例 |
| exports | `export` 的内容 | 对外暴露的接口 |
| imports | `import` 的依赖 | 需要外部提供的功能 |

```javascript
// 前端类比

// ES Module（类似 WASM Module）
// calculator.js
export class Calculator {
    add(a, b) { return a + b; }
}

// 使用（类似 instantiate）
import { Calculator } from './calculator.js';
const calc1 = new Calculator(); // instance1
const calc2 = new Calculator(); // instance2
```

```javascript
// WebAssembly 对应

// 加载 Module
const module = await WebAssembly.compileStreaming(fetch('calculator.wasm'));

// 创建 Instance（类似 new Calculator()）
const instance1 = await WebAssembly.instantiate(module, {});
const instance2 = await WebAssembly.instantiate(module, {});

// 两个 instance 独立
instance1.exports.add(1, 2); // 3
instance2.exports.add(3, 4); // 7
```

---

### 类比2：编译 vs 实例化 = 做菜谱 vs 做菜 🍳

**日常类比：**

```
Module 编译过程：
  📝 手写食谱 → 📖 正式出版的菜谱书

Instance 创建过程：
  📖 菜谱书 → 🍳 做出的实际菜品
```

- **编译（慢）**：把食谱排版、印刷成书，耗时但只做一次
- **实例化（快）**：按照菜谱做菜，每次都可以做

```javascript
// 编译：将源代码变成 Module（慢，做一次）
const module = await WebAssembly.compileStreaming(fetch('app.wasm'));

// 实例化：创建可运行的 Instance（快，可以多次）
const instance1 = await WebAssembly.instantiate(module, {});
const instance2 = await WebAssembly.instantiate(module, {});
```

---

### 类比3：多实例 = 多个游戏存档 🎮

**日常类比：**

```
┌─────────────────────────────────────┐
│  🎮 游戏光盘 = Module               │
│     - 游戏代码（只读）               │
│     - 同一个游戏                     │
├─────────────────────────────────────┤
│  💾 存档1 = Instance1               │
│     - 玩家A的进度                    │
│     - 独立的状态                     │
├─────────────────────────────────────┤
│  💾 存档2 = Instance2               │
│     - 玩家B的进度                    │
│     - 互不影响                       │
└─────────────────────────────────────┘
```

每个 Instance 有独立的内存，就像每个存档有独立的游戏状态。

---

### 类比4：instantiateStreaming = 边下载边安装 📲

**日常类比：**

```
普通安装（分步）：
1. 下载完整文件 ───────────────────────→ 🔽
2. 等待                                 ⏳
3. 开始安装 ─────────────────────────→  📦

流式安装（instantiateStreaming）：
1. 下载第一部分 ────→ 🔽📦 开始安装
2. 下载第二部分 ────→ 🔽📦 继续安装
3. 下载完成 ────────→ 🔽📦 安装完成
                      ↑ 并行进行！
```

```javascript
// 分步（不推荐）
const response = await fetch('large.wasm');  // 等待下载完
const buffer = await response.arrayBuffer(); // 等待转换
const module = await WebAssembly.compile(buffer); // 再编译

// 流式（推荐）
const module = await WebAssembly.compileStreaming(fetch('large.wasm'));
// 边下载边编译，更快！
```

---

### 类比总结表

| 概念 | 日常类比 | 前端类比 | 特点 |
|------|----------|----------|------|
| Module | 乐高说明书 / 菜谱 | npm 包 / ES Module | 无状态，可共享 |
| Instance | 搭好的玩具 / 做好的菜 | `new Class()` | 有状态，独立运行 |
| compile | 印刷菜谱 | `import()` | 慢，做一次 |
| instantiate | 按菜谱做菜 | `new Class()` | 快，可多次 |
| exports | 菜谱的成品展示 | `export` | 对外接口 |
| imports | 需要的食材 | `import` | 依赖 |

---

## 【反直觉点】

### 误区1：每次调用 WASM 函数都要重新加载 ❌

**错误观点：**
```javascript
// ❌ 每次调用都重新加载
async function add(a, b) {
    const { instance } = await WebAssembly.instantiateStreaming(fetch('math.wasm'));
    return instance.exports.add(a, b);
}
```

**为什么错？**

- instantiate 是一个相对较慢的操作
- WASM 代码需要验证、编译、链接
- 每次重新加载浪费资源和时间

**为什么人们容易这样错？**

习惯了 JavaScript 模块的导入方式，以为 WASM 也是"用时加载"。实际上 WASM 需要显式的加载过程。

**正确理解：**

```javascript
// ✅ 加载一次，多次使用
let wasmInstance = null;

async function initWasm() {
    if (!wasmInstance) {
        const { instance } = await WebAssembly.instantiateStreaming(
            fetch('math.wasm')
        );
        wasmInstance = instance;
    }
    return wasmInstance;
}

async function add(a, b) {
    const wasm = await initWasm();
    return wasm.exports.add(a, b);
}
```

---

### 误区2：Module 和 Instance 是一回事 ❌

**错误观点：**
> "加载 WASM 就得到一个可运行的对象"

**为什么错？**

| | Module | Instance |
|---|--------|----------|
| 状态 | 无状态 | 有状态 |
| 可共享 | ✅ 可以在 Worker 间传递 | ❌ 不能传递 |
| 运行 | ❌ 不能直接运行 | ✅ 可以调用函数 |
| 创建次数 | 1次 | 可以多次 |

**为什么人们容易这样错？**

`instantiateStreaming` 返回的对象同时包含 `module` 和 `instance`，容易忽略区别。

**正确理解：**

```javascript
// 理解两者的区别
const { module, instance } = await WebAssembly.instantiateStreaming(
    fetch('app.wasm')
);

// module：可以传给 Worker
worker.postMessage({ module });

// instance：直接使用
instance.exports.doSomething();

// 从同一个 module 创建多个 instance
const instance2 = await WebAssembly.instantiate(module, {});
const instance3 = await WebAssembly.instantiate(module, {});
```

---

### 误区3：WASM 加载和 JS 模块加载一样 ❌

**错误观点：**
```javascript
// ❌ 以为可以像 ES Module 一样直接 import
import { add } from './math.wasm';
```

**为什么错？**

- 浏览器原生不支持直接 `import` .wasm 文件（还在提案阶段）
- WASM 需要异步加载和实例化
- 需要提供 importObject 才能运行

**为什么人们容易这样错？**

ES Module 的 `import` 太方便了，期望 WASM 也一样。

**正确理解：**

```javascript
// ✅ 方式1：使用 WebAssembly API
const { instance } = await WebAssembly.instantiateStreaming(fetch('math.wasm'));
const add = instance.exports.add;

// ✅ 方式2：使用 wasm-bindgen（推荐）
// wasm-bindgen 会生成 JS 胶水代码，让使用更像 ES Module
import init, { add } from './pkg/math.js';

async function main() {
    await init(); // 必须先调用 init
    console.log(add(1, 2));
}
```

```javascript
// ✅ 方式3：使用打包工具（Vite/Webpack）
// vite.config.js
import wasm from 'vite-plugin-wasm';

export default {
    plugins: [wasm()]
};

// 然后可以更接近 ES Module 的方式
import init from './math.wasm?init';
const instance = await init();
```

---

## 【实战代码】

### 示例1：基础加载和使用

**Rust 侧代码（lib.rs）：**

```rust
use wasm_bindgen::prelude::*;

// ===== 1. 简单函数 =====
#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[wasm_bindgen]
pub fn multiply(a: i32, b: i32) -> i32 {
    a * b
}

// ===== 2. 带状态的结构体 =====
#[wasm_bindgen]
pub struct Counter {
    value: i32,
}

#[wasm_bindgen]
impl Counter {
    #[wasm_bindgen(constructor)]
    pub fn new(initial: i32) -> Counter {
        Counter { value: initial }
    }

    pub fn get(&self) -> i32 {
        self.value
    }

    pub fn increment(&mut self) {
        self.value += 1;
    }

    pub fn decrement(&mut self) {
        self.value -= 1;
    }
}
```

**JavaScript 侧代码：**

```javascript
// ===== 使用 wasm-bindgen 生成的包 =====
import init, { add, multiply, Counter } from './pkg/my_wasm.js';

async function main() {
    // 1. 初始化 WASM（内部处理 Module 和 Instance 创建）
    await init();
    console.log('WASM 模块已加载');

    // 2. 调用简单函数
    console.log('1 + 2 =', add(1, 2));         // 3
    console.log('3 * 4 =', multiply(3, 4));    // 12

    // 3. 使用结构体
    const counter = new Counter(10);
    console.log('初始值:', counter.get());     // 10

    counter.increment();
    counter.increment();
    console.log('增加后:', counter.get());     // 12

    counter.decrement();
    console.log('减少后:', counter.get());     // 11

    // 4. 释放资源
    counter.free();
}

main();
```

**运行输出：**
```
WASM 模块已加载
1 + 2 = 3
3 * 4 = 12
初始值: 10
增加后: 12
减少后: 11
```

---

### 示例2：原生 WebAssembly API 加载

**Rust 侧代码（不使用 wasm-bindgen）：**

```rust
// src/lib.rs
#[no_mangle]
pub extern "C" fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[no_mangle]
pub extern "C" fn factorial(n: i32) -> i32 {
    if n <= 1 { 1 }
    else { n * factorial(n - 1) }
}
```

**Cargo.toml：**
```toml
[lib]
crate-type = ["cdylib"]
```

**编译命令：**
```bash
cargo build --target wasm32-unknown-unknown --release
```

**JavaScript 侧代码：**

```javascript
// ===== 使用原生 WebAssembly API =====

async function loadWasm() {
    // 1. 加载并实例化
    const { instance, module } = await WebAssembly.instantiateStreaming(
        fetch('target/wasm32-unknown-unknown/release/my_lib.wasm')
    );

    return { instance, module };
}

async function main() {
    const { instance, module } = await loadWasm();

    // 2. 获取导出的函数
    const { add, factorial } = instance.exports;

    // 3. 调用函数
    console.log('5 + 3 =', add(5, 3));           // 8
    console.log('5! =', factorial(5));           // 120
    console.log('10! =', factorial(10));         // 3628800

    // 4. 演示多实例
    const instance2 = await WebAssembly.instantiate(module);
    console.log('instance2.add(100, 200) =', instance2.exports.add(100, 200)); // 300
}

main();
```

---

### 示例3：Worker 中使用 WASM

**main.js：**

```javascript
// ===== 主线程 =====

async function main() {
    // 1. 编译 Module
    const module = await WebAssembly.compileStreaming(
        fetch('heavy-computation.wasm')
    );
    console.log('Module 编译完成');

    // 2. 创建多个 Worker
    const workers = [];
    const numWorkers = 4;

    for (let i = 0; i < numWorkers; i++) {
        const worker = new Worker('worker.js');

        worker.onmessage = (e) => {
            console.log(`Worker ${i} 结果:`, e.data.result);
        };

        // 发送 Module 给 Worker
        worker.postMessage({ module, workerId: i });
        workers.push(worker);
    }

    // 3. 分配任务
    const tasks = [1000, 2000, 3000, 4000];
    tasks.forEach((task, i) => {
        workers[i].postMessage({ task });
    });
}

main();
```

**worker.js：**

```javascript
// ===== Worker 线程 =====

let instance = null;
let workerId = null;

self.onmessage = async (e) => {
    if (e.data.module) {
        // 初始化：从 Module 创建 Instance
        workerId = e.data.workerId;
        instance = await WebAssembly.instantiate(e.data.module, {});
        console.log(`Worker ${workerId} 初始化完成`);
        return;
    }

    if (e.data.task !== undefined) {
        // 执行任务
        const result = instance.exports.heavy_computation(e.data.task);
        self.postMessage({ result, workerId });
    }
};
```

---

### 示例4：带导入的 WASM

**Rust 侧代码：**

```rust
use wasm_bindgen::prelude::*;

// 从 JS 导入的函数
#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);

    fn get_timestamp() -> f64;
}

#[wasm_bindgen]
pub fn greet(name: &str) {
    // 调用 JS 的 console.log
    log(&format!("Hello, {}!", name));
}

#[wasm_bindgen]
pub fn log_with_time(message: &str) {
    let timestamp = get_timestamp();
    log(&format!("[{:.0}] {}", timestamp, message));
}
```

**JavaScript 侧代码：**

```javascript
import init, { greet, log_with_time } from './pkg/my_wasm.js';

// 提供 WASM 需要的函数
window.get_timestamp = () => Date.now();

async function main() {
    await init();

    // 调用 WASM 函数，它们会回调 JS 函数
    greet('WebAssembly');  // 控制台输出: Hello, WebAssembly!
    log_with_time('开始处理');  // 控制台输出: [1704700000000] 开始处理
}

main();
```

---

## 【面试必问】

### 问题1："WebAssembly 的 Module 和 Instance 有什么区别？"

**普通回答（❌ 不出彩）：**
> "Module 是编译后的代码，Instance 是运行时的实例。"

**出彩回答（✅ 推荐）：**

> **Module 和 Instance 的区别可以从三个维度来理解：**
>
> **1. 概念对比：**
>
> | 维度 | Module | Instance |
> |------|--------|----------|
> | 本质 | 编译后的二进制代码 | 运行中的程序 |
> | 状态 | 无状态（只有代码） | 有状态（内存、全局变量） |
> | 创建 | 编译时创建（慢） | 实例化创建（快） |
> | 数量 | 一个 .wasm 一个 | 可以从一个 Module 创建多个 |
>
> **2. 前端类比：**
> - Module 类似 npm 包或 ES Module 文件
> - Instance 类似 `new Class()` 创建的对象
>
> **3. 实际应用场景：**
> ```javascript
> // 在多 Worker 场景中
> const module = await WebAssembly.compileStreaming(fetch('app.wasm'));
>
> // 主线程把 Module 发给 Worker
> worker1.postMessage({ module });
> worker2.postMessage({ module });
>
> // 每个 Worker 创建自己的 Instance
> // 各自有独立的内存，互不影响
> ```
>
> **4. 为什么这样设计？**
> - 性能：编译一次，多次实例化
> - 隔离：每个 Instance 有独立状态
> - 可移植：Module 不依赖运行环境

**为什么这个回答出彩？**
1. ✅ 使用表格清晰对比
2. ✅ 结合前端熟悉的概念类比
3. ✅ 给出实际代码场景
4. ✅ 解释设计原因

---

### 问题2："如何在 JavaScript 中加载和使用 WebAssembly？"

**普通回答（❌ 不出彩）：**
> "用 WebAssembly.instantiate 加载就行了。"

**出彩回答（✅ 推荐）：**

> **加载 WebAssembly 有三种主要方式，我按推荐程度排序：**
>
> **1. 最推荐：使用 wasm-bindgen + 打包工具**
> ```javascript
> import init, { myFunction } from './pkg/my_wasm.js';
> await init();
> myFunction();
> ```
> 优点：语法简洁，类型安全，自动处理复杂类型转换。
>
> **2. 标准方式：WebAssembly.instantiateStreaming**
> ```javascript
> const { instance } = await WebAssembly.instantiateStreaming(
>     fetch('app.wasm'),
>     importObject
> );
> instance.exports.myFunction();
> ```
> 优点：边下载边编译，性能最佳。
>
> **3. 分步方式（特殊场景）**
> ```javascript
> // 先编译
> const module = await WebAssembly.compileStreaming(fetch('app.wasm'));
>
> // 后实例化（可以在 Worker 中）
> const instance = await WebAssembly.instantiate(module, {});
> ```
> 优点：适合需要多次实例化或跨 Worker 使用的场景。
>
> **关键注意事项：**
> - 加载是异步的，需要 `await`
> - 服务器需要设置正确的 MIME 类型：`application/wasm`
> - 如果 WASM 有导入需求，必须在 importObject 中提供

**为什么这个回答出彩？**
1. ✅ 给出多种方案并排序
2. ✅ 每种方案都有代码示例
3. ✅ 说明各方案的适用场景
4. ✅ 补充实际开发的注意事项

---

## 【化骨绵掌】

将 Module 与 Instance 拆成 **10 个 2 分钟知识卡片**：

---

### 卡片1：什么是 Module 🧊

**一句话：** Module 是 WebAssembly 代码的编译产物，是一个无状态的二进制对象。

**代码：**
```javascript
// 编译得到 Module
const module = await WebAssembly.compileStreaming(fetch('app.wasm'));

// module 只包含代码，没有运行时状态
console.log(module instanceof WebAssembly.Module); // true
```

**类比：** Module 像一本菜谱 — 它告诉你怎么做菜，但本身不是菜。

---

### 卡片2：什么是 Instance 🏃

**一句话：** Instance 是 Module 的运行时实例，有自己的内存和状态，可以调用函数。

**代码：**
```javascript
// 从 Module 创建 Instance
const instance = await WebAssembly.instantiate(module, {});

// 调用导出的函数
const result = instance.exports.add(1, 2);
```

**类比：** Instance 像按菜谱做出的菜 — 可以吃，而且每份菜可以不同。

---

### 卡片3：一个 Module 多个 Instance 📦📦

**一句话：** 同一个 Module 可以创建多个独立的 Instance，它们互不影响。

**代码：**
```javascript
const module = await WebAssembly.compileStreaming(fetch('counter.wasm'));

const instance1 = await WebAssembly.instantiate(module, {});
const instance2 = await WebAssembly.instantiate(module, {});

instance1.exports.increment();
console.log(instance1.exports.get()); // 1
console.log(instance2.exports.get()); // 0 （独立的状态）
```

**应用：** 多 Worker 并行处理，每个 Worker 有自己的 Instance。

---

### 卡片4：instantiateStreaming 🚀

**一句话：** 边下载边编译，是加载 WASM 的最快方式。

**代码：**
```javascript
// ✅ 推荐：一步完成下载、编译、实例化
const { instance, module } = await WebAssembly.instantiateStreaming(
    fetch('app.wasm'),
    importObject
);

// ❌ 不推荐：分步进行
const response = await fetch('app.wasm');
const buffer = await response.arrayBuffer();
const module = await WebAssembly.compile(buffer);
const instance = await WebAssembly.instantiate(module, importObject);
```

**关键：** 第一种方式更快，因为是并行的。

---

### 卡片5：importObject 📥

**一句话：** importObject 是提供给 WASM 的外部依赖，包括函数、内存等。

**代码：**
```javascript
const importObject = {
    env: {
        // 提供给 WASM 调用的函数
        log: (value) => console.log(value),

        // 提供内存
        memory: new WebAssembly.Memory({ initial: 1 })
    }
};

const { instance } = await WebAssembly.instantiateStreaming(
    fetch('app.wasm'),
    importObject
);
```

**类比：** 像组装电脑时提供电源和显示器。

---

### 卡片6：instance.exports 📤

**一句话：** exports 包含 WASM 暴露给 JavaScript 的所有函数和对象。

**代码：**
```javascript
const { instance } = await WebAssembly.instantiateStreaming(fetch('math.wasm'));

// 查看所有导出
console.log(Object.keys(instance.exports));
// ['add', 'subtract', 'memory']

// 使用导出的函数
const sum = instance.exports.add(10, 20);
```

**要点：** 只有标记为导出的才能从 JS 访问。

---

### 卡片7：在 Worker 中使用 👷

**一句话：** Module 可以传递给 Worker，让多个 Worker 共享代码但有独立状态。

**代码：**
```javascript
// 主线程
const module = await WebAssembly.compileStreaming(fetch('compute.wasm'));
worker.postMessage({ module });

// Worker 中
self.onmessage = async (e) => {
    const instance = await WebAssembly.instantiate(e.data.module, {});
    // 使用 instance
};
```

**优势：** 编译一次，多处使用，节省资源。

---

### 卡片8：wasm-bindgen 简化加载 🔧

**一句话：** wasm-bindgen 生成 JS 胶水代码，让加载和使用更简单。

**代码：**
```javascript
// 无需手动处理 Module 和 Instance
import init, { greet } from './pkg/my_wasm.js';

async function main() {
    await init();  // 内部处理了所有加载逻辑
    greet('World');
}
```

**优势：** 类似 ES Module 的使用体验。

---

### 卡片9：缓存 Module ⚡

**一句话：** Module 可以缓存到 IndexedDB，避免重复编译。

**代码：**
```javascript
// 伪代码
async function getCachedModule(url) {
    const cached = await db.get('modules', url);
    if (cached) return cached;

    const module = await WebAssembly.compileStreaming(fetch(url));
    await db.put('modules', module, url);
    return module;
}
```

**应用：** 大型 WASM 模块的首次加载优化。

---

### 卡片10：总结与最佳实践 🎯

**核心要点：**
- Module = 编译后的代码（无状态）
- Instance = 运行中的程序（有状态）
- 使用 `instantiateStreaming` 获得最佳性能
- wasm-bindgen 简化使用

**最佳实践：**
```javascript
// 1. 使用 wasm-bindgen（最简单）
import init, { func } from './pkg/wasm.js';
await init();

// 2. 原生 API（需要更多控制时）
const { instance } = await WebAssembly.instantiateStreaming(
    fetch('app.wasm'),
    importObject
);

// 3. 多 Worker 场景
const module = await WebAssembly.compileStreaming(fetch('app.wasm'));
workers.forEach(w => w.postMessage({ module }));
```

---

## 【一句话总结】

**Module 是 WebAssembly 的编译产物，Instance 是其运行时实例；理解两者的分离设计，就能高效地加载 WASM、复用代码、并在多 Worker 中实现状态隔离，这是前端使用 WebAssembly 的基础。**

---

## 学习检查清单

完成本知识点学习后，你应该能够：

- [ ] 解释 Module 和 Instance 的区别
- [ ] 使用 `WebAssembly.instantiateStreaming` 加载 WASM
- [ ] 理解 importObject 的作用和结构
- [ ] 从 instance.exports 调用 WASM 函数
- [ ] 在 Worker 中使用 WASM Module
- [ ] 使用 wasm-bindgen 生成的包

---

## 下一步学习

掌握 Module 与 Instance 后，建议继续学习：

1. **线性内存** - JS ↔ WASM 数据交换的核心机制
2. **导入导出表** - 定义 JS 和 WASM 的接口
3. **数值类型系统** - 理解 WASM 的类型限制

---

## 快速参考卡

```javascript
// ===== 加载 WASM =====

// 方式1：一步完成（推荐）
const { instance, module } = await WebAssembly.instantiateStreaming(
    fetch('app.wasm'),
    importObject
);

// 方式2：分步（需要复用 Module 时）
const module = await WebAssembly.compileStreaming(fetch('app.wasm'));
const instance = await WebAssembly.instantiate(module, importObject);

// 方式3：使用 wasm-bindgen
import init, { myFunc } from './pkg/wasm.js';
await init();


// ===== importObject =====

const importObject = {
    env: {
        log: (v) => console.log(v),
        memory: new WebAssembly.Memory({ initial: 1 })
    }
};


// ===== 使用导出 =====

instance.exports.add(1, 2);           // 调用函数
instance.exports.memory;              // 访问内存
Object.keys(instance.exports);        // 查看所有导出


// ===== Worker 中使用 =====

// 主线程
worker.postMessage({ module });

// Worker
const instance = await WebAssembly.instantiate(e.data.module, {});
```

---

## 常见错误与解决方案

| 错误信息 | 原因 | 解决方案 |
|----------|------|----------|
| `LinkError: import ... not found` | importObject 缺少必需的导入 | 检查 WASM 需要的导入，补充到 importObject |
| `TypeError: Failed to execute 'compile'` | 传入了无效的 WASM 二进制 | 检查 .wasm 文件是否正确 |
| `TypeError: Incorrect response MIME type` | 服务器未设置正确的 MIME 类型 | 设置 `Content-Type: application/wasm` |
| `CompileError: ...` | WASM 二进制格式错误 | 检查编译工具链输出 |

---

**版本：** v1.0
**创建日期：** 2025-01-08
**分类：** 03_WebAssembly核心概念
