# ArrayBuffer 与 TypedArray

> WebAssembly 学习 - 二进制与内存概念 - 知识点 01

---

## 【30字核心】

**ArrayBuffer 是 JavaScript 中表示原始二进制数据的容器，TypedArray 是读写这块内存的"视图"，是 JS 与 WebAssembly 共享数据的桥梁。**

---

## 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是用类比或经验推断。

### ArrayBuffer 与 TypedArray 的第一性原理

#### 1. 最基础的定义

**ArrayBuffer = 一块连续的字节内存**

仅此而已！它就是一段内存空间，没有任何结构，没有任何含义。

**TypedArray = 解读这块内存的方式**

告诉计算机"这些字节应该被理解为什么类型的数据"。

#### 2. 为什么需要 ArrayBuffer？

**核心问题：JavaScript 原生无法直接操作二进制数据**

JavaScript 最初设计是为了网页交互，只有：
- 字符串（文本）
- 数字（浮点数）
- 对象（键值对）
- 数组（元素列表）

但现代 Web 应用需要处理：
- 图像像素数据
- 音频采样数据
- 视频帧数据
- 网络二进制协议
- **WebAssembly 内存**

**没有 ArrayBuffer，这些都无法高效实现。**

#### 3. ArrayBuffer 与 TypedArray 的三层价值

##### 价值1：与 WebAssembly 线性内存直接对接

WebAssembly 的内存模型就是一块连续的字节数组，而 `WebAssembly.Memory.buffer` 返回的正是一个 ArrayBuffer。

```javascript
// WASM 实例的内存
const wasmMemory = wasmInstance.exports.memory;

// 它的 buffer 就是 ArrayBuffer
console.log(wasmMemory.buffer instanceof ArrayBuffer); // true

// 通过 TypedArray 视图读写 WASM 内存
const view = new Uint8Array(wasmMemory.buffer);
```

##### 价值2：高效处理二进制数据

传统方式处理图像：
```javascript
// 低效：每个像素都是对象
const pixels = [{r: 255, g: 0, b: 0}, {r: 0, g: 255, b: 0}, ...];
```

使用 TypedArray：
```javascript
// 高效：连续内存，直接操作字节
const imageData = new Uint8ClampedArray(width * height * 4); // RGBA
imageData[0] = 255; // R
imageData[1] = 0;   // G
imageData[2] = 0;   // B
imageData[3] = 255; // A
```

##### 价值3：零拷贝数据传递

多个视图可以共享同一块 ArrayBuffer，实现零拷贝：

```javascript
const buffer = new ArrayBuffer(16);
const uint8View = new Uint8Array(buffer);
const int32View = new Int32Array(buffer);

// 修改 uint8View，int32View 也能看到变化（同一块内存）
uint8View[0] = 1;
console.log(int32View[0]); // 1
```

#### 4. 从第一性原理推导 WebAssembly 应用

**推理链：**

```
1. WebAssembly 需要一块连续内存存储数据
   ↓
2. JavaScript 需要能访问这块内存
   ↓
3. ArrayBuffer 正好是"一块连续内存"的抽象
   ↓
4. 所以 WASM Memory 用 ArrayBuffer 表示
   ↓
5. TypedArray 让 JS 能以特定类型读写这块内存
   ↓
6. 因此 JS 和 WASM 可以高效共享数据
```

#### 5. 一句话总结第一性原理

**ArrayBuffer 是"内存本身"，TypedArray 是"看待内存的方式"，两者结合让 JavaScript 获得了直接操作二进制数据的能力，这正是与 WebAssembly 交互的基础。**

---

## 【3个核心概念】

### 核心概念1：ArrayBuffer - 原始字节容器

**ArrayBuffer 是一块固定大小的、连续的内存区域，用于存储原始二进制数据。**

```javascript
// 创建一个 16 字节的缓冲区
const buffer = new ArrayBuffer(16);

// 查看字节长度
console.log(buffer.byteLength); // 16

// 注意：不能直接读写！
// buffer[0] = 1;  // ❌ 这样不行！
```

**关键特性：**

| 特性 | 说明 |
|------|------|
| 固定大小 | 创建后不能改变大小 |
| 连续内存 | 字节在内存中是连续排列的 |
| 不可直接操作 | 必须通过视图（TypedArray/DataView）读写 |
| 初始值为 0 | 所有字节初始化为 0 |

**在 WebAssembly 实战中的应用：**

```javascript
// WASM Memory 的 buffer 就是 ArrayBuffer
const memory = new WebAssembly.Memory({ initial: 1 }); // 1 页 = 64KB
console.log(memory.buffer.byteLength); // 65536 (64 * 1024)
```

---

### 核心概念2：TypedArray - 类型化数组视图

**TypedArray 是一组类，提供了以特定数值类型读写 ArrayBuffer 的能力。**

```javascript
const buffer = new ArrayBuffer(16);

// 创建不同类型的视图
const uint8 = new Uint8Array(buffer);   // 把 buffer 看作 16 个 uint8
const int32 = new Int32Array(buffer);   // 把 buffer 看作 4 个 int32
const float64 = new Float64Array(buffer); // 把 buffer 看作 2 个 float64

console.log(uint8.length);    // 16
console.log(int32.length);    // 4
console.log(float64.length);  // 2
```

