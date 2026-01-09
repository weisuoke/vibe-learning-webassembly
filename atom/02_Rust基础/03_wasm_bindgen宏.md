# wasm_bindgen 宏

> WebAssembly 学习 - Rust 基础 - 知识点 03

---

## 【30字核心】

**wasm_bindgen 是连接 Rust 与 JavaScript 的桥梁，通过宏自动生成胶水代码，让 WASM 函数和类型能在 JS 中直接使用。**

---

## 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是用类比或经验推断。

### wasm_bindgen 的第一性原理 🎯

#### 1. 最基础的定义

**wasm_bindgen = WebAssembly 与 JavaScript 之间的自动翻译器**

WebAssembly 只能处理数字（i32, i64, f32, f64），但我们想传递字符串、对象、数组...

wasm_bindgen 自动生成代码，在两个世界之间翻译。

仅此而已！没有更基础的了。

#### 2. 为什么需要 wasm_bindgen？

**核心问题：WASM 与 JS 如何交换复杂数据？**

WebAssembly 的限制：
```
WASM 原生只懂 4 种类型：i32, i64, f32, f64
                        ↑
                    就这么点！
```

但我们需要：
- 字符串："Hello World"
- 数组：[1, 2, 3, 4, 5]
- 对象：{ name: "test", value: 42 }
- DOM 操作：document.getElementById()

**wasm_bindgen 的解决方案：**

```
Rust 代码                     wasm_bindgen                    JS 代码
    │                              │                              │
String ───────────────────→ 生成胶水代码 ───────────────────→ string
Vec<u8> ──────────────────→ (自动转换) ────────────────────→ Uint8Array
自定义结构体 ─────────────→ (内存管理) ────────────────────→ 对象引用
```

#### 3. wasm_bindgen 的三层价值

##### 价值1：类型自动转换

```rust
use wasm_bindgen::prelude::*;

// 你只需要写正常的 Rust 代码
#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

// wasm_bindgen 自动处理：
// 1. JS string → Rust &str (传入)
// 2. Rust String → JS string (传出)
```

##### 价值2：访问 Web API

```rust
use wasm_bindgen::prelude::*;

// 调用 JS 的 console.log
#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);
}

#[wasm_bindgen]
pub fn hello() {
    log("Hello from Rust!");  // 在浏览器控制台输出
}
```

##### 价值3：导出 Rust 类型给 JS

```rust
#[wasm_bindgen]
pub struct Counter {
    value: i32,
}

#[wasm_bindgen]
impl Counter {
    #[wasm_bindgen(constructor)]
    pub fn new() -> Counter {
        Counter { value: 0 }
    }

    pub fn increment(&mut self) {
        self.value += 1;
    }
}
```

```javascript
// JS 中像使用普通类一样使用
const counter = new Counter();
counter.increment();
```

#### 4. 从第一性原理推导 wasm_bindgen 的工作原理

**推理链：**

```
1. WASM 只能传递数字
   ↓
2. 复杂数据需要存在内存中
   ↓
3. 传递数据 = 传递内存地址（指针）
   ↓
4. 需要告诉 JS：数据在哪里、多大、什么类型
   ↓
5. wasm_bindgen 生成"胶水代码"处理这些细节
   ↓
6. 开发者只需加 #[wasm_bindgen] 宏
```

**具体例子：字符串传递**

```rust
#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}
```

wasm_bindgen 在背后做的事：

```
JS 调用 greet("World")
         ↓
1. 把 "World" 复制到 WASM 内存
2. 传递内存地址和长度给 WASM
         ↓
Rust 函数执行
         ↓
3. 结果 "Hello, World!" 在 WASM 内存中
4. 返回地址和长度给 JS
         ↓
JS 从 WASM 内存读取字符串
```

#### 5. 一句话总结第一性原理

**wasm_bindgen 是 WASM 与 JS 的翻译层，通过在编译时生成胶水代码，让开发者能用自然的 Rust 类型与 JavaScript 交互，而无需手动处理底层的内存传递和类型转换。**

---

## 【3个核心概念】

### 核心概念1：#[wasm_bindgen] 属性宏 🏷️

**属性宏是标记，告诉编译器"这个函数/类型需要导出给 JS 使用"。**

```rust
use wasm_bindgen::prelude::*;

// ===== 1. 导出函数 =====
#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

// ===== 2. 导出结构体 =====
#[wasm_bindgen]
pub struct Point {
    pub x: f64,  // pub 字段可直接在 JS 访问
    pub y: f64,
}

// ===== 3. 导出 impl 块 =====
#[wasm_bindgen]
impl Point {
    #[wasm_bindgen(constructor)]
    pub fn new(x: f64, y: f64) -> Point {
        Point { x, y }
    }

    pub fn distance(&self, other: &Point) -> f64 {
        let dx = self.x - other.x;
        let dy = self.y - other.y;
        (dx * dx + dy * dy).sqrt()
    }
}

// ===== 4. 导出枚举 =====
#[wasm_bindgen]
pub enum Status {
    Pending,
    Running,
    Done,
}
```

**常用属性参数：**

| 属性 | 作用 | 示例 |
|------|------|------|
| `constructor` | 标记构造函数 | `#[wasm_bindgen(constructor)]` |
| `getter` | 生成 getter | `#[wasm_bindgen(getter)]` |
| `setter` | 生成 setter | `#[wasm_bindgen(setter)]` |
| `js_name` | 自定义 JS 中的名称 | `#[wasm_bindgen(js_name = myFunc)]` |
| `readonly` | 只读属性 | `#[wasm_bindgen(readonly)]` |

**在 WebAssembly 实战中的应用：**

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub struct ImageProcessor {
    width: u32,
    height: u32,
    data: Vec<u8>,
}

#[wasm_bindgen]
impl ImageProcessor {
    #[wasm_bindgen(constructor)]
    pub fn new(width: u32, height: u32) -> ImageProcessor {
        let size = (width * height * 4) as usize;
        ImageProcessor {
            width,
            height,
            data: vec![0; size],
        }
    }

    // Getter - 在 JS 中可以用 processor.width
    #[wasm_bindgen(getter)]
    pub fn width(&self) -> u32 {
        self.width
    }

    #[wasm_bindgen(getter)]
    pub fn height(&self) -> u32 {
        self.height
    }

    // 返回数据指针，供 JS 创建视图
    pub fn data_ptr(&self) -> *const u8 {
        self.data.as_ptr()
    }

    pub fn data_len(&self) -> usize {
        self.data.len()
    }
}
```

---

### 核心概念2：extern "C" 块 - 导入 JS 函数 📥

**extern 块用于声明要从 JS 导入的函数，让 Rust 能调用 JS/Web API。**

```rust
use wasm_bindgen::prelude::*;

// ===== 1. 导入 console.log =====
#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);

    #[wasm_bindgen(js_namespace = console, js_name = log)]
    fn log_u32(n: u32);

    #[wasm_bindgen(js_namespace = console, js_name = log)]
    fn log_many(a: &str, b: &str);
}

