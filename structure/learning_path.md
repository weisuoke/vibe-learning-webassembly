# WebAssembly 学习路径规划

## 1. 前置知识检查清单

| 领域 | 你已有的 | 需要补充的 |
|------|---------|-----------|
| JavaScript 基础 | ✅ 已有 | - |
| TypeScript | ✅ 已有 | - |
| **二进制/内存概念** | ❓待确认 | ArrayBuffer、TypedArray、内存布局 |
| **系统级语言** | ❓待确认 | Rust 或 C/C++ 基础（至少一门） |
| **编译原理基础** | ❓待确认 | 源码→字节码→机器码的流程 |
| 浏览器工作原理 | 部分（React经验） | V8引擎基础、事件循环 |

---

## 2. 学习路径依赖图

```mermaid
flowchart TB
    subgraph 你已有的基础
        A[JavaScript/TypeScript]
        B[React 前端开发]
    end
  
    subgraph 第一层:补充地基
        C[二进制与内存概念]
        D[Rust 基础<br/>推荐入门语言]
    end
  
    subgraph 第二层:WASM核心
        E[WebAssembly 核心概念]
        F[JS ↔ WASM 交互]
    end
  
    subgraph 第三层:工具链
        G[wasm-pack / wasm-bindgen]
        H[构建集成<br/>Vite/Webpack]
    end
  
    subgraph 第四层:实战场景
        I[图像/音视频处理]
        J[游戏/物理引擎]
        K[密集计算/加密]
    end
  
    A --> C
    A --> E
    C --> D
    C --> E
    D --> G
    E --> F
    F --> G
    G --> H
    H --> I
    H --> J
    H --> K
  
    style A fill:#90EE90
    style B fill:#90EE90
    style C fill:#FFE4B5
    style D fill:#FFE4B5
    style E fill:#87CEEB
    style F fill:#87CEEB
```

---

## 3. 每个大类的 20% 核心知识

### 📦 大类一：二进制与内存概念

#### 核心 20%（产生 80% 效果）

| 知识点 | 为什么重要 |
|--------|-----------|
| ArrayBuffer / TypedArray | WASM 与 JS 共享内存的唯一方式 |
| 字节序（Little-Endian） | 理解 WASM 二进制格式 |
| 指针的概念 | WASM 线性内存就是一个大数组，"指针"=索引 |
| 栈 vs 堆 | 理解 WASM 内存分配 |

#### 3.1 原子化问题

```
Q1: ArrayBuffer 和普通 Array 的区别是什么？
Q2: 如何用 Uint8Array 读写 ArrayBuffer 的第 5 个字节？
Q3: 什么是小端字节序？0x1234 在小端内存中如何存储？
Q4: 在 TypedArray 中，"偏移量"本质上等同于什么概念？
Q5: 为什么 WASM 不直接操作 JS 对象？
```

#### 3.2 可跳过的 80% 枝节

- ❌ SharedArrayBuffer 多线程（初期不需要）
- ❌ DataView 的全部 API（用到再查）
- ❌ 大端字节序的处理（WASM 固定小端）
- ❌ 内存对齐的优化细节

---

### 🦀 大类二：Rust 基础（推荐的 WASM 源语言）

#### 核心 20%

| 知识点 | 为什么重要 |
|--------|-----------|
| 所有权与借用 | Rust 核心，理解内存安全 |
| 基本类型 + 结构体 | 定义 WASM 导出的数据结构 |
| `#[wasm_bindgen]` 宏 | Rust→WASM 的桥梁 |
| Result / Option | Rust 错误处理，跨边界时必用 |
| `pub` 导出函数 | 只有 pub 函数才能被 JS 调用 |

#### 3.1 原子化问题

```
Q1: 什么是所有权转移？函数参数传递时发生了什么？
Q2: &str 和 String 的区别？哪个能跨 WASM 边界？
Q3: #[wasm_bindgen] 的作用是什么？
Q4: Rust 函数返回 Result<T, E>，JS 侧会收到什么？
Q5: 如何在 Rust 中创建一个结构体并导出给 JS 使用？
```

#### 3.2 可跳过的 80% 枝节