**TypedArray 家族（11种类型）：**

| 类型 | 字节数 | 取值范围 | 常见用途 |
|------|--------|----------|----------|
| `Int8Array` | 1 | -128 ~ 127 | 有符号小整数 |
| `Uint8Array` | 1 | 0 ~ 255 | 字节数据、ASCII |
| `Uint8ClampedArray` | 1 | 0 ~ 255（自动截断） | 图像像素 |
| `Int16Array` | 2 | -32768 ~ 32767 | 音频采样 |
| `Uint16Array` | 2 | 0 ~ 65535 | 无符号短整数 |
| `Int32Array` | 4 | -2³¹ ~ 2³¹-1 | 一般整数 |
| `Uint32Array` | 4 | 0 ~ 2³²-1 | 无符号整数 |
| `Float32Array` | 4 | IEEE 754 单精度 | 3D 图形、ML |
| `Float64Array` | 8 | IEEE 754 双精度 | 科学计算 |
| `BigInt64Array` | 8 | -2⁶³ ~ 2⁶³-1 | 大整数 |
| `BigUint64Array` | 8 | 0 ~ 2⁶⁴-1 | 大无符号整数 |

**在 WebAssembly 实战中的应用：**

WebAssembly 只有 4 种数值类型：`i32`、`i64`、`f32`、`f64`，对应的 TypedArray 是：

| WASM 类型 | TypedArray |
|-----------|------------|
| `i32` | `Int32Array` / `Uint32Array` |
| `i64` | `BigInt64Array` / `BigUint64Array` |
| `f32` | `Float32Array` |
| `f64` | `Float64Array` |

```javascript
// 向 WASM 传递 i32 数组
const memory = wasmInstance.exports.memory;
const int32View = new Int32Array(memory.buffer);
int32View[0] = 42;
int32View[1] = 100;

// 调用 WASM 函数处理
const sum = wasmInstance.exports.add_two_numbers(0); // 传入内存偏移
```

---

### 核心概念3：DataView - 灵活的多类型视图

**DataView 提供了更灵活的方式读写 ArrayBuffer，支持任意偏移和字节序控制。**

```javascript
const buffer = new ArrayBuffer(16);
const view = new DataView(buffer);

// 在任意偏移位置写入不同类型
view.setInt32(0, 42);           // 偏移 0，写入 int32
view.setFloat64(4, 3.14159);    // 偏移 4，写入 float64
view.setUint8(12, 255);         // 偏移 12，写入 uint8

// 读取
console.log(view.getInt32(0));     // 42
console.log(view.getFloat64(4));   // 3.14159
console.log(view.getUint8(12));    // 255
```

**TypedArray vs DataView：**

| 特性 | TypedArray | DataView |
|------|------------|----------|
| 元素类型 | 单一类型 | 任意类型混合 |
| 访问方式 | 索引 `view[i]` | 方法 `view.getXxx(offset)` |
| 字节序 | 平台默认（通常小端） | 可指定大端/小端 |
| 性能 | 更快 | 稍慢但更灵活 |
| 用途 | 同类型数组 | 解析二进制协议 |

**DataView 的字节序控制：**

```javascript
const buffer = new ArrayBuffer(4);
const view = new DataView(buffer);

// 写入 0x12345678
view.setUint32(0, 0x12345678, true);  // true = 小端序
view.setUint32(0, 0x12345678, false); // false = 大端序（默认）

// 小端序：12 34 56 78 存储为 78 56 34 12
// 大端序：12 34 56 78 存储为 12 34 56 78
```

**在 WebAssembly 实战中的应用：**

WebAssembly 使用**小端序**，DataView 可以确保正确的字节序：

```javascript
const memory = wasmInstance.exports.memory;
const view = new DataView(memory.buffer);

// 确保使用小端序（与 WASM 一致）
view.setInt32(0, 42, true); // true = 小端序
```

---

### 扩展：创建 TypedArray 的多种方式

```javascript
// 方式1：从 ArrayBuffer 创建
const buffer = new ArrayBuffer(16);
const view1 = new Uint8Array(buffer);

// 方式2：指定长度，自动创建底层 buffer
const view2 = new Uint8Array(16);

// 方式3：从数组创建
const view3 = new Uint8Array([1, 2, 3, 4]);

// 方式4：从另一个 TypedArray 创建（拷贝）
const view4 = new Uint8Array(view3);

// 方式5：指定 buffer 的偏移和长度
const view5 = new Uint8Array(buffer, 4, 8); // 从偏移4开始，长度8
```

---

## 【最小可用】

掌握以下 **20% 的核心知识**，就能解决 **80% 的 WebAssembly 数据交互问题**：

### 4.1 创建 ArrayBuffer

```javascript
// 创建指定字节数的缓冲区
const buffer = new ArrayBuffer(1024); // 1KB

// 查看大小
console.log(buffer.byteLength); // 1024
```

### 4.2 创建 TypedArray 视图