// ===== 2. 导入 window 对象的方法 =====
#[wasm_bindgen]
extern "C" {
    fn alert(s: &str);

    #[wasm_bindgen(js_namespace = Math)]
    fn random() -> f64;

    #[wasm_bindgen(js_namespace = Date, js_name = now)]
    fn date_now() -> f64;
}

// ===== 3. 导入自定义 JS 函数 =====
#[wasm_bindgen(module = "/js/utils.js")]
extern "C" {
    fn custom_function(x: i32) -> i32;

    #[wasm_bindgen(js_name = processData)]
    fn process_data(data: &[u8]) -> Vec<u8>;
}

// ===== 使用导入的函数 =====
#[wasm_bindgen]
pub fn demo() {
    log("Hello from Rust!");
    log_u32(42);

    let rand = random();
    log(&format!("Random: {}", rand));

    alert("This is an alert!");
}
```

**导入属性参数：**

| 属性 | 作用 | 示例 |
|------|------|------|
| `js_namespace` | 指定 JS 命名空间 | `js_namespace = console` |
| `js_name` | 指定 JS 中的实际名称 | `js_name = getElementById` |
| `module` | 从指定模块导入 | `module = "/js/utils.js"` |
| `catch` | 捕获 JS 异常 | `#[wasm_bindgen(catch)]` |
| `structural` | 调用对象方法 | `#[wasm_bindgen(structural)]` |

**在 WebAssembly 实战中的应用：**

```rust
use wasm_bindgen::prelude::*;

// 导入性能计时 API
#[wasm_bindgen]
extern "C" {
    type Performance;

    #[wasm_bindgen(js_namespace = performance, js_name = now)]
    fn performance_now() -> f64;
}

// 导入 requestAnimationFrame
#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_name = requestAnimationFrame)]
    fn request_animation_frame(callback: &js_sys::Function) -> i32;
}

#[wasm_bindgen]
pub fn measure_time() -> f64 {
    let start = performance_now();

    // 执行一些操作...
    let mut sum = 0u64;
    for i in 0..1000000 {
        sum += i;
    }

    let end = performance_now();
    end - start
}
```

---

### 核心概念3：类型转换机制 🔄

**wasm_bindgen 定义了 Rust 类型与 JS 类型之间的转换规则。**

```rust
use wasm_bindgen::prelude::*;

// ===== 1. 基本类型 - 直接传递 =====
#[wasm_bindgen]
pub fn add_numbers(a: i32, b: i32) -> i32 { a + b }

#[wasm_bindgen]
pub fn multiply(a: f64, b: f64) -> f64 { a * b }

#[wasm_bindgen]
pub fn is_positive(n: i32) -> bool { n > 0 }

// ===== 2. 字符串 - 复制传递 =====
#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

// ===== 3. 数组/切片 - 内存视图 =====
#[wasm_bindgen]
pub fn sum_array(data: &[i32]) -> i32 {
    data.iter().sum()
}

#[wasm_bindgen]
pub fn double_values(data: Vec<i32>) -> Vec<i32> {
    data.into_iter().map(|x| x * 2).collect()
}

// ===== 4. JsValue - 任意 JS 值 =====
#[wasm_bindgen]
pub fn log_any(value: JsValue) {
    web_sys::console::log_1(&value);
}

#[wasm_bindgen]
pub fn create_object() -> JsValue {
    let obj = js_sys::Object::new();
    js_sys::Reflect::set(&obj, &"key".into(), &"value".into()).unwrap();
    obj.into()
}

// ===== 5. Option - 可空值 =====
#[wasm_bindgen]
pub fn maybe_double(x: Option<i32>) -> Option<i32> {
    x.map(|n| n * 2)
}

// ===== 6. Result - 可能的错误 =====
#[wasm_bindgen]
pub fn parse_number(s: &str) -> Result<i32, JsValue> {
    s.parse::<i32>()
        .map_err(|e| JsValue::from_str(&e.to_string()))
}
```

**类型转换对照表：**

| Rust 类型 | JS 类型 | 传递方式 | 性能 |
|-----------|---------|----------|------|
| `i32`, `u32` | `number` | 直接 | 最快 |
| `i64`, `u64` | `BigInt` | 直接 | 快 |
| `f32`, `f64` | `number` | 直接 | 最快 |
| `bool` | `boolean` | 直接 | 最快 |
| `&str` | `string` | 复制到 WASM | 中等 |
| `String` | `string` | 复制到 JS | 中等 |
| `&[u8]` | `Uint8Array` | 零拷贝视图 | 快 |
| `Vec<u8>` | `Uint8Array` | 所有权转移 | 中等 |
| `Option<T>` | `T \| undefined` | 取决于 T | 取决于 T |
| `Result<T, E>` | `T` (throw E) | 取决于 T | 取决于 T |
| `JsValue` | `any` | 引用 | 快 |
| 自定义结构体 | 对象 | 内存指针 | 快 |

**在 WebAssembly 实战中的应用：**

```rust
use wasm_bindgen::prelude::*;
use js_sys::Uint8Array;

// 高效处理图像数据
#[wasm_bindgen]
pub fn process_image_data(data: &[u8], width: u32, height: u32) -> Vec<u8> {
    // data 是零拷贝借用，直接访问 JS 内存
    let mut result = Vec::with_capacity(data.len());

    for chunk in data.chunks_exact(4) {
        // RGBA 处理
        let gray = (0.299 * chunk[0] as f32
            + 0.587 * chunk[1] as f32
            + 0.114 * chunk[2] as f32) as u8;

        result.push(gray);
        result.push(gray);
        result.push(gray);
        result.push(chunk[3]);  // 保持 alpha
    }

    result  // 返回新数据，所有权转移给 JS
}
```

---

### 扩展：web-sys 和 js-sys 库 📦

**web-sys 提供 Web API 绑定，js-sys 提供 JavaScript 内置对象绑定。**

```rust
use wasm_bindgen::prelude::*;
use web_sys::{console, window, Document, HtmlElement};

// ===== js-sys: JavaScript 内置对象 =====
use js_sys::{Array, Object, Date, Math, JSON};

#[wasm_bindgen]
pub fn js_sys_demo() {
    // 使用 Math
    let random = Math::random();
    console::log_1(&format!("Random: {}", random).into());

    // 使用 Date
    let now = Date::now();
    console::log_1(&format!("Timestamp: {}", now).into());

    // 使用 Array
    let arr = Array::new();
    arr.push(&1.into());
    arr.push(&2.into());
    arr.push(&3.into());

    // 使用 JSON
    let obj = Object::new();
    js_sys::Reflect::set(&obj, &"name".into(), &"Rust".into()).unwrap();
    let json_str = JSON::stringify(&obj).unwrap();
    console::log_1(&json_str);
}

// ===== web-sys: Web API =====
#[wasm_bindgen]
pub fn dom_demo() -> Result<(), JsValue> {
    // 获取 document
    let window = window().ok_or("no window")?;
    let document = window.document().ok_or("no document")?;

    // 创建元素
    let div = document.create_element("div")?;
    div.set_text_content(Some("Hello from Rust!"));
    div.set_id("rust-div");

    // 添加到 body
    let body = document.body().ok_or("no body")?;
    body.append_child(&div)?;

    Ok(())
}
```