- ❌ 生命周期标注（初期让编译器推断）
- ❌ 高级 trait（Iterator、Into等）
- ❌ 宏编写（用现成宏即可）
- ❌ unsafe 代码块（初期完全不需要）
- ❌ async/await（WASM 中更复杂，延后学）

---

### 🔧 大类三：WebAssembly 核心概念

#### 核心 20%

| 知识点 | 为什么重要 |
|--------|-----------|
| 模块（Module） | WASM 的编译单元 |
| 实例（Instance） | 运行时的模块实例 |
| 线性内存（Memory） | JS↔WASM 数据交换的核心 |
| 导入/导出表 | 定义 JS 能调用什么、WASM 能用什么 |
| 只有 4 种数值类型 | i32, i64, f32, f64（没有字符串！） |

#### 3.1 原子化问题

```
Q1: WASM Module 和 Instance 的关系是什么？
Q2: 为什么说 WASM 没有"字符串类型"？字符串如何传递？
Q3: WebAssembly.Memory 对象在 JS 中是什么类型？
Q4: WASM 如何调用 JS 的 console.log？
Q5: 一个 .wasm 文件可以创建多少个 Instance？
```

#### 3.2 可跳过的 80% 枝节

- ❌ WAT 文本格式手写（调试时看看就行）
- ❌ WASM 指令集细节（除非写编译器）
- ❌ Table 和间接调用（函数指针场景才需要）
- ❌ SIMD 指令（性能优化阶段再学）
- ❌ 多线程/原子操作（进阶内容）

---

### 🔗 大类四：JS ↔ WASM 交互

#### 核心 20%

| 知识点 | 为什么重要 |
|--------|-----------|
| `WebAssembly.instantiate()` | 加载 WASM 的标准方式 |
| `instance.exports.xxx()` | 调用 WASM 函数 |
| 内存视图读写 | `new Uint8Array(memory.buffer)` |
| 字符串传递模式 | 指针+长度 或 指针+终止符 |
| wasm-bindgen 生成的胶水代码 | 自动处理复杂类型转换 |

#### 3.1 原子化问题

```
Q1: fetch() + instantiate() 的标准加载代码怎么写？
Q2: 从 WASM 返回一个 i32，如何在 JS 中接收？
Q3: 要传一个字符串给 WASM，需要几步操作？
Q4: wasm-bindgen 生成的 .js 文件起什么作用？
Q5: WASM 函数抛出 panic，JS 侧会发生什么？
```

#### 3.2 可跳过的 80% 枝节

- ❌ 手动管理 WASM 内存分配（wasm-bindgen 自动处理）
- ❌ WebAssembly.compile() 流式编译细节
- ❌ importObject 的高级配置
- ❌ 自己写 JS 胶水代码（用工具链生成）

---

### 🛠️ 大类五：工具链与构建集成

#### 核心 20%

| 知识点 | 为什么重要 |
|--------|-----------|
| `wasm-pack build --target web` | 一键构建 WASM 包 |
| Vite 的 WASM 插件配置 | 现代前端集成方式 |
| `init()` 异步初始化模式 | WASM 必须异步加载 |
| `.wasm` 文件的部署 | MIME 类型、CDN 配置 |

#### 3.1 原子化问题

```
Q1: wasm-pack 的三种 target 模式区别是什么？
Q2: 在 Vite 项目中如何 import 一个 WASM 模块？
Q3: 为什么 WASM 初始化必须是 async 的？
Q4: 部署时 .wasm 文件需要设置什么 Content-Type？
Q5: 如何减小 .wasm 文件体积？（一条命令）
```

#### 3.2 可跳过的 80% 枝节

- ❌ Webpack 的复杂配置（Vite 更简单）
- ❌ wasm-opt 的全部优化选项
- ❌ 自己配置 wasm-bindgen CLI
- ❌ 发布到 npm 的完整流程（自用优先）

---

## 📌 快速启动路线图（推荐顺序）

```
Week 1: 补二进制基础
        └── ArrayBuffer/TypedArray 练习

Week 2: Rust 入门
        └── Rustlings 前 50 题 + 所有权章节

Week 3: 第一个 WASM
        └── wasm-pack 模板 → Vite 集成 → 加法函数

Week 4: 有意义的项目
        └── 图片灰度处理 或 Markdown 解析器
```

---

需要我针对某个大类展开更详细的学习材料或代码示例吗？