```javascript
// 最常用：Uint8Array（字节数组）
const bytes = new Uint8Array(buffer);

// 整数数组
const ints = new Int32Array(buffer);

// 浮点数组
const floats = new Float32Array(buffer);
```

### 4.3 读写数据

```javascript
const view = new Uint8Array(16);

// 写入单个值
view[0] = 255;
view[1] = 128;

// 批量写入
view.set([1, 2, 3, 4], 4); // 从索引4开始写入

// 读取
console.log(view[0]); // 255

// 切片（返回新视图，共享内存）
const slice = view.subarray(0, 4);
```

### 4.4 与 WASM Memory 对接

```javascript
// 获取 WASM 内存
const memory = wasmInstance.exports.memory;

// 创建视图（这是最关键的一步！）
const wasmView = new Uint8Array(memory.buffer);

// 现在可以直接读写 WASM 内存了
wasmView[0] = 42;

// 注意：如果 WASM 内存增长，需要重新创建视图
memory.grow(1); // 增加 1 页
const newView = new Uint8Array(memory.buffer); // 必须重新创建！
```

**这些知识足以：**
- 在 JS 和 WASM 之间传递数值数组
- 处理图像像素数据
- 读写二进制文件
- 为深入学习 WebAssembly 内存管理打下基础

---

## 【1个类比】

### 类比1：ArrayBuffer = 一排空的储物柜

**日常类比（10岁小朋友能懂）：**

想象学校有一排储物柜，每个柜子都是一样大的格子：

```
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │  ← 储物柜编号
└───┴───┴───┴───┴───┴───┴───┴───┘
```

- **ArrayBuffer** = 这一排空柜子（有位置，但不知道放什么）
- 柜子是空的，你不能直接往里面放东西，需要先决定"怎么用"

---

### 类比2：TypedArray = 使用柜子的方式

**日常类比：**

同样一排柜子，可以有不同的使用方式：

**方式A：每个柜子放一个小物件**（Uint8Array）
```
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 🔑 │ 📎 │ 🪙 │ 💎 │ 📌 │ 🔔 │ 🎲 │ 🎯 │
└───┴───┴───┴───┴───┴───┴───┴───┘
8 个柜子 = 8 个物品
```

**方式B：每两个柜子放一个大物件**（Uint16Array）
```
┌───────┬───────┬───────┬───────┐
│  📱   │  📷   │  🎮   │  🎧   │
└───────┴───────┴───────┴───────┘
8 个柜子 = 4 个物品
```

**方式C：每四个柜子放一个超大物件**（Int32Array）
```
┌───────────────┬───────────────┐
│      💻       │      🖥️       │
└───────────────┴───────────────┘
8 个柜子 = 2 个物品
```

**关键理解：柜子还是同一排柜子，只是"怎么看它"不同了！**

---

### 类比3：视图共享内存 = 同一排柜子的不同视角

**前端类比：**

```javascript
const buffer = new ArrayBuffer(8);  // 8 个字节的"柜子"

const uint8 = new Uint8Array(buffer);   // 视角A：8 个小格子
const uint16 = new Uint16Array(buffer); // 视角B：4 个中格子
const uint32 = new Uint32Array(buffer); // 视角C：2 个大格子

// 它们看的是同一排柜子！
uint8[0] = 1;
uint8[1] = 0;
console.log(uint16[0]); // 1（因为小端序，0x0001）
```

```
       uint8 视角：  [0] [1] [2] [3] [4] [5] [6] [7]
                      ↓   ↓   ↓   ↓   ↓   ↓   ↓   ↓
实际内存（字节）：    01  00  00  00  00  00  00  00
                      ↑───↑   ↑───↑   ↑───↑   ↑───↑
      uint16 视角：    [0]     [1]     [2]     [3]
                      ↑───────↑───────↑───────↑───────↑
      uint32 视角：        [0]             [1]
```

---

### 类比4：WASM Memory.buffer = 前端熟悉的概念

**前端类比：**

| WebAssembly 概念 | 前端对应 |
|-----------------|----------|
| `WebAssembly.Memory` | 一块可增长的内存区域 |
| `memory.buffer` | 就是一个 `ArrayBuffer` |
| `new Uint8Array(memory.buffer)` | 把 WASM 内存当字节数组用 |
| `memory.grow(1)` | 类似 `Array.push()`，但是增加 64KB |

```javascript
// WASM Memory 就像一个特殊的 ArrayBuffer
const memory = new WebAssembly.Memory({ initial: 1, maximum: 10 });

// 完全可以用熟悉的方式操作
const view = new Uint8Array(memory.buffer);
view[0] = 42; // 就像操作普通数组一样
```

---

### 类比总结表

| 概念 | 日常类比 | 前端类比 |
|------|----------|----------|
| ArrayBuffer | 一排空的储物柜 | 固定大小的字节数组 |
| TypedArray | 使用柜子的方式（放大/小物品） | 有类型限制的数组视图 |
| 视图共享内存 | 同一排柜子的不同视角 | 多个引用指向同一数据 |
| DataView | 混合使用柜子 | 灵活的二进制解析器 |
| WASM Memory | 隔壁部门的储物柜，你也能用 | 可从 JS 访问的 ArrayBuffer |