**在 Cargo.toml 中启用 web-sys 特性：**

```toml
[dependencies]
wasm-bindgen = "0.2"
js-sys = "0.3"

[dependencies.web-sys]
version = "0.3"
features = [
    "console",
    "Window",
    "Document",
    "Element",
    "HtmlElement",
    "HtmlCanvasElement",
    "CanvasRenderingContext2d",
    "ImageData",
]
```

---

## 【最小可用】

掌握以下 **20% 的核心知识**，就能解决 **80% 的 Rust/WASM 开发问题**：

### 4.1 导出函数

```rust
use wasm_bindgen::prelude::*;

// 基本函数导出
#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

// 字符串处理
#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

// 数组处理
#[wasm_bindgen]
pub fn sum(numbers: &[i32]) -> i32 {
    numbers.iter().sum()
}
```

```javascript
// JS 调用
import init, { add, greet, sum } from './pkg/my_wasm.js';

await init();

console.log(add(2, 3));              // 5
console.log(greet("World"));         // "Hello, World!"
console.log(sum(new Int32Array([1, 2, 3, 4, 5]))); // 15
```

### 4.2 导出结构体

```rust
use wasm_bindgen::prelude::*;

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

    pub fn add(&mut self, n: i32) {
        self.value += n;
    }
}
```

```javascript
// JS 使用
const counter = new Counter(10);
console.log(counter.get());    // 10
counter.increment();
console.log(counter.get());    // 11
counter.add(5);
console.log(counter.get());    // 16

// 重要：释放内存
counter.free();
```

### 4.3 调用 console.log

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);
}

// 或者使用 web-sys
use web_sys::console;

#[wasm_bindgen]
pub fn debug_print(msg: &str) {
    // 方法1：extern 导入
    log(msg);

    // 方法2：web-sys
    console::log_1(&msg.into());
}
```

### 4.4 处理错误

```rust
use wasm_bindgen::prelude::*;

// 返回 Result，错误会转为 JS 异常
#[wasm_bindgen]
pub fn divide(a: f64, b: f64) -> Result<f64, JsValue> {
    if b == 0.0 {
        Err(JsValue::from_str("Division by zero"))
    } else {
        Ok(a / b)
    }
}

// 使用 Option
#[wasm_bindgen]
pub fn find_first_even(numbers: &[i32]) -> Option<i32> {
    numbers.iter().find(|&&n| n % 2 == 0).copied()
}
```

```javascript
// JS 调用
try {
    console.log(divide(10, 2));  // 5
    console.log(divide(10, 0));  // 抛出异常
} catch (e) {
    console.error(e);  // "Division by zero"
}

const result = find_first_even(new Int32Array([1, 3, 4, 5]));
console.log(result);  // 4

const noResult = find_first_even(new Int32Array([1, 3, 5]));
console.log(noResult);  // undefined
```

**这些知识足以：**
- 导出 Rust 函数给 JS 调用
- 创建可在 JS 中使用的 Rust 结构体
- 在 Rust 中调用 JS 的 console.log
- 正确处理错误和可空值

---

## 【1个类比】

### 类比1：wasm_bindgen = 翻译官 🗣️

**日常类比（10岁小朋友能懂）：**

想象 Rust 和 JavaScript 说不同的语言：

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│   Rust 🦀                wasm_bindgen              JavaScript 📜
│   (说俄语)                  (翻译官)                (说英语)
│                                                     │
│   "Привет" ──────────→  翻译  ──────────→  "Hello"  │
│                                                     │
│   String ────────────→  转换  ──────────→  string   │
│   Vec<u8> ───────────→  转换  ──────────→  Uint8Array│
│   struct ────────────→  包装  ──────────→  class    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**翻译官做的事：**
1. **听懂两边说什么**：理解 Rust 类型和 JS 类型
2. **转换语言**：把 Rust 的数据格式转成 JS 能懂的
3. **传递消息**：确保数据正确传递到对方

---

### 类比2：wasm_bindgen = 海关 🛃

**日常类比：**

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│   Rust 国                 海关                  JS 国    │
│                        (wasm_bindgen)               │
│                                                     │
│   货物（数据）────→ 检查、打包、换标签 ────→ 送达     │
│                                                     │
│   出口：                                            │
│   - 数字直接放行                                    │
│   - 字符串要复制一份                                │
│   - 大件货物（结构体）给个提货单（指针）            │
│                                                     │
│   进口（从 JS 调用 Rust）：                         │
│   - 检查货物类型                                    │
│   - 转换成 Rust 能用的格式                         │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

### 类比3：前端类比（TypeScript 装饰器）💻

**前端开发者熟悉的概念：**

| wasm_bindgen 概念 | TypeScript/JS 对应 | 作用 |
|-------------------|-------------------|------|
| `#[wasm_bindgen]` | `@decorator` | 标记需要特殊处理的代码 |
| `extern "C"` | `declare` | 声明外部函数 |
| `js_namespace` | 模块命名空间 | 指定函数来源 |
| 生成的胶水代码 | `.d.ts` 类型定义 | 接口定义 |

**代码对比：**

```typescript
// TypeScript 装饰器
@Component({
    selector: 'app-root'
})
class AppComponent { }

// 声明外部函数
declare function externalFunction(): void;
```

```rust
// wasm_bindgen 宏
#[wasm_bindgen]
pub struct AppComponent { }

// 声明外部函数
#[wasm_bindgen]
extern "C" {
    fn externalFunction();
}
```

---

### 类比4：导入导出 = import/export 📦

**前端类比：**

```javascript
// JavaScript 模块系统
// 导出
export function add(a, b) { return a + b; }
export class Counter { ... }

// 导入
import { someFunction } from './other-module.js';
```

```rust
// wasm_bindgen 模块系统
// 导出给 JS 使用
#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 { a + b }

#[wasm_bindgen]
pub struct Counter { ... }

// 从 JS 导入
#[wasm_bindgen]
extern "C" {
    fn someFunction();
}
```

---

### 类比总结表

| 概念 | 日常类比 | 前端类比 | 实际作用 |
|------|----------|----------|----------|
| `#[wasm_bindgen]` | 贴出口标签 | `@decorator` | 标记导出项 |
| 类型转换 | 海关换包装 | 类型转换 | Rust ↔ JS 类型 |
| extern 块 | 进口清单 | `declare` | 声明 JS 函数 |
| 胶水代码 | 翻译文件 | `.d.ts` | 接口和转换逻辑 |
| 结构体导出 | 给提货单 | `class` | JS 持有 WASM 内存引用 |
| `.free()` | 退还货物 | 析构函数 | 释放 WASM 内存 |

---

## 【反直觉点】

### 误区1：所有类型都能直接传递 ❌

**错误观点：**
> "只要加了 #[wasm_bindgen]，任何 Rust 类型都能传给 JS"

**为什么错？**

wasm_bindgen 有支持的类型列表，不是所有类型都能自动转换：

```rust
// ❌ 不能直接传递
#[wasm_bindgen]
pub fn get_tuple() -> (i32, i32) {  // 元组不支持！
    (1, 2)
}

// ❌ 带数据的枚举变体不支持
enum Message {
    Text(String),  // 这个不能直接导出
    Number(i32),
}

// ✅ 正确做法：用结构体或 Vec 代替
#[wasm_bindgen]
pub fn get_pair() -> Vec<i32> {
    vec![1, 2]
}

// ✅ 简单枚举可以
#[wasm_bindgen]
pub enum SimpleStatus {
    Ok,
    Error,
}
```

**为什么人们容易这样错？**

wasm_bindgen 支持很多类型，给人一种"什么都支持"的错觉。实际上有明确的限制。

**正确理解：**

支持的类型：
- ✅ 数值类型（i32, f64 等）
- ✅ bool
- ✅ String, &str
- ✅ Vec<T>（T 是支持的类型）
- ✅ &[T]（T 是支持的类型）
- ✅ Option<T>（T 是支持的类型）
- ✅ Result<T, JsValue>
- ✅ JsValue
- ✅ 标记了 #[wasm_bindgen] 的结构体
- ✅ 简单枚举（无数据的变体）

不支持的类型：
- ❌ 元组
- ❌ 带数据的枚举变体
- ❌ 泛型结构体（除非具体化）
- ❌ trait 对象
- ❌ 未标记的自定义类型

---

### 误区2：结构体在 JS 和 Rust 之间复制 ❌

**错误观点：**
> "#[wasm_bindgen] 结构体传给 JS 时会复制一份"

**为什么错？**

```rust
#[wasm_bindgen]
pub struct LargeData {
    data: Vec<u8>,  // 假设有 1GB 数据
}

#[wasm_bindgen]
impl LargeData {
    #[wasm_bindgen(constructor)]
    pub fn new() -> LargeData {
        LargeData { data: vec![0; 1_000_000_000] }
    }
}
```

如果复制的话，创建一个对象就要复制 1GB 数据，显然不合理。

**实际情况：**

```
JS 端：                      WASM 内存：
┌─────────────┐             ┌──────────────────┐
│ LargeData   │ ──指针──→   │ 实际数据 (1GB)   │
│ (只是引用)  │             │                  │
└─────────────┘             └──────────────────┘

JS 只持有一个小小的引用，实际数据在 WASM 内存中
```

**为什么人们容易这样错？**

在其他语言中，传递对象经常涉及复制或深拷贝。Rust + wasm_bindgen 使用指针引用来避免复制。

**正确理解：**

```javascript
const largeData = new LargeData();  // JS 只拿到一个引用

// 当你不再需要时，必须手动释放 WASM 内存
largeData.free();  // 释放 1GB 内存

// 释放后不能再使用
// largeData.someMethod();  // ❌ 会出错
```

---

### 误区3：字符串是零拷贝传递 ❌

**错误观点：**
> "字符串传给 WASM 就像切片一样是零拷贝的"

**为什么错？**

字符串在 JS 和 WASM 之间传递时**必须复制**：

```rust
#[wasm_bindgen]
pub fn process_string(s: &str) -> String {
    // s 是从 JS 复制过来的
    s.to_uppercase()
    // 返回值也要复制回 JS
}
```

```
JS: "hello"
      │
      │ 复制
      ↓
WASM内存: "hello" (副本)
      │
      │ 处理后复制
      ↓
JS: "HELLO" (新字符串)
```

**为什么需要复制？**

1. JS 字符串是 UTF-16 编码，Rust 是 UTF-8
2. JS 字符串在 JS 堆中，WASM 无法直接访问
3. 编码转换必须复制

**为什么人们容易这样错？**

因为 `&[u8]` 是零拷贝的，容易以为 `&str` 也是。

**正确理解：**

```rust
// 字符串 - 有复制开销
#[wasm_bindgen]
pub fn process_string(s: &str) -> String {
    s.to_uppercase()  // 复制两次
}

// 字节切片 - 零拷贝
#[wasm_bindgen]
pub fn process_bytes(data: &[u8]) -> u32 {
    data.iter().map(|&x| x as u32).sum()  // 直接访问，无复制
}
```

**优化建议：** 对于大量文本处理，考虑使用 UTF-8 字节数组而不是字符串。

---

## 【实战代码】

### 示例1：基础函数导出

**Rust 侧代码（lib.rs）：**

```rust
use wasm_bindgen::prelude::*;

// ===== 1. 数值计算 =====
#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[wasm_bindgen]
pub fn multiply(a: f64, b: f64) -> f64 {
    a * b
}

#[wasm_bindgen]
pub fn fibonacci(n: u32) -> u64 {
    match n {
        0 => 0,
        1 => 1,
        _ => {
            let mut a = 0u64;
            let mut b = 1u64;
            for _ in 2..=n {
                let temp = a + b;
                a = b;
                b = temp;
            }
            b
        }
    }
}

// ===== 2. 字符串处理 =====
#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

#[wasm_bindgen]
pub fn reverse_string(s: &str) -> String {
    s.chars().rev().collect()
}

#[wasm_bindgen]
pub fn count_words(text: &str) -> usize {
    text.split_whitespace().count()
}

// ===== 3. 数组处理 =====
#[wasm_bindgen]
pub fn sum_array(numbers: &[i32]) -> i64 {
    numbers.iter().map(|&x| x as i64).sum()
}

#[wasm_bindgen]
pub fn find_max(numbers: &[i32]) -> Option<i32> {
    numbers.iter().max().copied()
}

#[wasm_bindgen]
pub fn double_values(numbers: Vec<i32>) -> Vec<i32> {
    numbers.into_iter().map(|x| x * 2).collect()
}
```

**JavaScript 侧代码：**

```javascript
import init, {
    add,
    multiply,
    fibonacci,
    greet,
    reverse_string,
    count_words,
    sum_array,
    find_max,
    double_values
} from './pkg/my_wasm.js';

async function main() {
    // 初始化 WASM 模块
    await init();

    // ===== 1. 数值计算 =====
    console.log('=== 数值计算 ===');
    console.log('add(2, 3) =', add(2, 3));           // 5
    console.log('multiply(2.5, 4) =', multiply(2.5, 4)); // 10
    console.log('fibonacci(10) =', fibonacci(10));   // 55

    // ===== 2. 字符串处理 =====
    console.log('\n=== 字符串处理 ===');
    console.log('greet("World") =', greet("World"));  // "Hello, World!"
    console.log('reverse("hello") =', reverse_string("hello")); // "olleh"
    console.log('count_words("Hello World Test") =', count_words("Hello World Test")); // 3

    // ===== 3. 数组处理 =====
    console.log('\n=== 数组处理 ===');
    const arr = new Int32Array([1, 2, 3, 4, 5]);
    console.log('sum_array([1,2,3,4,5]) =', sum_array(arr)); // 15
    console.log('find_max([1,2,3,4,5]) =', find_max(arr));   // 5

    const doubled = double_values([1, 2, 3]);
    console.log('double_values([1,2,3]) =', Array.from(doubled)); // [2, 4, 6]
}

main();
```