---

## 【反直觉点】

### 误区1：ArrayBuffer 可以直接读写

**错误观点：**
```javascript
const buffer = new ArrayBuffer(16);
buffer[0] = 42; // ❌ 这样能存数据吗？
```

**为什么错？**

- ArrayBuffer 只是"一块内存"的抽象，不提供读写方法
- `buffer[0]` 只是给对象添加了一个属性，不是操作内存
- 必须通过 TypedArray 或 DataView 才能操作内存中的字节

**为什么人们容易这样错？**

因为普通数组可以直接用 `arr[0]` 访问，看起来 ArrayBuffer 也像数组（名字里有 Array），所以直觉上会这样用。

**正确理解：**
```javascript
const buffer = new ArrayBuffer(16);

// 错误方式
buffer[0] = 42;
console.log(buffer[0]); // 42，但这是对象属性，不是内存！

// 正确方式
const view = new Uint8Array(buffer);
view[0] = 42;
console.log(view[0]); // 42，这才是真正写入内存
```

---

### 误区2：不同 TypedArray 视图指向不同内存

**错误观点：**
```javascript
const buffer = new ArrayBuffer(16);
const uint8 = new Uint8Array(buffer);
const int32 = new Int32Array(buffer);

// 它们是独立的两块内存？
```

**为什么错？**

- 多个 TypedArray 可以共享**同一个** ArrayBuffer
- 修改一个视图，其他视图也能看到变化
- 这正是"视图"的含义：不同的角度看同一块数据

**为什么人们容易这样错？**

在其他语言中，创建新数组通常意味着分配新内存。但 TypedArray 只是"看"已有内存的方式。

**正确理解：**
```javascript
const buffer = new ArrayBuffer(8);
const uint8 = new Uint8Array(buffer);
const uint32 = new Uint32Array(buffer);

// 通过 uint8 写入
uint8[0] = 0x01;
uint8[1] = 0x02;
uint8[2] = 0x03;
uint8[3] = 0x04;

// 通过 uint32 读取（小端序）
console.log(uint32[0].toString(16)); // "4030201"

// 它们看的是同一块内存！
console.log(uint8.buffer === uint32.buffer); // true
```

**内存布局可视化：**
```
字节地址：  [0]  [1]  [2]  [3]  [4]  [5]  [6]  [7]
内存内容：  01   02   03   04   00   00   00   00
           └────────────────┘
            uint32[0] = 0x04030201（小端序）
```

---

### 误区3：TypedArray 和普通 Array 一样

**错误观点：**
```javascript
const arr = new Uint8Array(4);
arr.push(5);     // ❌ 能 push 吗？
arr.length = 10; // ❌ 能改长度吗？
arr[0] = 300;    // ❌ 能存 300 吗？
```

**为什么错？**

TypedArray 与普通 Array 有本质区别：

| 特性 | Array | TypedArray |
|------|-------|------------|
| 长度 | 可变 | **固定** |
| 类型 | 任意混合 | **单一类型** |
| 值范围 | 无限制 | **类型限制** |
| push/pop | ✅ 有 | ❌ 没有 |
| 内存 | 不连续 | **连续** |

**为什么人们容易这样错？**

TypedArray 的访问方式（`arr[i]`）和普通 Array 一样，而且名字里有 "Array"，很容易混淆。

**正确理解：**
```javascript
const uint8 = new Uint8Array(4);

// ❌ 不能改变长度
// uint8.push(5);  // TypeError: uint8.push is not a function
// uint8.length = 10; // 不会有效果

// ❌ 超出范围会被截断或回绕
uint8[0] = 300;   // 实际存储 300 % 256 = 44
uint8[1] = -1;    // 实际存储 255（无符号）

console.log(uint8[0]); // 44
console.log(uint8[1]); // 255

// ✅ 但有很多类似的方法
const arr1 = new Uint8Array([1, 2, 3]);
const arr2 = arr1.map(x => x * 2);      // ✅ 可以用 map
const arr3 = arr1.filter(x => x > 1);   // ✅ 可以用 filter
console.log([...arr1]);                  // ✅ 可以展开 [1, 2, 3]
```

---

## 【实战代码】

### 示例1：基础用法 - ArrayBuffer 与多视图

```javascript
// ===== 1. 创建 ArrayBuffer =====
const buffer = new ArrayBuffer(16);
console.log('缓冲区大小:', buffer.byteLength, '字节');

// ===== 2. 创建不同类型的视图 =====
const uint8View = new Uint8Array(buffer);
const int32View = new Int32Array(buffer);
const float32View = new Float32Array(buffer);

console.log('uint8 长度:', uint8View.length);     // 16
console.log('int32 长度:', int32View.length);     // 4
console.log('float32 长度:', float32View.length); // 4

// ===== 3. 演示视图共享内存 =====
// 通过 uint8 写入 4 个字节
uint8View[0] = 0x01;
uint8View[1] = 0x00;
uint8View[2] = 0x00;
uint8View[3] = 0x00;

// 通过 int32 读取（同一块内存！）
console.log('int32[0]:', int32View[0]); // 1（小端序）

// 修改 int32，uint8 也能看到
int32View[1] = 256; // 0x00000100
console.log('uint8[4]:', uint8View[4]); // 0
console.log('uint8[5]:', uint8View[5]); // 1

// ===== 4. 常用操作 =====
// 批量设置
uint8View.set([10, 20, 30, 40], 8);

// 创建子数组（共享内存）
const subView = uint8View.subarray(8, 12);
console.log('子数组:', [...subView]); // [10, 20, 30, 40]

// 复制到新数组（独立内存）
const copied = uint8View.slice(8, 12);
copied[0] = 99;
console.log('原数组 uint8View[8]:', uint8View[8]); // 10（未变）
```

**运行输出：**
```
缓冲区大小: 16 字节
uint8 长度: 16
int32 长度: 4
float32 长度: 4
int32[0]: 1
uint8[4]: 0
uint8[5]: 1
子数组: [10, 20, 30, 40]
原数组 uint8View[8]: 10
```

---

### 示例2：与 WebAssembly 内存交互

**JavaScript 侧代码：**
```javascript
// ===== 1. 创建 WASM 内存 =====
const memory = new WebAssembly.Memory({
    initial: 1,  // 初始 1 页（64KB）
    maximum: 10  // 最大 10 页（640KB）
});

console.log('初始内存大小:', memory.buffer.byteLength, '字节');

// ===== 2. 创建视图 =====
let uint8View = new Uint8Array(memory.buffer);
let int32View = new Int32Array(memory.buffer);

// ===== 3. 写入数据到 WASM 内存 =====
// 写入字符串 "Hello"（ASCII 码）
const hello = [72, 101, 108, 108, 111]; // H e l l o
uint8View.set(hello, 0);

// 写入整数数组
const numbers = [100, 200, 300, 400];
int32View.set(numbers, 16); // 从字节偏移 64 开始（int32 索引 16）

// ===== 4. 读取验证 =====
console.log('字符串字节:', [...uint8View.subarray(0, 5)]);
console.log('整数数组:', [...int32View.subarray(16, 20)]);

// ===== 5. 内存增长后必须重新创建视图 =====
memory.grow(1); // 增加 1 页
console.log('增长后内存大小:', memory.buffer.byteLength, '字节');

// 重要：旧视图已失效！
// console.log(uint8View[0]); // 可能报错或返回错误值

// 必须重新创建视图
uint8View = new Uint8Array(memory.buffer);
int32View = new Int32Array(memory.buffer);

// 原来的数据还在
console.log('重新读取字符串:', [...uint8View.subarray(0, 5)]);
```

**运行输出：**
```
初始内存大小: 65536 字节
字符串字节: [72, 101, 108, 108, 111]
整数数组: [100, 200, 300, 400]
增长后内存大小: 131072 字节
重新读取字符串: [72, 101, 108, 108, 111]
```

---

### 示例3：完整的 Rust + JavaScript 交互示例

**Rust 侧代码（lib.rs）：**
```rust
use wasm_bindgen::prelude::*;

// ===== 1. 导出内存，让 JS 可以访问 =====
// wasm-bindgen 会自动导出内存

// ===== 2. 处理 JS 传入的字节数组 =====
#[wasm_bindgen]
pub fn sum_bytes(ptr: *const u8, len: usize) -> u32 {
    // 从指针创建切片
    let bytes = unsafe { std::slice::from_raw_parts(ptr, len) };

    // 计算总和
    bytes.iter().map(|&b| b as u32).sum()
}

// ===== 3. 在 WASM 内存中创建数据供 JS 读取 =====
static mut RESULT_BUFFER: [u8; 256] = [0; 256];

#[wasm_bindgen]
pub fn get_result_ptr() -> *const u8 {
    unsafe { RESULT_BUFFER.as_ptr() }
}

#[wasm_bindgen]
pub fn generate_data(count: usize) -> usize {
    unsafe {
        for i in 0..count.min(256) {
            RESULT_BUFFER[i] = (i * 2) as u8;
        }
        count.min(256)
    }
}

// ===== 4. 处理整数数组 =====
#[wasm_bindgen]
pub fn sum_i32_array(ptr: *const i32, len: usize) -> i32 {
    let numbers = unsafe { std::slice::from_raw_parts(ptr, len) };
    numbers.iter().sum()
}

// ===== 5. 图像处理示例：反转灰度值 =====
#[wasm_bindgen]
pub fn invert_grayscale(ptr: *mut u8, len: usize) {
    let pixels = unsafe { std::slice::from_raw_parts_mut(ptr, len) };
    for pixel in pixels.iter_mut() {
        *pixel = 255 - *pixel;
    }
}
```