**运行输出：**
```
=== 数值计算 ===
add(2, 3) = 5
multiply(2.5, 4) = 10
fibonacci(10) = 55

=== 字符串处理 ===
greet("World") = Hello, World!
reverse("hello") = olleh
count_words("Hello World Test") = 3

=== 数组处理 ===
sum_array([1,2,3,4,5]) = 15
find_max([1,2,3,4,5]) = 5
double_values([1,2,3]) = [2, 4, 6]
```

---

### 示例2：结构体导出

**Rust 侧代码（lib.rs）：**

```rust
use wasm_bindgen::prelude::*;

// ===== 计数器结构体 =====
#[wasm_bindgen]
pub struct Counter {
    value: i32,
    step: i32,
}

#[wasm_bindgen]
impl Counter {
    #[wasm_bindgen(constructor)]
    pub fn new(initial: i32, step: i32) -> Counter {
        Counter { value: initial, step }
    }

    #[wasm_bindgen(getter)]
    pub fn value(&self) -> i32 {
        self.value
    }

    #[wasm_bindgen(getter)]
    pub fn step(&self) -> i32 {
        self.step
    }

    #[wasm_bindgen(setter)]
    pub fn set_step(&mut self, step: i32) {
        self.step = step;
    }

    pub fn increment(&mut self) {
        self.value += self.step;
    }

    pub fn decrement(&mut self) {
        self.value -= self.step;
    }

    pub fn reset(&mut self) {
        self.value = 0;
    }
}

// ===== 二维向量结构体 =====
#[wasm_bindgen]
#[derive(Clone, Copy)]
pub struct Vec2 {
    pub x: f64,  // pub 字段可直接访问
    pub y: f64,
}

#[wasm_bindgen]
impl Vec2 {
    #[wasm_bindgen(constructor)]
    pub fn new(x: f64, y: f64) -> Vec2 {
        Vec2 { x, y }
    }

    pub fn zero() -> Vec2 {
        Vec2 { x: 0.0, y: 0.0 }
    }

    pub fn length(&self) -> f64 {
        (self.x * self.x + self.y * self.y).sqrt()
    }

    pub fn normalize(&self) -> Vec2 {
        let len = self.length();
        if len > 0.0 {
            Vec2 {
                x: self.x / len,
                y: self.y / len,
            }
        } else {
            Vec2::zero()
        }
    }

    pub fn add(&self, other: &Vec2) -> Vec2 {
        Vec2 {
            x: self.x + other.x,
            y: self.y + other.y,
        }
    }

    pub fn dot(&self, other: &Vec2) -> f64 {
        self.x * other.x + self.y * other.y
    }

    pub fn scale(&self, factor: f64) -> Vec2 {
        Vec2 {
            x: self.x * factor,
            y: self.y * factor,
        }
    }

    pub fn distance(&self, other: &Vec2) -> f64 {
        let dx = self.x - other.x;
        let dy = self.y - other.y;
        (dx * dx + dy * dy).sqrt()
    }
}
```

**JavaScript 侧代码：**

```javascript
import init, { Counter, Vec2 } from './pkg/my_wasm.js';

async function main() {
    await init();

    // ===== Counter 使用 =====
    console.log('=== Counter ===');
    const counter = new Counter(0, 1);

    console.log('初始值:', counter.value);  // 0
    console.log('步长:', counter.step);     // 1

    counter.increment();
    console.log('increment():', counter.value);  // 1

    counter.step = 5;  // 使用 setter
    counter.increment();
    console.log('step=5 后 increment():', counter.value);  // 6

    counter.decrement();
    console.log('decrement():', counter.value);  // 1

    counter.reset();
    console.log('reset():', counter.value);  // 0

    // 释放内存
    counter.free();

    // ===== Vec2 使用 =====
    console.log('\n=== Vec2 ===');
    const v1 = new Vec2(3, 4);
    const v2 = new Vec2(1, 0);

    console.log('v1:', v1.x, v1.y);         // 3 4
    console.log('v1.length():', v1.length()); // 5

    const normalized = v1.normalize();
    console.log('v1.normalize():', normalized.x, normalized.y); // 0.6 0.8

    const sum = v1.add(v2);
    console.log('v1.add(v2):', sum.x, sum.y);  // 4 4

    console.log('v1.dot(v2):', v1.dot(v2));    // 3

    const scaled = v1.scale(2);
    console.log('v1.scale(2):', scaled.x, scaled.y);  // 6 8

    console.log('v1.distance(v2):', v1.distance(v2)); // 4.472...

    // 释放内存
    v1.free();
    v2.free();
    normalized.free();
    sum.free();
    scaled.free();
}

main();
```

**运行输出：**
```
=== Counter ===
初始值: 0
步长: 1
increment(): 1
step=5 后 increment(): 6
decrement(): 1
reset(): 0

=== Vec2 ===
v1: 3 4
v1.length(): 5
v1.normalize(): 0.6 0.8
v1.add(v2): 4 4
v1.dot(v2): 3
v1.scale(2): 6 8
v1.distance(v2): 4.47213595499958
```

---

### 示例3：调用 JS 函数和 Web API

**Rust 侧代码（lib.rs）：**

```rust
use wasm_bindgen::prelude::*;

// ===== 导入 JS 函数 =====
#[wasm_bindgen]
extern "C" {
    // console.log
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);

    // console.error
    #[wasm_bindgen(js_namespace = console, js_name = error)]
    fn console_error(s: &str);

    // alert
    fn alert(s: &str);

    // Math.random
    #[wasm_bindgen(js_namespace = Math)]
    fn random() -> f64;

    // Date.now
    #[wasm_bindgen(js_namespace = Date, js_name = now)]
    fn date_now() -> f64;

    // performance.now
    #[wasm_bindgen(js_namespace = performance, js_name = now)]
    fn performance_now() -> f64;
}

// ===== 使用导入的函数 =====
#[wasm_bindgen]
pub fn demo_js_calls() {
    log("Hello from Rust!");
    console_error("This is an error message");

    let rand = random();
    log(&format!("Random number: {:.4}", rand));

    let timestamp = date_now();
    log(&format!("Timestamp: {}", timestamp));
}

#[wasm_bindgen]
pub fn show_alert(message: &str) {
    alert(message);
}

#[wasm_bindgen]
pub fn get_random() -> f64 {
    random()
}

// ===== 性能测试 =====
#[wasm_bindgen]
pub fn benchmark_fibonacci(n: u32, iterations: u32) -> f64 {
    let start = performance_now();

    for _ in 0..iterations {
        let _ = fibonacci(n);
    }

    let end = performance_now();
    end - start
}

fn fibonacci(n: u32) -> u64 {
    match n {
        0 => 0,
        1 => 1,
        _ => {
            let mut a = 0u64;
            let mut b = 1u64;
            for _ in 2..=n {
                let temp = a + b;
                a = b;
                b = temp;
            }
            b
        }
    }
}

// ===== 使用 web-sys 操作 DOM =====
use web_sys::{Document, Element, Window};

fn get_window() -> Window {
    web_sys::window().expect("no global window")
}

fn get_document() -> Document {
    get_window().document().expect("no document")
}

#[wasm_bindgen]
pub fn create_element(tag: &str, text: &str) -> Result<Element, JsValue> {
    let document = get_document();
    let element = document.create_element(tag)?;
    element.set_text_content(Some(text));
    Ok(element)
}

#[wasm_bindgen]
pub fn append_to_body(element: &Element) -> Result<(), JsValue> {
    let body = get_document().body().expect("no body");
    body.append_child(element)?;
    Ok(())
}

#[wasm_bindgen]
pub fn set_element_style(element: &Element, property: &str, value: &str) -> Result<(), JsValue> {
    let style = element.get_attribute("style").unwrap_or_default();
    let new_style = format!("{} {}: {};", style, property, value);
    element.set_attribute("style", &new_style)?;
    Ok(())
}
```