**JavaScript 侧代码：**
```javascript
import init, {
    sum_bytes,
    get_result_ptr,
    generate_data,
    sum_i32_array,
    invert_grayscale
} from './pkg/my_wasm.js';

async function main() {
    // ===== 1. 初始化 WASM =====
    const wasm = await init();
    const memory = wasm.memory;

    // ===== 2. JS 传递字节数组给 WASM =====
    console.log('--- 传递字节数组给 WASM ---');

    // 分配内存并写入数据
    const inputData = new Uint8Array([10, 20, 30, 40, 50]);
    const inputPtr = 0; // 使用内存开头（实际应用中需要更好的内存管理）

    const uint8View = new Uint8Array(memory.buffer);
    uint8View.set(inputData, inputPtr);

    // 调用 WASM 函数
    const sum = sum_bytes(inputPtr, inputData.length);
    console.log('字节数组求和:', sum); // 150

    // ===== 3. 从 WASM 读取生成的数据 =====
    console.log('--- 从 WASM 读取数据 ---');

    const resultPtr = get_result_ptr();
    const resultLen = generate_data(10);

    const resultView = new Uint8Array(memory.buffer, resultPtr, resultLen);
    console.log('WASM 生成的数据:', [...resultView]); // [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

    // ===== 4. 传递整数数组 =====
    console.log('--- 传递整数数组 ---');

    const int32View = new Int32Array(memory.buffer);
    const int32Offset = 64; // 字节偏移 256（避开前面的数据）
    int32View.set([100, 200, 300, 400, 500], int32Offset / 4);

    const intSum = sum_i32_array(int32Offset, 5);
    console.log('整数数组求和:', intSum); // 1500

    // ===== 5. 图像处理示例 =====
    console.log('--- 图像处理示例 ---');

    const imageData = new Uint8Array([0, 64, 128, 192, 255]);
    const imagePtr = 512;
    uint8View.set(imageData, imagePtr);

    console.log('处理前:', [...uint8View.subarray(imagePtr, imagePtr + 5)]);

    invert_grayscale(imagePtr, 5);

    console.log('处理后:', [...uint8View.subarray(imagePtr, imagePtr + 5)]);
    // [255, 191, 127, 63, 0]
}

main();
```

**运行输出：**
```
--- 传递字节数组给 WASM ---
字节数组求和: 150
--- 从 WASM 读取数据 ---
WASM 生成的数据: [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
--- 传递整数数组 ---
整数数组求和: 1500
--- 图像处理示例 ---
处理前: [0, 64, 128, 192, 255]
处理后: [255, 191, 127, 63, 0]
```

---

### 示例4：DataView 处理混合类型数据

```javascript
// 场景：解析一个简单的二进制协议
// 格式：[type: u8] [length: u16] [value: i32] [checksum: u8]

const buffer = new ArrayBuffer(8);
const view = new DataView(buffer);

// ===== 写入数据（使用小端序，与 WASM 一致）=====
view.setUint8(0, 1);              // type = 1
view.setUint16(1, 100, true);     // length = 100（小端序）
view.setInt32(3, -12345, true);   // value = -12345（小端序）
view.setUint8(7, 0xAB);           // checksum = 0xAB

// ===== 读取数据 =====
console.log('Type:', view.getUint8(0));           // 1
console.log('Length:', view.getUint16(1, true));  // 100
console.log('Value:', view.getInt32(3, true));    // -12345
console.log('Checksum:', view.getUint8(7).toString(16)); // ab

// ===== 查看原始字节 =====
const bytes = new Uint8Array(buffer);
console.log('原始字节:', [...bytes].map(b => b.toString(16).padStart(2, '0')).join(' '));
// 01 64 00 c7 cf ff ff ab
```

---

## 【面试必问】

### 问题1："ArrayBuffer 和 TypedArray 的关系是什么？"

**普通回答（❌ 不出彩）：**
> "ArrayBuffer 是存储二进制数据的，TypedArray 是用来操作它的。"

**出彩回答（✅ 推荐）：**

> **ArrayBuffer 和 TypedArray 是"容器"与"视图"的关系，我从三个层面来解释：**
>
> **1. 内存层面：**
> ArrayBuffer 是一块固定大小的连续内存，本身不提供读写方法。TypedArray 是"看"这块内存的方式，定义了如何解释这些字节。
>
> **2. 多视图特性：**
> 一个 ArrayBuffer 可以有多个 TypedArray 视图。比如同一块 16 字节的内存，可以被看作 16 个 uint8，也可以被看作 4 个 int32。修改一个视图，其他视图也能看到变化，因为它们共享同一块内存。
>
> **3. WebAssembly 应用：**
> 这个设计在 WebAssembly 中特别重要。WASM 的线性内存通过 `memory.buffer` 暴露为 ArrayBuffer，JavaScript 通过 TypedArray 视图可以直接读写 WASM 的内存，实现零拷贝数据交换。
>
> **举个例子：**
> ```javascript
> const buffer = new ArrayBuffer(8);
> const uint8 = new Uint8Array(buffer);
> const int32 = new Int32Array(buffer);
> uint8[0] = 1;
> console.log(int32[0]); // 1，同一块内存
> ```

**为什么这个回答出彩？**
1. ✅ 分层解释，从基础到应用
2. ✅ 强调了"视图共享内存"这个关键特性
3. ✅ 联系了 WebAssembly 实际应用场景
4. ✅ 给出了代码示例，展示理解深度

---

### 问题2："为什么 WASM 内存增长后需要重新创建 TypedArray？"

**普通回答（❌ 不出彩）：**
> "因为内存变了，需要更新。"

**出彩回答（✅ 推荐）：**

> **这涉及到 ArrayBuffer 和 TypedArray 的内部实现机制：**
>
> **1. ArrayBuffer 是不可变引用：**
> 当 WASM 内存通过 `memory.grow()` 增长时，底层可能会重新分配一块更大的内存区域。此时 `memory.buffer` 返回的是一个**新的 ArrayBuffer 对象**，指向新的内存地址。
>
> **2. TypedArray 持有的是旧引用：**
> 之前创建的 TypedArray 仍然指向旧的 ArrayBuffer。如果旧内存被回收，访问它会导致未定义行为或错误。
>
> **3. 这是一种安全设计：**
> 如果 TypedArray 自动更新，可能导致难以追踪的 bug。显式重新创建让开发者明确知道内存布局可能已改变。
>
> **实际代码模式：**
> ```javascript
> const memory = wasmInstance.exports.memory;
> let view = new Uint8Array(memory.buffer);
>
> // 某些 WASM 操作可能导致内存增长
> wasmInstance.exports.some_function();
>
> // 安全做法：每次操作前刷新视图
> view = new Uint8Array(memory.buffer);
> ```

**为什么这个回答出彩？**
1. ✅ 解释了底层原因（内存重新分配）
2. ✅ 说明了设计考量（安全性）
3. ✅ 给出了实际的代码模式

---

## 【化骨绵掌】

将 ArrayBuffer 与 TypedArray 拆成 **10 个 2 分钟知识卡片**：

---

### 卡片1：ArrayBuffer 是什么

**一句话：** ArrayBuffer 是 JavaScript 中表示一块固定大小、连续内存区域的对象。

**代码：**
```javascript
const buffer = new ArrayBuffer(16); // 16 字节的内存
console.log(buffer.byteLength);     // 16
```

**要点：**
- 固定大小，创建后不可改变
- 所有字节初始化为 0
- 不能直接读写，只是"一块内存"

**WebAssembly 应用：** WASM Memory 的 `.buffer` 属性就是 ArrayBuffer。

---

### 卡片2：为什么不能直接读写 ArrayBuffer

**一句话：** ArrayBuffer 只是内存的抽象，没有定义如何解释这些字节，所以需要视图。

**错误示例：**
```javascript
const buffer = new ArrayBuffer(8);
buffer[0] = 42; // ❌ 这只是给对象加属性，不是操作内存！
```

**正确做法：**
```javascript
const buffer = new ArrayBuffer(8);
const view = new Uint8Array(buffer);
view[0] = 42; // ✅ 通过视图操作内存
```

**类比：** ArrayBuffer 是空白纸，TypedArray 是告诉你"每格写一个字"还是"每格写一句话"。

---

### 卡片3：TypedArray 家族（11种类型）

**一句话：** TypedArray 是一组类，每种对应一种数值类型。

**常用类型速查：**

| 类型 | 字节 | 用途 |
|------|------|------|
| `Uint8Array` | 1 | 字节、图像、通用 |
| `Int32Array` | 4 | 整数、WASM i32 |
| `Float32Array` | 4 | 3D 图形、WASM f32 |
| `Float64Array` | 8 | 科学计算、WASM f64 |

**选择原则：**
- 字节数据 → `Uint8Array`
- 整数 → `Int32Array` / `Uint32Array`
- 浮点数 → `Float32Array` / `Float64Array`

---

### 卡片4：创建和使用 TypedArray

**一句话：** TypedArray 有多种创建方式，使用方式类似数组。

**创建方式：**
```javascript
// 方式1：指定长度
const a = new Uint8Array(10);

// 方式2：从数组
const b = new Uint8Array([1, 2, 3]);

// 方式3：从 ArrayBuffer
const buffer = new ArrayBuffer(10);
const c = new Uint8Array(buffer);

// 方式4：指定偏移和长度
const d = new Uint8Array(buffer, 2, 4);
```

**常用操作：**
```javascript
view[0] = 42;           // 写入
console.log(view[0]);   // 读取
view.set([1,2,3], 0);   // 批量写入
```

---

### 卡片5：视图共享内存特性

**一句话：** 多个 TypedArray 可以指向同一个 ArrayBuffer，修改会互相影响。

**示例：**
```javascript
const buffer = new ArrayBuffer(4);
const uint8 = new Uint8Array(buffer);
const uint32 = new Uint32Array(buffer);

uint8[0] = 1;
uint8[1] = 2;
console.log(uint32[0]); // 513 (小端序: 0x0201)
```

**可视化：**
```
uint8:  [1] [2] [0] [0]
         ↓   ↓   ↓   ↓
内存:    01  02  00  00
         └───────────┘
uint32:      [513]
```

**应用：** 在 JS 和 WASM 之间共享数据时，可以用不同视图解释同一块内存。

---

### 卡片6：DataView 的作用

**一句话：** DataView 支持在任意偏移读写任意类型，并可控制字节序。

**示例：**
```javascript
const buffer = new ArrayBuffer(16);
const view = new DataView(buffer);

// 混合写入不同类型
view.setUint8(0, 1);
view.setInt32(1, 1000, true); // true = 小端序
view.setFloat64(5, 3.14, true);

// 读取
console.log(view.getInt32(1, true)); // 1000
```