**Cargo.toml 配置：**

```toml
[dependencies]
wasm-bindgen = "0.2"

[dependencies.web-sys]
version = "0.3"
features = [
    "console",
    "Window",
    "Document",
    "Element",
    "HtmlElement",
]
```

**JavaScript 侧代码：**

```javascript
import init, {
    demo_js_calls,
    show_alert,
    get_random,
    benchmark_fibonacci,
    create_element,
    append_to_body,
    set_element_style
} from './pkg/my_wasm.js';

async function main() {
    await init();

    // ===== 调用 JS 函数 =====
    console.log('=== 调用 JS 函数 ===');
    demo_js_calls();  // 会在控制台输出

    console.log('Random from WASM:', get_random());

    // 可选：显示 alert
    // show_alert("Hello from WASM!");

    // ===== 性能测试 =====
    console.log('\n=== 性能测试 ===');
    const time = benchmark_fibonacci(30, 1000);
    console.log(`fibonacci(30) x 1000 次耗时: ${time.toFixed(2)}ms`);

    // ===== DOM 操作 =====
    console.log('\n=== DOM 操作 ===');
    const div = create_element('div', 'Created by Rust!');
    set_element_style(div, 'color', 'blue');
    set_element_style(div, 'font-size', '24px');
    set_element_style(div, 'padding', '10px');
    append_to_body(div);
    console.log('元素已添加到 body');
}

main();
```

---

### 示例4：错误处理

**Rust 侧代码（lib.rs）：**

```rust
use wasm_bindgen::prelude::*;

// ===== Result 返回错误 =====
#[wasm_bindgen]
pub fn divide(a: f64, b: f64) -> Result<f64, JsValue> {
    if b == 0.0 {
        Err(JsValue::from_str("Cannot divide by zero"))
    } else {
        Ok(a / b)
    }
}

#[wasm_bindgen]
pub fn parse_int(s: &str) -> Result<i32, JsValue> {
    s.parse::<i32>()
        .map_err(|e| JsValue::from_str(&format!("Parse error: {}", e)))
}

#[wasm_bindgen]
pub fn validate_email(email: &str) -> Result<bool, JsValue> {
    if email.is_empty() {
        return Err(JsValue::from_str("Email cannot be empty"));
    }

    if !email.contains('@') {
        return Err(JsValue::from_str("Invalid email: missing @"));
    }

    let parts: Vec<&str> = email.split('@').collect();
    if parts.len() != 2 || parts[0].is_empty() || parts[1].is_empty() {
        return Err(JsValue::from_str("Invalid email format"));
    }

    if !parts[1].contains('.') {
        return Err(JsValue::from_str("Invalid domain: missing ."));
    }

    Ok(true)
}

// ===== Option 返回可空值 =====
#[wasm_bindgen]
pub fn find_first_positive(numbers: &[i32]) -> Option<i32> {
    numbers.iter().find(|&&n| n > 0).copied()
}

#[wasm_bindgen]
pub fn get_element_at(arr: &[i32], index: usize) -> Option<i32> {
    arr.get(index).copied()
}

// ===== 自定义错误类型 =====
#[wasm_bindgen]
pub struct ValidationResult {
    success: bool,
    message: String,
}

#[wasm_bindgen]
impl ValidationResult {
    #[wasm_bindgen(getter)]
    pub fn success(&self) -> bool {
        self.success
    }

    #[wasm_bindgen(getter)]
    pub fn message(&self) -> String {
        self.message.clone()
    }
}

#[wasm_bindgen]
pub fn validate_password(password: &str) -> ValidationResult {
    if password.len() < 8 {
        return ValidationResult {
            success: false,
            message: "Password must be at least 8 characters".to_string(),
        };
    }

    let has_uppercase = password.chars().any(|c| c.is_uppercase());
    let has_lowercase = password.chars().any(|c| c.is_lowercase());
    let has_digit = password.chars().any(|c| c.is_numeric());

    if !has_uppercase {
        return ValidationResult {
            success: false,
            message: "Password must contain at least one uppercase letter".to_string(),
        };
    }

    if !has_lowercase {
        return ValidationResult {
            success: false,
            message: "Password must contain at least one lowercase letter".to_string(),
        };
    }

    if !has_digit {
        return ValidationResult {
            success: false,
            message: "Password must contain at least one digit".to_string(),
        };
    }

    ValidationResult {
        success: true,
        message: "Password is valid".to_string(),
    }
}
```

**JavaScript 侧代码：**

```javascript
import init, {
    divide,
    parse_int,
    validate_email,
    find_first_positive,
    get_element_at,
    validate_password
} from './pkg/my_wasm.js';

async function main() {
    await init();

    // ===== Result 错误处理 =====
    console.log('=== Result 错误处理 ===');

    try {
        console.log('10 / 2 =', divide(10, 2));  // 5
        console.log('10 / 0 =', divide(10, 0));  // 抛出异常
    } catch (e) {
        console.error('除法错误:', e);
    }

    try {
        console.log('parse "42" =', parse_int("42"));   // 42
        console.log('parse "abc" =', parse_int("abc")); // 抛出异常
    } catch (e) {
        console.error('解析错误:', e);
    }

    try {
        console.log('validate "test@example.com" =', validate_email("test@example.com")); // true
        console.log('validate "invalid" =', validate_email("invalid")); // 抛出异常
    } catch (e) {
        console.error('邮箱验证错误:', e);
    }

    // ===== Option 可空值 =====
    console.log('\n=== Option 可空值 ===');

    const numbers = new Int32Array([-1, -2, 3, 4, 5]);
    const firstPositive = find_first_positive(numbers);
    console.log('第一个正数:', firstPositive);  // 3

    const noPositive = find_first_positive(new Int32Array([-1, -2, -3]));
    console.log('没有正数:', noPositive);  // undefined

    const arr = new Int32Array([10, 20, 30]);
    console.log('索引 1:', get_element_at(arr, 1));  // 20
    console.log('索引 10:', get_element_at(arr, 10)); // undefined

    // ===== 自定义验证结果 =====
    console.log('\n=== 密码验证 ===');

    const testPasswords = ['abc', 'abcdefgh', 'Abcdefgh', 'Abcdefg1'];

    for (const pwd of testPasswords) {
        const result = validate_password(pwd);
        console.log(`"${pwd}": ${result.success ? '✅' : '❌'} ${result.message}`);
        result.free();  // 释放内存
    }
}

main();
```