**适用场景：**
- 解析二进制协议（网络包、文件格式）
- 需要精确控制字节序
- 混合类型数据结构

---

### 卡片7：字节序问题

**一句话：** 字节序决定多字节数据的存储顺序，WebAssembly 使用小端序。

**小端序 vs 大端序：**
```
数值 0x12345678 的存储：
小端序：78 56 34 12（低位在前）← WASM 使用这个
大端序：12 34 56 78（高位在前）
```

**TypedArray 默认使用系统字节序**（通常是小端），与 WASM 兼容。

**DataView 可以指定：**
```javascript
view.setInt32(0, value, true);  // true = 小端序
view.setInt32(0, value, false); // false = 大端序
```

---

### 卡片8：与 WASM Memory 对接

**一句话：** WASM 内存通过 `memory.buffer` 暴露为 ArrayBuffer，用 TypedArray 读写。

**核心模式：**
```javascript
const memory = wasmInstance.exports.memory;
const view = new Uint8Array(memory.buffer);

// 向 WASM 写入数据
view.set([1, 2, 3, 4], 0);

// 调用 WASM 函数处理数据
wasmInstance.exports.process(0, 4);

// 从 WASM 读取结果
console.log(view[0]);
```

**注意：** WASM 内存增长后，必须重新创建视图！

```javascript
memory.grow(1);
// view 已失效，必须重建
view = new Uint8Array(memory.buffer);
```

---

### 卡片9：性能优化技巧

**一句话：** 正确使用 TypedArray 可以显著提升性能。

**技巧1：避免频繁创建视图**
```javascript
// ❌ 差
for (let i = 0; i < 1000; i++) {
    const view = new Uint8Array(memory.buffer);
    view[i] = i;
}

// ✅ 好
const view = new Uint8Array(memory.buffer);
for (let i = 0; i < 1000; i++) {
    view[i] = i;
}
```

**技巧2：使用 set() 批量写入**
```javascript
// ❌ 慢
for (let i = 0; i < data.length; i++) {
    view[offset + i] = data[i];
}

// ✅ 快
view.set(data, offset);
```

**技巧3：使用 subarray 而不是 slice**
```javascript
const sub = view.subarray(0, 100); // 共享内存，快
const cop = view.slice(0, 100);    // 复制数据，慢
```

---

### 卡片10：常见陷阱与最佳实践

**一句话：** 了解这些陷阱，避免踩坑。

**陷阱1：TypedArray 不是 Array**
```javascript
const uint8 = new Uint8Array(4);
// uint8.push(1);  // ❌ 没有 push 方法
// uint8.length = 10; // ❌ 长度不可变
```

**陷阱2：值超出范围会截断**
```javascript
const uint8 = new Uint8Array(1);
uint8[0] = 300; // 实际存储 44 (300 % 256)
```

**陷阱3：WASM 内存增长后视图失效**
```javascript
// 始终在操作前刷新视图
view = new Uint8Array(memory.buffer);
```

**最佳实践：**
- 选择合适的 TypedArray 类型
- 批量操作使用 set()
- 封装 WASM 内存访问，统一管理视图刷新

---

## 【一句话总结】

**ArrayBuffer 是 JavaScript 操作原始二进制数据的基础设施，TypedArray 是其类型化视图，它们让 JavaScript 能够高效地与 WebAssembly 共享内存，是实现 JS-WASM 高性能数据交换的核心桥梁。**

---

## 学习检查清单

完成本知识点学习后，你应该能够：

- [ ] 解释 ArrayBuffer 和 TypedArray 的关系
- [ ] 创建 ArrayBuffer 和各种 TypedArray
- [ ] 理解视图共享内存的特性
- [ ] 使用 TypedArray 读写数据
- [ ] 理解 DataView 的作用和适用场景
- [ ] 知道 WebAssembly 如何使用 ArrayBuffer
- [ ] 理解为什么 WASM 内存增长后需要重建视图
- [ ] 避免常见的使用陷阱

---

## 下一步学习

掌握 ArrayBuffer 与 TypedArray 后，建议继续学习：

1. **字节序（Endianness）** - 深入理解大端序和小端序
2. **WebAssembly 线性内存** - 了解 WASM 内存模型的完整细节
3. **JS 与 WASM 字符串传递** - 学习如何在两者之间传递字符串

---

## 快速参考卡

```javascript
// 创建
const buffer = new ArrayBuffer(16);
const uint8 = new Uint8Array(buffer);
const int32 = new Int32Array(buffer);

// 读写
uint8[0] = 255;
const value = uint8[0];

// 批量操作
uint8.set([1, 2, 3], 0);
const sub = uint8.subarray(0, 3);

// WASM 交互
const wasmView = new Uint8Array(wasmMemory.buffer);
wasmView.set(data, offset);

// 内存增长后刷新
wasmMemory.grow(1);
wasmView = new Uint8Array(wasmMemory.buffer);
```

---

**版本：** v1.0
**创建日期：** 2025-01-08
**分类：** 01_二进制与内存概念