**运行输出：**
```
=== Result 错误处理 ===
10 / 2 = 5
除法错误: Cannot divide by zero
parse "42" = 42
解析错误: Parse error: invalid digit found in string
validate "test@example.com" = true
邮箱验证错误: Invalid email: missing @

=== Option 可空值 ===
第一个正数: 3
没有正数: undefined
索引 1: 20
索引 10: undefined

=== 密码验证 ===
"abc": ❌ Password must be at least 8 characters
"abcdefgh": ❌ Password must contain at least one uppercase letter
"Abcdefgh": ❌ Password must contain at least one digit
"Abcdefg1": ✅ Password is valid
```

---

## 【面试必问】

### 问题1："wasm_bindgen 是什么？它解决了什么问题？"

**普通回答（❌ 不出彩）：**
> "wasm_bindgen 是一个让 Rust 和 JavaScript 交互的工具，可以导出 Rust 函数。"

**出彩回答（✅ 推荐）：**

> **wasm_bindgen 是 Rust 和 JavaScript 之间的桥梁，解决了三个核心问题：**
>
> **1. 类型系统不匹配：**
> - WebAssembly 只原生支持 4 种数值类型（i32, i64, f32, f64）
> - 但实际开发需要字符串、数组、对象等复杂类型
> - wasm_bindgen 自动生成类型转换代码
>
> **2. 内存模型不同：**
> - JS 使用垃圾回收
> - WASM 有自己的线性内存
> - wasm_bindgen 处理内存指针传递和生命周期管理
>
> **3. API 调用障碍：**
> - Rust 代码无法直接调用 DOM API
> - wasm_bindgen 配合 web-sys 提供 Web API 绑定
>
> **工作原理示例：**
>
> ```rust
> #[wasm_bindgen]
> pub fn greet(name: &str) -> String {
>     format!("Hello, {}!", name)
> }
> ```
>
> wasm_bindgen 在背后做的事：
> 1. JS 调用时，把 JS 字符串复制到 WASM 内存
> 2. 传递内存地址和长度给 Rust 函数
> 3. Rust 函数返回时，把结果字符串地址传回 JS
> 4. 生成的胶水代码在 JS 端读取 WASM 内存，构造 JS 字符串
>
> **实际价值：**
> 开发者只需写正常的 Rust 代码，加上 `#[wasm_bindgen]` 宏，就能在 JS 中直接调用，无需手动处理底层细节。

**为什么这个回答出彩？**
1. ✅ 分三点清晰说明问题
2. ✅ 解释了背后的工作原理
3. ✅ 有代码示例
4. ✅ 总结了实际价值

---

### 问题2："wasm_bindgen 中如何处理字符串和数组？有什么性能考虑？"

**普通回答（❌ 不出彩）：**
> "字符串用 String 和 &str，数组用 Vec 和切片。"

**出彩回答（✅ 推荐）：**

> **字符串和数组在 wasm_bindgen 中有不同的传递方式，需要根据场景选择：**
>
> **字符串传递（有复制开销）：**
>
> | 类型 | 方向 | 行为 |
> |------|------|------|
> | `&str` | JS → Rust | 从 JS 复制到 WASM 内存 |
> | `String` | Rust → JS | 从 WASM 复制到 JS 堆 |
>
> ```rust
> #[wasm_bindgen]
> pub fn process(input: &str) -> String {  // 复制两次
>     input.to_uppercase()
> }
> ```
>
> **数组传递（可零拷贝）：**
>
> | 类型 | 方向 | 行为 |
> |------|------|------|
> | `&[u8]` | JS → Rust | **零拷贝**，直接读 JS 内存 |
> | `Vec<u8>` | Rust → JS | 所有权转移 |
>
> ```rust
> #[wasm_bindgen]
> pub fn sum(data: &[i32]) -> i64 {  // 零拷贝！
>     data.iter().map(|&x| x as i64).sum()
> }
> ```
>
> **性能建议：**
>
> 1. **优先使用数值类型**：i32, f64 直接传递，无开销
>
> 2. **大数据用切片借用**：
>    ```rust
>    // ✅ 推荐：零拷贝
>    pub fn process(data: &[u8]) { ... }
>
>    // ❌ 避免：会复制整个数组
>    pub fn process(data: Vec<u8>) { ... }
>    ```
>
> 3. **字符串处理考虑用字节数组**：
>    ```rust
>    // 如果数据本身是 UTF-8，可以用 &[u8] 传递
>    // 在 Rust 中转换为 &str
>    let text = std::str::from_utf8(data)?;
>    ```
>
> 4. **结构体保持在 WASM 侧**：
>    - 大对象不要频繁跨边界传递
>    - 让 JS 持有引用，调用方法时再传递小参数

**为什么这个回答出彩？**
1. ✅ 区分了字符串和数组的不同行为
2. ✅ 用表格清晰对比
3. ✅ 有具体代码示例
4. ✅ 给出实用的性能优化建议

---

## 【化骨绵掌】

将 wasm_bindgen 拆成 **10 个 2 分钟知识卡片**：

---

### 卡片1：wasm_bindgen 是什么 🔌

**一句话：** wasm_bindgen 是 Rust 和 JavaScript 之间的自动翻译器。

**核心功能：**
- 导出 Rust 函数/类型给 JS 使用
- 导入 JS 函数给 Rust 调用
- 自动处理类型转换

**最简示例：**
```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

```javascript
import { add } from './pkg/my_wasm.js';
console.log(add(2, 3));  // 5
```

---

### 卡片2：导出函数 📤

**一句话：** 用 `#[wasm_bindgen]` 标记函数，就能从 JS 调用。

**代码：**
```rust
#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

#[wasm_bindgen]
pub fn sum(numbers: &[i32]) -> i32 {
    numbers.iter().sum()
}
```

**规则：**
- 函数必须是 `pub`
- 参数和返回值必须是 wasm_bindgen 支持的类型
- 函数名会原样导出到 JS

---

### 卡片3：导出结构体 📦

**一句话：** 结构体 + impl 块都要加 `#[wasm_bindgen]`。

**代码：**
```rust
#[wasm_bindgen]
pub struct Counter {
    value: i32,
}

#[wasm_bindgen]
impl Counter {
    #[wasm_bindgen(constructor)]  // JS 中用 new Counter()
    pub fn new() -> Counter {
        Counter { value: 0 }
    }

    pub fn increment(&mut self) {
        self.value += 1;
    }

    pub fn get(&self) -> i32 {
        self.value
    }
}
```

**注意：** JS 中用完要调用 `.free()` 释放内存。

---

### 卡片4：Getter 和 Setter 🔧

**一句话：** 用属性标记生成 JS 风格的 getter/setter。

**代码：**
```rust
#[wasm_bindgen]
pub struct Point {
    x: f64,
    y: f64,
}

#[wasm_bindgen]
impl Point {
    #[wasm_bindgen(getter)]
    pub fn x(&self) -> f64 { self.x }

    #[wasm_bindgen(setter)]
    pub fn set_x(&mut self, x: f64) { self.x = x; }
}
```

```javascript
const p = new Point(1, 2);
console.log(p.x);  // getter
p.x = 10;          // setter
```

---

### 卡片5：导入 JS 函数 📥

**一句话：** 用 `extern "C"` 块声明要从 JS 导入的函数。

**代码：**
```rust
#[wasm_bindgen]
extern "C" {
    // console.log
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);

    // Math.random
    #[wasm_bindgen(js_namespace = Math)]
    fn random() -> f64;

    // 全局函数
    fn alert(s: &str);
}
```

**使用：**
```rust
pub fn demo() {
    log("Hello!");
    let r = random();
}
```

---

### 卡片6：类型转换规则 🔄

**一句话：** 不同类型有不同的传递方式和性能特点。

| Rust 类型 | JS 类型 | 传递方式 |
|-----------|---------|----------|
| `i32/f64` | `number` | 直接（最快）|
| `&str` | `string` | 复制 |
| `&[u8]` | `Uint8Array` | 零拷贝 |
| `Vec<T>` | `Array` | 所有权转移 |
| 结构体 | 对象 | 内存指针 |

**性能原则：** 优先用数值 > 切片借用 > Vec 转移。

---

### 卡片7：错误处理 ⚠️

**一句话：** 用 `Result<T, JsValue>` 返回可能失败的结果。

**代码：**
```rust
#[wasm_bindgen]
pub fn divide(a: f64, b: f64) -> Result<f64, JsValue> {
    if b == 0.0 {
        Err(JsValue::from_str("Division by zero"))
    } else {
        Ok(a / b)
    }
}
```

```javascript
try {
    const result = divide(10, 0);
} catch (e) {
    console.error(e);  // "Division by zero"
}
```

---

### 卡片8：Option 处理 ❓

**一句话：** `Option<T>` 映射为 JS 的 `T | undefined`。

**代码：**
```rust
#[wasm_bindgen]
pub fn find_max(arr: &[i32]) -> Option<i32> {
    arr.iter().max().copied()
}
```

```javascript
const max = find_max(new Int32Array([1, 2, 3]));
console.log(max);  // 3

const noMax = find_max(new Int32Array([]));
console.log(noMax);  // undefined
```

---

### 卡片9：web-sys 和 js-sys 📚

**一句话：** web-sys 提供 Web API，js-sys 提供 JS 内置对象。

**web-sys 示例：**
```rust
use web_sys::console;

pub fn log_message() {
    console::log_1(&"Hello".into());
}
```

**js-sys 示例：**
```rust
use js_sys::{Math, Date};

pub fn demo() {
    let random = Math::random();
    let now = Date::now();
}
```

**Cargo.toml：**
```toml
[dependencies.web-sys]
version = "0.3"
features = ["console", "Window", "Document"]
```

---

### 卡片10：最佳实践总结 🎯

**一句话：** 遵循这些原则写出高效的 WASM 代码。

**性能原则：**
1. 减少跨边界调用次数
2. 大数据用切片（`&[u8]`）零拷贝
3. 结构体保持在 WASM 侧

**代码组织：**
```rust
// ✅ 好：批量处理
#[wasm_bindgen]
pub fn process_all(data: &mut [u8]) {
    for x in data.iter_mut() { *x *= 2; }
}

// ❌ 差：逐个调用
#[wasm_bindgen]
pub fn process_one(x: u8) -> u8 { x * 2 }
```

**内存管理：**
- 结构体用完调用 `.free()`
- 返回 Vec 时所有权转给 JS

---

## 【一句话总结】

**wasm_bindgen 是连接 Rust 与 JavaScript 的桥梁，通过 `#[wasm_bindgen]` 宏自动生成类型转换和内存管理的胶水代码，让开发者能用自然的 Rust 代码与 Web 平台无缝交互，是 Rust WebAssembly 开发的核心工具。**

---

## 学习检查清单

完成本知识点学习后，你应该能够：

- [ ] 使用 `#[wasm_bindgen]` 导出函数和结构体
- [ ] 理解不同类型的传递方式（直接、复制、零拷贝、指针）
- [ ] 使用 `extern "C"` 块导入 JS 函数
- [ ] 使用 `Result` 和 `Option` 处理错误和可空值
- [ ] 为结构体添加 constructor、getter、setter
- [ ] 使用 web-sys 和 js-sys 调用 Web API
- [ ] 理解内存管理（何时需要调用 .free()）

---

## 下一步学习

掌握 wasm_bindgen 宏后，建议继续学习：

1. **Result 与 Option** - 深入学习 Rust 的错误处理机制
2. **线性内存** - 理解 WASM 的内存模型
3. **wasm-pack** - 学习构建和发布 WASM 包

---

## 快速参考卡

```rust
// ===== 导出 =====
#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 { a + b }

#[wasm_bindgen]
pub struct MyStruct { value: i32 }

#[wasm_bindgen]
impl MyStruct {
    #[wasm_bindgen(constructor)]
    pub fn new() -> MyStruct { ... }

    #[wasm_bindgen(getter)]
    pub fn value(&self) -> i32 { ... }

    #[wasm_bindgen(setter)]
    pub fn set_value(&mut self, v: i32) { ... }
}

// ===== 导入 =====
#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);

    #[wasm_bindgen(js_namespace = Math)]
    fn random() -> f64;
}

// ===== 错误处理 =====
#[wasm_bindgen]
pub fn fallible() -> Result<i32, JsValue> {
    Ok(42)
    // or Err(JsValue::from_str("error"))
}

// ===== Option =====
#[wasm_bindgen]
pub fn maybe() -> Option<i32> {
    Some(42)
    // or None (JS 端为 undefined)
}
```

---

## 属性参数速查表

| 属性 | 作用 | 示例 |
|------|------|------|
| `constructor` | 标记构造函数 | `#[wasm_bindgen(constructor)]` |
| `getter` | 生成 getter | `#[wasm_bindgen(getter)]` |
| `setter` | 生成 setter | `#[wasm_bindgen(setter)]` |
| `js_name` | 自定义 JS 名称 | `#[wasm_bindgen(js_name = foo)]` |
| `js_namespace` | 指定 JS 命名空间 | `#[wasm_bindgen(js_namespace = console)]` |
| `module` | 从模块导入 | `#[wasm_bindgen(module = "/js/utils.js")]` |
| `catch` | 捕获 JS 异常 | `#[wasm_bindgen(catch)]` |
| `readonly` | 只读属性 | `#[wasm_bindgen(readonly)]` |

---

**版本：** v1.0
**创建日期：** 2025-01-08
**分类：** 02_Rust基础
