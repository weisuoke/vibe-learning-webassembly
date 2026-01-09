# Result 与 Option

> WebAssembly 学习 - Rust 基础 - 知识点 04

---

## 【30字核心】

**Result 和 Option 是 Rust 处理错误和空值的核心类型，通过编译时检查强制开发者处理所有可能的失败情况，避免运行时崩溃。**

---

## 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是用类比或经验推断。

### Result 与 Option 的第一性原理 🎯

#### 1. 最基础的定义

**Option = 值可能存在，也可能不存在**

```rust
enum Option<T> {
    Some(T),  // 有值
    None,     // 无值
}
```

**Result = 操作可能成功，也可能失败**

```rust
enum Result<T, E> {
    Ok(T),    // 成功，包含结果
    Err(E),   // 失败，包含错误信息
}
```

仅此而已！没有更基础的了。

#### 2. 为什么需要 Option 和 Result？

**核心问题：如何安全地处理"不确定性"？**

程序中充满不确定性：
- 查找可能找不到
- 除法可能除以零
- 文件可能不存在
- 网络可能超时

**其他语言的处理方式：**

| 语言 | 空值处理 | 错误处理 | 问题 |
|------|----------|----------|------|
| JavaScript | `null/undefined` | `try/catch` | 容易忘记检查，运行时崩溃 |
| Java | `null` | Exception | NullPointerException |
| Go | 零值 | 多返回值 | 容易忽略 error |
| **Rust** | **Option** | **Result** | **编译时强制处理** |

**Rust 的创新：用类型系统强制处理不确定性**

```rust
// 编译器强制你处理 Option
let value: Option<i32> = find_number();
// 不能直接用 value，必须先检查

let result: Result<i32, Error> = parse_number("42");
// 不能直接用 result，必须先处理可能的错误
```

#### 3. Option 和 Result 的三层价值

##### 价值1：编译时安全

```rust
fn find_user(id: i32) -> Option<User> { ... }

let user = find_user(123);
// user.name  // ❌ 编译错误！必须先处理 Option

// 必须这样用：
if let Some(u) = user {
    println!("{}", u.name);  // ✅ 安全
}
```

##### 价值2：明确的语义

```rust
// Option 明确表示"可能没有"
fn get_first_element(arr: &[i32]) -> Option<i32> {
    arr.first().copied()  // 明确：数组可能为空
}

// Result 明确表示"可能失败"
fn parse_number(s: &str) -> Result<i32, ParseIntError> {
    s.parse()  // 明确：解析可能失败
}
```

##### 价值3：组合处理

```rust
// 链式处理
let result = get_config()          // Option<Config>
    .and_then(|c| c.get_database())  // Option<Database>
    .and_then(|d| d.get_connection()) // Option<Connection>
    .map(|c| c.query());             // Option<QueryResult>
```

#### 4. 从第一性原理推导 WebAssembly 应用

**推理链：**

```
1. WASM 函数可能失败（解析错误、内存不足、无效输入）
   ↓
2. JS 需要知道调用是否成功
   ↓
3. 用 Result 明确表示成功/失败
   ↓
4. wasm_bindgen 把 Result<T, JsValue> 转为 JS 的 try/catch
   ↓
5. JS 代码可以用熟悉的方式处理错误
```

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

#### 5. 一句话总结第一性原理

**Option 和 Result 是 Rust 类型化处理不确定性的方式，通过枚举类型把"可能没有"和"可能失败"编码进类型系统，让编译器强制开发者处理所有边缘情况，从而在编译时消除一大类运行时错误。**

---

## 【3个核心概念】

### 核心概念1：Option<T> - 可空值处理 ❓

**Option 表示一个值可能存在（Some），也可能不存在（None）。**

```rust
fn main() {
    // ===== 1. 创建 Option =====
    let some_number: Option<i32> = Some(42);
    let no_number: Option<i32> = None;

    // ===== 2. 使用 match 处理 =====
    match some_number {
        Some(n) => println!("Got number: {}", n),
        None => println!("No number"),
    }

    // ===== 3. 使用 if let 处理（简洁版）=====
    if let Some(n) = some_number {
        println!("Number is: {}", n);
    }

    // ===== 4. unwrap 系列方法 =====
    let value = some_number.unwrap();           // 有值返回，无值 panic
    let value = some_number.unwrap_or(0);       // 有值返回，无值返回默认值
    let value = some_number.unwrap_or_default(); // 有值返回，无值返回类型默认值
    let value = some_number.expect("Should have number"); // 有值返回，无值 panic 并显示消息

    // ===== 5. 实际使用场景 =====
    let numbers = vec![1, 2, 3, 4, 5];

    // Vec::get 返回 Option
    let first: Option<&i32> = numbers.get(0);  // Some(&1)
    let tenth: Option<&i32> = numbers.get(10); // None

    // Iterator::find 返回 Option
    let even: Option<&i32> = numbers.iter().find(|&&x| x % 2 == 0);  // Some(&2)

    // HashMap::get 返回 Option
    use std::collections::HashMap;
    let mut map = HashMap::new();
    map.insert("key", "value");
    let value: Option<&&str> = map.get("key");      // Some(&"value")
    let missing: Option<&&str> = map.get("missing"); // None
}
```

**Option 常用方法：**

| 方法 | 作用 | 示例 |
|------|------|------|
| `is_some()` | 检查是否有值 | `opt.is_some()` |
| `is_none()` | 检查是否无值 | `opt.is_none()` |
| `unwrap()` | 取出值，无值则 panic | `opt.unwrap()` |
| `unwrap_or(default)` | 取出值，无值返回默认 | `opt.unwrap_or(0)` |
| `unwrap_or_else(f)` | 取出值，无值调用函数 | `opt.unwrap_or_else(\|\| compute())` |
| `map(f)` | 转换内部值 | `opt.map(\|x\| x * 2)` |
| `and_then(f)` | 链式处理 | `opt.and_then(\|x\| some_fn(x))` |
| `ok_or(e)` | 转为 Result | `opt.ok_or("error")` |

**在 WebAssembly 实战中的应用：**

```rust
use wasm_bindgen::prelude::*;

// Option 在 WASM 中映射为 T | undefined
#[wasm_bindgen]
pub fn find_first_positive(numbers: &[i32]) -> Option<i32> {
    numbers.iter().find(|&&x| x > 0).copied()
}

#[wasm_bindgen]
pub fn safe_get(arr: &[i32], index: usize) -> Option<i32> {
    arr.get(index).copied()
}

#[wasm_bindgen]
pub fn parse_optional(s: &str) -> Option<i32> {
    s.parse().ok()  // 把 Result 转为 Option，丢弃错误信息
}
```

```javascript
const first = find_first_positive(new Int32Array([-1, -2, 3, 4]));
console.log(first);  // 3

const missing = find_first_positive(new Int32Array([-1, -2, -3]));
console.log(missing);  // undefined

// JS 端处理
if (first !== undefined) {
    console.log("Found:", first);
}
```

---

### 核心概念2：Result<T, E> - 错误处理 ⚠️

**Result 表示操作可能成功（Ok），也可能失败（Err）。**

```rust
use std::num::ParseIntError;

fn main() {
    // ===== 1. 创建 Result =====
    let success: Result<i32, &str> = Ok(42);
    let failure: Result<i32, &str> = Err("something went wrong");

    // ===== 2. 使用 match 处理 =====
    match success {
        Ok(value) => println!("Success: {}", value),
        Err(e) => println!("Error: {}", e),
    }

    // ===== 3. 使用 if let 处理 =====
    if let Ok(value) = success {
        println!("Got value: {}", value);
    }

    if let Err(e) = failure {
        println!("Got error: {}", e);
    }

    // ===== 4. unwrap 系列方法 =====
    let value = success.unwrap();              // 成功返回值，失败 panic
    let value = success.unwrap_or(0);          // 成功返回值，失败返回默认
    let value = success.expect("Should work"); // 成功返回值，失败 panic 并显示消息

    // ===== 5. 错误转换 =====
    let result: Result<i32, ParseIntError> = "42".parse();
    let mapped: Result<i32, String> = result.map_err(|e| e.to_string());

    // ===== 6. 链式处理 =====
    let result = "42"
        .parse::<i32>()           // Result<i32, ParseIntError>
        .map(|n| n * 2)           // Result<i32, ParseIntError>
        .map_err(|e| e.to_string()); // Result<i32, String>
}

// ===== 7. ? 操作符 =====
fn parse_and_double(s: &str) -> Result<i32, ParseIntError> {
    let number = s.parse::<i32>()?;  // 如果失败，提前返回错误
    Ok(number * 2)
}

// 等价于：
fn parse_and_double_verbose(s: &str) -> Result<i32, ParseIntError> {
    let number = match s.parse::<i32>() {
        Ok(n) => n,
        Err(e) => return Err(e),
    };
    Ok(number * 2)
}
```

**Result 常用方法：**

| 方法 | 作用 | 示例 |
|------|------|------|
| `is_ok()` | 检查是否成功 | `result.is_ok()` |
| `is_err()` | 检查是否失败 | `result.is_err()` |
| `ok()` | 转为 Option（丢弃错误） | `result.ok()` |
| `err()` | 获取错误的 Option | `result.err()` |
| `map(f)` | 转换成功值 | `result.map(\|x\| x * 2)` |
| `map_err(f)` | 转换错误值 | `result.map_err(\|e\| e.to_string())` |
| `and_then(f)` | 链式处理 | `result.and_then(\|x\| another_fn(x))` |
| `unwrap_or_else(f)` | 成功返回值，失败调用函数 | `result.unwrap_or_else(\|e\| handle(e))` |

**在 WebAssembly 实战中的应用：**

```rust
use wasm_bindgen::prelude::*;

// Result<T, JsValue> 会转为 JS 的异常
#[wasm_bindgen]
pub fn divide(a: f64, b: f64) -> Result<f64, JsValue> {
    if b == 0.0 {
        Err(JsValue::from_str("Cannot divide by zero"))
    } else {
        Ok(a / b)
    }
}

#[wasm_bindgen]
pub fn parse_number(s: &str) -> Result<i32, JsValue> {
    s.parse::<i32>()
        .map_err(|e| JsValue::from_str(&format!("Parse error: {}", e)))
}

#[wasm_bindgen]
pub fn validate_age(age: i32) -> Result<i32, JsValue> {
    if age < 0 {
        Err(JsValue::from_str("Age cannot be negative"))
    } else if age > 150 {
        Err(JsValue::from_str("Age seems unrealistic"))
    } else {
        Ok(age)
    }
}
```

```javascript
// JS 端用 try/catch 处理
try {
    const result = divide(10, 0);
} catch (e) {
    console.error("Error:", e);  // "Cannot divide by zero"
}

try {
    const num = parse_number("abc");
} catch (e) {
    console.error("Parse error:", e);
}
```

---

### 核心概念3：? 操作符 - 错误传播 ⬆️

**? 操作符简化错误处理，自动传播错误。**

```rust
use std::fs::File;
use std::io::{self, Read};

// ===== 不使用 ? 的繁琐写法 =====
fn read_file_verbose(path: &str) -> Result<String, io::Error> {
    let file = match File::open(path) {
        Ok(f) => f,
        Err(e) => return Err(e),
    };

    let mut contents = String::new();
    match file.read_to_string(&mut contents) {
        Ok(_) => Ok(contents),
        Err(e) => Err(e),
    }
}

// ===== 使用 ? 的简洁写法 =====
fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // 失败则提前返回
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;  // 失败则提前返回
    Ok(contents)
}

// ===== 更简洁的链式写法 =====
fn read_file_chain(path: &str) -> Result<String, io::Error> {
    let mut contents = String::new();
    File::open(path)?.read_to_string(&mut contents)?;
    Ok(contents)
}

// ===== ? 也可用于 Option（返回 Option 的函数中）=====
fn get_first_char(s: &str) -> Option<char> {
    let first = s.chars().next()?;  // None 则提前返回
    Some(first)
}

fn get_nested_value(map: &std::collections::HashMap<String, HashMap<String, i32>>,
                    key1: &str, key2: &str) -> Option<i32> {
    let inner = map.get(key1)?;  // None 则返回
    let value = inner.get(key2)?;  // None 则返回
    Some(*value)
}
```

**? 操作符的工作原理：**

```rust
// 这段代码：
let value = some_result?;

// 等价于：
let value = match some_result {
    Ok(v) => v,
    Err(e) => return Err(e.into()),  // 注意 .into()，可以转换错误类型
};
```

**在 WebAssembly 实战中的应用：**

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn process_data(input: &str) -> Result<String, JsValue> {
    // 使用 ? 简化错误处理
    let number: i32 = input
        .parse()
        .map_err(|e: std::num::ParseIntError| JsValue::from_str(&e.to_string()))?;

    let doubled = number
        .checked_mul(2)
        .ok_or_else(|| JsValue::from_str("Overflow"))?;

    Ok(format!("Result: {}", doubled))
}

// 内部函数可以使用自定义错误类型
fn internal_process(s: &str) -> Result<i32, ProcessError> {
    let trimmed = s.trim();
    if trimmed.is_empty() {
        return Err(ProcessError::EmptyInput);
    }

    let number: i32 = trimmed.parse()?;  // ParseIntError 自动转换
    Ok(number * 2)
}

#[derive(Debug)]
enum ProcessError {
    EmptyInput,
    ParseError(std::num::ParseIntError),
}

impl From<std::num::ParseIntError> for ProcessError {
    fn from(e: std::num::ParseIntError) -> Self {
        ProcessError::ParseError(e)
    }
}
```

---

### 扩展：组合处理方法 🔗

**Option 和 Result 都支持函数式的链式处理。**

```rust
fn main() {
    // ===== Option 链式处理 =====
    let numbers = vec![1, 2, 3, 4, 5];

    // map: 转换内部值
    let doubled: Option<i32> = numbers.first().map(|&x| x * 2);  // Some(2)

    // and_then: 链式调用返回 Option 的函数
    let result: Option<i32> = numbers.first()
        .and_then(|&x| if x > 0 { Some(x * 2) } else { None });

    // or_else: 提供备选
    let value: Option<i32> = None.or_else(|| Some(42));  // Some(42)

    // filter: 条件过滤
    let even: Option<&i32> = numbers.first().filter(|&&x| x % 2 == 0);  // None

    // ===== Result 链式处理 =====
    let parse_result: Result<i32, _> = "42".parse();

    // map: 转换成功值
    let doubled: Result<i32, _> = parse_result.map(|x| x * 2);  // Ok(84)

    // map_err: 转换错误值
    let with_string_error: Result<i32, String> =
        "abc".parse::<i32>().map_err(|e| format!("Error: {}", e));

    // and_then: 链式调用返回 Result 的函数
    let result: Result<i32, _> = "42".parse::<i32>()
        .and_then(|x| if x > 0 { Ok(x * 2) } else { Err("must be positive".into()) });

    // ===== 实用组合模式 =====

    // 1. 转换 Option 为 Result
    let opt: Option<i32> = Some(42);
    let result: Result<i32, &str> = opt.ok_or("No value");

    // 2. 转换 Result 为 Option
    let result: Result<i32, _> = "42".parse();
    let opt: Option<i32> = result.ok();  // 丢弃错误信息

    // 3. 收集多个 Result
    let strings = vec!["1", "2", "3"];
    let numbers: Result<Vec<i32>, _> = strings
        .iter()
        .map(|s| s.parse::<i32>())
        .collect();  // Ok(vec![1, 2, 3])

    // 4. 处理多个 Option
    let a: Option<i32> = Some(1);
    let b: Option<i32> = Some(2);
    let sum: Option<i32> = a.zip(b).map(|(x, y)| x + y);  // Some(3)
}
```

**在 WebAssembly 实战中的应用：**

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub struct Config {
    threshold: Option<f64>,
    max_iterations: Option<u32>,
    name: Option<String>,
}

#[wasm_bindgen]
impl Config {
    #[wasm_bindgen(constructor)]
    pub fn new() -> Config {
        Config {
            threshold: None,
            max_iterations: None,
            name: None,
        }
    }

    pub fn with_threshold(mut self, threshold: f64) -> Config {
        self.threshold = Some(threshold);
        self
    }

    pub fn with_max_iterations(mut self, max: u32) -> Config {
        self.max_iterations = Some(max);
        self
    }

    // 使用 Option 的组合方法
    pub fn get_threshold_or_default(&self) -> f64 {
        self.threshold.unwrap_or(0.5)
    }

    pub fn get_description(&self) -> String {
        self.name
            .as_ref()
            .map(|n| format!("Config: {}", n))
            .unwrap_or_else(|| "Unnamed Config".to_string())
    }
}

// 链式错误处理示例
#[wasm_bindgen]
pub fn process_config(json: &str) -> Result<String, JsValue> {
    // 模拟配置解析和处理
    let value: i32 = json
        .trim()
        .parse()
        .map_err(|e: std::num::ParseIntError| JsValue::from_str(&e.to_string()))?;

    let validated = if value > 0 && value < 100 {
        Ok(value)
    } else {
        Err(JsValue::from_str("Value must be between 1 and 99"))
    }?;

    Ok(format!("Processed value: {}", validated))
}
```

---

## 【最小可用】

掌握以下 **20% 的核心知识**，就能解决 **80% 的错误处理问题**：

### 4.1 基本模式匹配

```rust
// ===== Option 处理 =====
fn handle_option(opt: Option<i32>) {
    // 模式1: match 完整处理
    match opt {
        Some(value) => println!("Got: {}", value),
        None => println!("Nothing"),
    }

    // 模式2: if let 只关心有值的情况
    if let Some(value) = opt {
        println!("Got: {}", value);
    }

    // 模式3: 提供默认值
    let value = opt.unwrap_or(0);
}

// ===== Result 处理 =====
fn handle_result(result: Result<i32, String>) {
    // 模式1: match 完整处理
    match result {
        Ok(value) => println!("Success: {}", value),
        Err(e) => println!("Error: {}", e),
    }

    // 模式2: if let 只关心成功的情况
    if let Ok(value) = result {
        println!("Success: {}", value);
    }

    // 模式3: 提供默认值
    let value = result.unwrap_or(0);
}
```

### 4.2 ? 操作符使用

```rust
// 在返回 Result 的函数中使用 ?
fn process(input: &str) -> Result<i32, Box<dyn std::error::Error>> {
    let number: i32 = input.parse()?;  // 解析失败则提前返回
    let doubled = number.checked_mul(2).ok_or("overflow")?;  // Option 转 Result
    Ok(doubled)
}

// 在返回 Option 的函数中使用 ?
fn find_value(data: &[i32], index: usize) -> Option<i32> {
    let value = data.get(index)?;  // None 则提前返回
    Some(*value * 2)
}
```

### 4.3 WASM 中的错误处理

```rust
use wasm_bindgen::prelude::*;

// 返回 Result - 错误会转为 JS 异常
#[wasm_bindgen]
pub fn divide(a: f64, b: f64) -> Result<f64, JsValue> {
    if b == 0.0 {
        Err(JsValue::from_str("Division by zero"))
    } else {
        Ok(a / b)
    }
}

// 返回 Option - None 会转为 undefined
#[wasm_bindgen]
pub fn find_max(arr: &[i32]) -> Option<i32> {
    arr.iter().max().copied()
}
```

```javascript
// JS 端处理 Result
try {
    const result = divide(10, 0);
} catch (e) {
    console.error(e);  // "Division by zero"
}

// JS 端处理 Option
const max = find_max(new Int32Array([1, 2, 3]));
if (max !== undefined) {
    console.log("Max:", max);
}
```

### 4.4 常用转换

```rust
// Option -> Result
let opt: Option<i32> = Some(42);
let result: Result<i32, &str> = opt.ok_or("No value");

// Result -> Option
let result: Result<i32, _> = "42".parse();
let opt: Option<i32> = result.ok();  // 丢弃错误

// 解析字符串
let number: Result<i32, _> = "42".parse();

// 安全数组访问
let arr = [1, 2, 3];
let first: Option<&i32> = arr.get(0);
```

**这些知识足以：**
- 处理可能为空的返回值
- 处理可能失败的操作
- 在 WASM 和 JS 之间正确传递错误
- 使用 ? 简化错误传播

---

## 【1个类比】

### 类比1：Option = 快递盒子 📦

**日常类比（10岁小朋友能懂）：**

```
┌─────────────────────────────────────────┐
│                                         │
│   Option 就像一个快递盒子               │
│                                         │
│   Some(礼物) = 盒子里有东西             │
│   None = 空盒子                         │
│                                         │
│   打开前你不知道里面有没有东西！         │
│   所以必须先检查再使用                   │
│                                         │
└─────────────────────────────────────────┘
```

```rust
// 收到快递（可能有东西，可能是空的）
let package: Option<Gift> = receive_package();

// 必须先检查再使用
if let Some(gift) = package {
    println!("收到礼物: {:?}", gift);
} else {
    println!("盒子是空的");
}
```

---

### 类比2：Result = 考试成绩单 📝

**日常类比：**

```
┌─────────────────────────────────────────┐
│                                         │
│   Result 就像考试成绩单                  │
│                                         │
│   Ok(分数) = 考试通过，这是你的分数      │
│   Err(原因) = 考试没通过，这是原因       │
│                                         │
│   成绩单告诉你成功还是失败，以及详情     │
│                                         │
└─────────────────────────────────────────┘
```

```rust
// 参加考试（可能通过，可能失败）
let exam_result: Result<Score, FailReason> = take_exam();

match exam_result {
    Ok(score) => println!("通过了！分数: {}", score),
    Err(reason) => println!("没通过，原因: {:?}", reason),
}
```

---

### 类比3：前端类比（JavaScript 对比）💻

**前端开发者熟悉的概念：**

| Rust 概念 | JavaScript 对应 | 关键区别 |
|-----------|-----------------|----------|
| `Option<T>` | `T \| null \| undefined` | Rust 强制检查 |
| `None` | `null` / `undefined` | 明确的"无值" |
| `Some(value)` | 有值的变量 | 明确的"有值" |
| `Result<T, E>` | `try/catch` | Rust 在类型中表达 |
| `Ok(value)` | 正常返回 | 明确的"成功" |
| `Err(error)` | `throw` | 明确的"失败" |
| `?` 操作符 | `await`（某种程度） | 自动传播错误 |

**代码对比：**

```javascript
// JavaScript - 容易忘记检查 null
function findUser(id) {
    const user = database.get(id);  // 可能返回 null
    return user.name;  // 💥 如果 user 是 null 会崩溃
}

// JavaScript - try/catch 是运行时的
function parseNumber(s) {
    const num = parseInt(s);
    if (isNaN(num)) {
        throw new Error("Invalid number");
    }
    return num;
}
```

```rust
// Rust - 编译器强制检查
fn find_user(id: i32) -> Option<User> {
    database.get(id)
}

fn use_user() {
    let user = find_user(123);
    // user.name;  // ❌ 编译错误！必须先处理 Option

    if let Some(u) = user {
        println!("{}", u.name);  // ✅ 安全
    }
}

// Rust - 错误是类型的一部分
fn parse_number(s: &str) -> Result<i32, ParseError> {
    s.parse()
}
```

---

### 类比4：Option 和 Result 在 WASM 中 🔄

**前端类比：**

| Rust 类型 | JS 端表现 | 使用方式 |
|-----------|----------|----------|
| `Option<T>` | `T \| undefined` | 检查 `!== undefined` |
| `Result<T, JsValue>` | T 或抛异常 | `try/catch` |
| `Ok(value)` | 正常返回 | 直接使用 |
| `Err(msg)` | `throw` | catch 处理 |

```rust
// Rust 端
#[wasm_bindgen]
pub fn find_user(id: i32) -> Option<String> {
    if id > 0 { Some(format!("User_{}", id)) } else { None }
}

#[wasm_bindgen]
pub fn validate(value: i32) -> Result<i32, JsValue> {
    if value > 0 {
        Ok(value)
    } else {
        Err(JsValue::from_str("Value must be positive"))
    }
}
```

```javascript
// JS 端
// Option 处理
const user = find_user(123);
if (user !== undefined) {
    console.log("Found:", user);
} else {
    console.log("Not found");
}

// Result 处理
try {
    const validated = validate(-5);
    console.log("Valid:", validated);
} catch (e) {
    console.error("Invalid:", e);
}
```

---

### 类比总结表

| 概念 | 日常类比 | 前端类比 | WASM 应用 |
|------|----------|----------|-----------|
| `Option` | 快递盒子 | `T \| null` | `T \| undefined` |
| `Some(v)` | 盒子有东西 | 有值 | 有值 |
| `None` | 空盒子 | `null` | `undefined` |
| `Result` | 成绩单 | `try/catch` | try/catch |
| `Ok(v)` | 考试通过 | 正常返回 | 正常返回 |
| `Err(e)` | 考试失败 | `throw` | 抛异常 |
| `?` | 代理检查 | `await` | 自动传播 |

---

## 【反直觉点】

### 误区1：unwrap() 是正常的错误处理方式 ❌

**错误观点：**
> "处理 Option 和 Result 时直接用 unwrap() 就行了"

**为什么错？**

```rust
// ❌ 危险：如果值不存在会 panic
let value = some_option.unwrap();

// ❌ 危险：如果操作失败会 panic
let result = some_result.unwrap();
```

在生产代码中 panic 意味着程序崩溃。在 WASM 中，panic 会导致整个 WASM 实例终止。

**为什么人们容易这样错？**

- unwrap() 写起来简单，快速得到值
- 示例代码经常用 unwrap() 来简化
- "我确定这里不会是 None/Err"（但你确定吗？）

**正确理解：**

```rust
// ✅ 测试代码可以用 unwrap
#[test]
fn test_parse() {
    let num: i32 = "42".parse().unwrap();
    assert_eq!(num, 42);
}

// ✅ 原型代码可以用 unwrap + TODO
let value = some_option.unwrap(); // TODO: 正确处理

// ✅ 生产代码应该正确处理
let value = some_option.unwrap_or(default_value);
let value = some_option.ok_or("error message")?;
match some_option {
    Some(v) => use_value(v),
    None => handle_none(),
}
```

---

### 误区2：Option 和 null 是一样的 ❌

**错误观点：**
> "Option<T> 就是 Rust 版的 null，本质上没区别"

**为什么错？**

| 特性 | null (JS/Java) | Option (Rust) |
|------|----------------|---------------|
| 检查时机 | 运行时 | **编译时** |
| 忘记检查 | 运行时崩溃 | **编译错误** |
| 类型中体现 | 不体现 | **明确体现** |
| 空值的表示 | 任何引用都可能是 null | **只有 Option 类型** |

```javascript
// JavaScript - 任何变量都可能是 null
function process(user) {
    return user.name;  // 💥 user 可能是 null
}
```

```rust
// Rust - 只有 Option 类型可能为空
fn process(user: User) {
    // user 绝对不是空的，类型保证
    user.name
}

fn process_maybe(user: Option<User>) {
    // 编译器强制处理空值情况
    if let Some(u) = user {
        u.name
    }
}
```

**为什么人们容易这样错？**

从其他语言转来时，习惯性地把 Option 理解为 "nullable"，但 Rust 的 Option 是类型系统的一部分，提供编译时保证。

---

### 误区3：Result 的 Err 只能是字符串 ❌

**错误观点：**
> "Result 的错误类型就是 String 或 &str"

**为什么错？**

Result 的错误类型可以是任何类型：

```rust
// 使用字符串
fn simple() -> Result<i32, String> {
    Err("something wrong".to_string())
}

// 使用标准错误类型
fn parse() -> Result<i32, std::num::ParseIntError> {
    "42".parse()
}

// 使用自定义枚举
enum MyError {
    NotFound,
    InvalidInput(String),
    IOError(std::io::Error),
}

fn complex() -> Result<Data, MyError> {
    Err(MyError::NotFound)
}

// 使用 Box<dyn Error> 处理多种错误
fn flexible() -> Result<i32, Box<dyn std::error::Error>> {
    let file = std::fs::read_to_string("config.txt")?;
    let num: i32 = file.trim().parse()?;
    Ok(num)
}
```

**为什么人们容易这样错？**

示例代码经常用字符串作为错误类型来简化，但实际项目中应该使用结构化的错误类型。

**正确理解：**

对于 WASM，推荐使用 `Result<T, JsValue>`，因为 JsValue 可以承载任何 JS 值：

```rust
#[wasm_bindgen]
pub fn process(input: &str) -> Result<String, JsValue> {
    // 可以返回字符串错误
    if input.is_empty() {
        return Err(JsValue::from_str("Input cannot be empty"));
    }

    // 也可以返回结构化错误
    let error = js_sys::Error::new("Detailed error");
    // Err(error.into())

    Ok(input.to_uppercase())
}
```

---

## 【实战代码】

### 示例1：Option 基础操作

```rust
fn main() {
    // ===== 1. 创建和检查 =====
    let some_value: Option<i32> = Some(42);
    let no_value: Option<i32> = None;

    println!("some_value.is_some(): {}", some_value.is_some());  // true
    println!("no_value.is_none(): {}", no_value.is_none());      // true

    // ===== 2. 获取值的多种方式 =====
    // unwrap - 危险，None 时 panic
    let value = some_value.unwrap();
    println!("unwrap: {}", value);

    // unwrap_or - 安全，提供默认值
    let value = no_value.unwrap_or(0);
    println!("unwrap_or: {}", value);

    // unwrap_or_else - 惰性计算默认值
    let value = no_value.unwrap_or_else(|| {
        println!("Computing default...");
        100
    });
    println!("unwrap_or_else: {}", value);

    // ===== 3. 模式匹配 =====
    match some_value {
        Some(v) => println!("match Some: {}", v),
        None => println!("match None"),
    }

    if let Some(v) = some_value {
        println!("if let Some: {}", v);
    }

    // ===== 4. 转换操作 =====
    let doubled = some_value.map(|x| x * 2);
    println!("map: {:?}", doubled);  // Some(84)

    let filtered = some_value.filter(|&x| x > 50);
    println!("filter > 50: {:?}", filtered);  // None

    let filtered = some_value.filter(|&x| x > 30);
    println!("filter > 30: {:?}", filtered);  // Some(42)

    // ===== 5. 链式处理 =====
    let numbers = vec![1, 2, 3, 4, 5];

    let result = numbers.first()           // Option<&i32>
        .filter(|&&x| x > 0)               // Option<&i32>
        .map(|&x| x * 2)                   // Option<i32>
        .and_then(|x| if x < 10 { Some(x) } else { None });  // Option<i32>

    println!("链式处理结果: {:?}", result);  // Some(2)
}
```

**运行输出：**
```
some_value.is_some(): true
no_value.is_none(): true
unwrap: 42
unwrap_or: 0
Computing default...
unwrap_or_else: 100
match Some: 42
if let Some: 42
map: Some(84)
filter > 50: None
filter > 30: Some(42)
链式处理结果: Some(2)
```

---

### 示例2：Result 基础操作

```rust
use std::num::ParseIntError;

fn main() {
    // ===== 1. 创建和检查 =====
    let success: Result<i32, &str> = Ok(42);
    let failure: Result<i32, &str> = Err("something went wrong");

    println!("success.is_ok(): {}", success.is_ok());   // true
    println!("failure.is_err(): {}", failure.is_err()); // true

    // ===== 2. 获取值的多种方式 =====
    // unwrap - 危险，Err 时 panic
    let value = success.clone().unwrap();
    println!("unwrap: {}", value);

    // unwrap_or - 安全，提供默认值
    let value = failure.clone().unwrap_or(0);
    println!("unwrap_or: {}", value);

    // unwrap_or_else - 根据错误计算默认值
    let value = failure.clone().unwrap_or_else(|e| {
        println!("Error: {}", e);
        -1
    });
    println!("unwrap_or_else: {}", value);

    // ===== 3. 模式匹配 =====
    match success {
        Ok(v) => println!("match Ok: {}", v),
        Err(e) => println!("match Err: {}", e),
    }

    if let Ok(v) = success {
        println!("if let Ok: {}", v);
    }

    if let Err(e) = failure {
        println!("if let Err: {}", e);
    }

    // ===== 4. 转换操作 =====
    let parse_result: Result<i32, ParseIntError> = "42".parse();

    // map - 转换成功值
    let doubled = parse_result.clone().map(|x| x * 2);
    println!("map: {:?}", doubled);  // Ok(84)

    // map_err - 转换错误值
    let with_string_error: Result<i32, String> =
        "abc".parse::<i32>().map_err(|e| format!("Parse error: {}", e));
    println!("map_err: {:?}", with_string_error);

    // ===== 5. 链式处理 =====
    let result = "42"
        .parse::<i32>()
        .map(|n| n * 2)
        .and_then(|n| {
            if n > 0 {
                Ok(format!("Positive: {}", n))
            } else {
                Err("Not positive".into())
            }
        });

    println!("链式处理结果: {:?}", result);  // Ok("Positive: 84")

    // ===== 6. Option 与 Result 转换 =====
    let opt: Option<i32> = Some(42);
    let result: Result<i32, &str> = opt.ok_or("No value");
    println!("Option -> Result: {:?}", result);

    let result: Result<i32, ParseIntError> = "42".parse();
    let opt: Option<i32> = result.ok();
    println!("Result -> Option: {:?}", opt);
}
```

**运行输出：**
```
success.is_ok(): true
failure.is_err(): true
unwrap: 42
unwrap_or: 0
Error: something went wrong
unwrap_or_else: -1
match Ok: 42
if let Ok: 42
if let Err: something went wrong
map: Ok(84)
map_err: Err("Parse error: invalid digit found in string")
链式处理结果: Ok("Positive: 84")
Option -> Result: Ok(42)
Result -> Option: Some(42)
```

---

### 示例3：? 操作符实战

```rust
use std::num::ParseIntError;

// ===== 基础用法 =====
fn parse_and_double(s: &str) -> Result<i32, ParseIntError> {
    let number = s.parse::<i32>()?;  // 失败则提前返回
    Ok(number * 2)
}

fn parse_multiple(a: &str, b: &str) -> Result<i32, ParseIntError> {
    let num_a = a.parse::<i32>()?;
    let num_b = b.parse::<i32>()?;
    Ok(num_a + num_b)
}

// ===== 自定义错误类型 =====
#[derive(Debug)]
enum CalcError {
    ParseError(ParseIntError),
    DivisionByZero,
    Overflow,
}

impl From<ParseIntError> for CalcError {
    fn from(e: ParseIntError) -> Self {
        CalcError::ParseError(e)
    }
}

fn calculate(a: &str, b: &str) -> Result<i32, CalcError> {
    let num_a: i32 = a.parse()?;  // ParseIntError 自动转为 CalcError
    let num_b: i32 = b.parse()?;

    if num_b == 0 {
        return Err(CalcError::DivisionByZero);
    }

    num_a.checked_div(num_b).ok_or(CalcError::Overflow)
}

// ===== Option 中使用 ? =====
fn get_first_digit(s: &str) -> Option<u32> {
    let first_char = s.chars().next()?;  // None 则返回
    first_char.to_digit(10)  // 返回 Option<u32>
}

fn get_nested_value(data: &Vec<Vec<i32>>, i: usize, j: usize) -> Option<i32> {
    let row = data.get(i)?;
    let value = row.get(j)?;
    Some(*value)
}

fn main() {
    // 测试基础用法
    println!("=== 基础用法 ===");
    println!("parse_and_double(\"21\"): {:?}", parse_and_double("21"));
    println!("parse_and_double(\"abc\"): {:?}", parse_and_double("abc"));

    println!("\nparse_multiple(\"10\", \"20\"): {:?}", parse_multiple("10", "20"));

    // 测试自定义错误
    println!("\n=== 自定义错误 ===");
    println!("calculate(\"10\", \"2\"): {:?}", calculate("10", "2"));
    println!("calculate(\"10\", \"0\"): {:?}", calculate("10", "0"));
    println!("calculate(\"abc\", \"2\"): {:?}", calculate("abc", "2"));

    // 测试 Option 中的 ?
    println!("\n=== Option 中的 ? ===");
    println!("get_first_digit(\"42abc\"): {:?}", get_first_digit("42abc"));
    println!("get_first_digit(\"abc\"): {:?}", get_first_digit("abc"));
    println!("get_first_digit(\"\"): {:?}", get_first_digit(""));

    let data = vec![
        vec![1, 2, 3],
        vec![4, 5, 6],
    ];
    println!("get_nested_value[1][2]: {:?}", get_nested_value(&data, 1, 2));
    println!("get_nested_value[5][0]: {:?}", get_nested_value(&data, 5, 0));
}
```

**运行输出：**
```
=== 基础用法 ===
parse_and_double("21"): Ok(42)
parse_and_double("abc"): Err(ParseIntError { kind: InvalidDigit })

parse_multiple("10", "20"): Ok(30)

=== 自定义错误 ===
calculate("10", "2"): Ok(5)
calculate("10", "0"): Err(DivisionByZero)
calculate("abc", "2"): Err(ParseError(ParseIntError { kind: InvalidDigit }))

=== Option 中的 ? ===
get_first_digit("42abc"): Some(4)
get_first_digit("abc"): None
get_first_digit(""): None
get_nested_value[1][2]: Some(6)
get_nested_value[5][0]: None
```

---

### 示例4：WebAssembly 实战 - 表单验证

**Rust 侧代码（lib.rs）：**

```rust
use wasm_bindgen::prelude::*;

// ===== 验证结果结构体 =====
#[wasm_bindgen]
pub struct ValidationResult {
    valid: bool,
    error: Option<String>,
}

#[wasm_bindgen]
impl ValidationResult {
    fn ok() -> ValidationResult {
        ValidationResult { valid: true, error: None }
    }

    fn err(message: &str) -> ValidationResult {
        ValidationResult {
            valid: false,
            error: Some(message.to_string()),
        }
    }

    #[wasm_bindgen(getter)]
    pub fn valid(&self) -> bool {
        self.valid
    }

    #[wasm_bindgen(getter)]
    pub fn error(&self) -> Option<String> {
        self.error.clone()
    }
}

// ===== 字段验证函数 =====

#[wasm_bindgen]
pub fn validate_email(email: &str) -> ValidationResult {
    if email.is_empty() {
        return ValidationResult::err("Email is required");
    }

    if !email.contains('@') {
        return ValidationResult::err("Email must contain @");
    }

    let parts: Vec<&str> = email.split('@').collect();
    if parts.len() != 2 {
        return ValidationResult::err("Invalid email format");
    }

    if parts[0].is_empty() || parts[1].is_empty() {
        return ValidationResult::err("Invalid email format");
    }

    if !parts[1].contains('.') {
        return ValidationResult::err("Invalid domain");
    }

    ValidationResult::ok()
}

#[wasm_bindgen]
pub fn validate_password(password: &str) -> ValidationResult {
    if password.len() < 8 {
        return ValidationResult::err("Password must be at least 8 characters");
    }

    let has_upper = password.chars().any(|c| c.is_uppercase());
    let has_lower = password.chars().any(|c| c.is_lowercase());
    let has_digit = password.chars().any(|c| c.is_numeric());
    let has_special = password.chars().any(|c| !c.is_alphanumeric());

    if !has_upper {
        return ValidationResult::err("Password must contain an uppercase letter");
    }

    if !has_lower {
        return ValidationResult::err("Password must contain a lowercase letter");
    }

    if !has_digit {
        return ValidationResult::err("Password must contain a digit");
    }

    if !has_special {
        return ValidationResult::err("Password must contain a special character");
    }

    ValidationResult::ok()
}

#[wasm_bindgen]
pub fn validate_age(age_str: &str) -> ValidationResult {
    let age: i32 = match age_str.parse() {
        Ok(n) => n,
        Err(_) => return ValidationResult::err("Age must be a number"),
    };

    if age < 0 {
        return ValidationResult::err("Age cannot be negative");
    }

    if age > 150 {
        return ValidationResult::err("Age seems unrealistic");
    }

    if age < 18 {
        return ValidationResult::err("Must be at least 18 years old");
    }

    ValidationResult::ok()
}

// ===== 使用 Result 的验证函数 =====

#[wasm_bindgen]
pub fn parse_and_validate_number(input: &str, min: i32, max: i32) -> Result<i32, JsValue> {
    let number: i32 = input
        .trim()
        .parse()
        .map_err(|_| JsValue::from_str("Invalid number format"))?;

    if number < min {
        return Err(JsValue::from_str(&format!("Number must be at least {}", min)));
    }

    if number > max {
        return Err(JsValue::from_str(&format!("Number must be at most {}", max)));
    }

    Ok(number)
}

// ===== 使用 Option 的查找函数 =====

#[wasm_bindgen]
pub fn find_first_match(haystack: &str, needle: &str) -> Option<usize> {
    haystack.find(needle)
}

#[wasm_bindgen]
pub fn get_word_at_index(text: &str, index: usize) -> Option<String> {
    text.split_whitespace().nth(index).map(|s| s.to_string())
}

// ===== 组合验证 =====

#[wasm_bindgen]
pub fn validate_form(email: &str, password: &str, age: &str) -> Result<String, JsValue> {
    // 验证邮箱
    let email_result = validate_email(email);
    if !email_result.valid {
        return Err(JsValue::from_str(&email_result.error.unwrap_or_default()));
    }

    // 验证密码
    let password_result = validate_password(password);
    if !password_result.valid {
        return Err(JsValue::from_str(&password_result.error.unwrap_or_default()));
    }

    // 验证年龄
    let age_result = validate_age(age);
    if !age_result.valid {
        return Err(JsValue::from_str(&age_result.error.unwrap_or_default()));
    }

    Ok("All validations passed!".to_string())
}
```

**JavaScript 侧代码：**

```javascript
import init, {
    validate_email,
    validate_password,
    validate_age,
    parse_and_validate_number,
    find_first_match,
    get_word_at_index,
    validate_form
} from './pkg/form_validation.js';

async function main() {
    await init();

    console.log('=== Email 验证 ===');
    const emails = ['', 'invalid', 'test@', '@example.com', 'test@example.com'];
    for (const email of emails) {
        const result = validate_email(email);
        console.log(`"${email}": ${result.valid ? '✅' : '❌ ' + result.error}`);
        result.free();
    }

    console.log('\n=== Password 验证 ===');
    const passwords = ['abc', 'abcdefgh', 'Abcdefgh', 'Abcdefg1', 'Abcdef1!'];
    for (const pwd of passwords) {
        const result = validate_password(pwd);
        console.log(`"${pwd}": ${result.valid ? '✅' : '❌ ' + result.error}`);
        result.free();
    }

    console.log('\n=== Age 验证 ===');
    const ages = ['abc', '-5', '10', '25', '200'];
    for (const age of ages) {
        const result = validate_age(age);
        console.log(`"${age}": ${result.valid ? '✅' : '❌ ' + result.error}`);
        result.free();
    }

    console.log('\n=== Result 返回值 ===');
    try {
        console.log('parse(50, 1, 100):', parse_and_validate_number('50', 1, 100));
        console.log('parse(200, 1, 100):', parse_and_validate_number('200', 1, 100));
    } catch (e) {
        console.log('Error:', e);
    }

    console.log('\n=== Option 返回值 ===');
    console.log('find "world" in "hello world":', find_first_match('hello world', 'world'));
    console.log('find "xyz" in "hello world":', find_first_match('hello world', 'xyz'));

    console.log('word at index 1 of "hello world test":', get_word_at_index('hello world test', 1));
    console.log('word at index 10 of "hello world test":', get_word_at_index('hello world test', 10));

    console.log('\n=== 组合验证 ===');
    try {
        const result = validate_form('test@example.com', 'SecurePass1!', '25');
        console.log('Valid form:', result);
    } catch (e) {
        console.log('Invalid form:', e);
    }

    try {
        const result = validate_form('invalid-email', 'weak', '10');
        console.log('Valid form:', result);
    } catch (e) {
        console.log('Invalid form:', e);
    }
}

main();
```

**运行输出：**
```
=== Email 验证 ===
"": ❌ Email is required
"invalid": ❌ Email must contain @
"test@": ❌ Invalid email format
"@example.com": ❌ Invalid email format
"test@example.com": ✅

=== Password 验证 ===
"abc": ❌ Password must be at least 8 characters
"abcdefgh": ❌ Password must contain an uppercase letter
"Abcdefgh": ❌ Password must contain a digit
"Abcdefg1": ❌ Password must contain a special character
"Abcdef1!": ✅

=== Age 验证 ===
"abc": ❌ Age must be a number
"-5": ❌ Age cannot be negative
"10": ❌ Must be at least 18 years old
"25": ✅
"200": ❌ Age seems unrealistic

=== Result 返回值 ===
parse(50, 1, 100): 50
Error: Number must be at most 100

=== Option 返回值 ===
find "world" in "hello world": 6
find "xyz" in "hello world": undefined
word at index 1 of "hello world test": world
word at index 10 of "hello world test": undefined

=== 组合验证 ===
Valid form: All validations passed!
Invalid form: Email must contain @
```

---

## 【面试必问】

### 问题1："Rust 的 Option 和 Result 是什么？为什么要用它们？"

**普通回答（❌ 不出彩）：**
> "Option 处理空值，Result 处理错误。它们是枚举类型。"

**出彩回答（✅ 推荐）：**

> **Option 和 Result 是 Rust 类型化处理不确定性的方式，核心价值是编译时安全：**
>
> **Option<T>：处理"可能没有值"**
> ```rust
> enum Option<T> {
>     Some(T),  // 有值
>     None,     // 无值
> }
> ```
>
> **Result<T, E>：处理"可能失败"**
> ```rust
> enum Result<T, E> {
>     Ok(T),    // 成功
>     Err(E),   // 失败
> }
> ```
>
> **为什么不用 null 和 try/catch？**
>
> | | JavaScript | Rust |
> |---|---|---|
> | 空值检查 | 运行时崩溃 | **编译时强制** |
> | 错误处理 | 可能忘记 catch | **编译器提醒** |
> | 类型签名 | 不体现可空性 | **明确表达** |
>
> **示例：**
> ```rust
> // 类型签名明确告诉你：这个可能没有值
> fn find_user(id: i32) -> Option<User> { ... }
>
> // 类型签名明确告诉你：这个可能失败
> fn parse_config(s: &str) -> Result<Config, ParseError> { ... }
>
> // 编译器强制你处理所有情况
> let user = find_user(123);
> // user.name  // ❌ 编译错误！
> if let Some(u) = user {
>     u.name  // ✅ 安全
> }
> ```
>
> **在 WASM 中的应用：**
> - `Option<T>` → JS 的 `T | undefined`
> - `Result<T, JsValue>` → JS 的 `try/catch`

**为什么这个回答出彩？**
1. ✅ 给出了精确定义
2. ✅ 对比了其他语言
3. ✅ 有代码示例
4. ✅ 联系了 WASM 应用

---

### 问题2："? 操作符是什么？什么时候用？"

**普通回答（❌ 不出彩）：**
> "? 用来简化错误处理，如果是 Err 就返回错误。"

**出彩回答（✅ 推荐）：**

> **? 是 Rust 的错误传播操作符，它做两件事：**
>
> 1. **如果是 Ok/Some，取出值继续执行**
> 2. **如果是 Err/None，提前返回**
>
> **对比：**
> ```rust
> // 不使用 ?（繁琐）
> fn process(s: &str) -> Result<i32, ParseError> {
>     let number = match s.parse::<i32>() {
>         Ok(n) => n,
>         Err(e) => return Err(e),
>     };
>     Ok(number * 2)
> }
>
> // 使用 ?（简洁）
> fn process(s: &str) -> Result<i32, ParseError> {
>     let number = s.parse::<i32>()?;
>     Ok(number * 2)
> }
> ```
>
> **关键点：**
>
> 1. **只能在返回 Result/Option 的函数中使用**
> 2. **自动进行错误类型转换**（通过 `From` trait）
> 3. **可以链式使用**
>
> ```rust
> fn complex() -> Result<String, Box<dyn Error>> {
>     let file_content = std::fs::read_to_string("config.txt")?;
>     let config: Config = serde_json::from_str(&file_content)?;
>     let result = process_config(&config)?;
>     Ok(result)
> }
> ```
>
> **在 WASM 中使用：**
> ```rust
> #[wasm_bindgen]
> pub fn process(input: &str) -> Result<i32, JsValue> {
>     let number: i32 = input
>         .parse()
>         .map_err(|e| JsValue::from_str(&format!("{}", e)))?;
>     Ok(number * 2)
> }
> ```

**为什么这个回答出彩？**
1. ✅ 解释了工作原理
2. ✅ 对比了有无 ? 的代码
3. ✅ 列出了关键点
4. ✅ 给出了 WASM 示例

---

## 【化骨绵掌】

将 Result 与 Option 拆成 **10 个 2 分钟知识卡片**：

---

### 卡片1：Option 是什么 ❓

**一句话：** Option 表示一个值可能存在，也可能不存在。

**定义：**
```rust
enum Option<T> {
    Some(T),  // 有值
    None,     // 无值
}
```

**使用场景：**
- 数组可能为空 → `arr.first()` 返回 `Option<&T>`
- 查找可能找不到 → `map.get(key)` 返回 `Option<&V>`
- 解析可能失败 → `s.parse().ok()` 返回 `Option<T>`

**核心价值：** 编译器强制你处理"没有值"的情况。

---

### 卡片2：Result 是什么 ⚠️

**一句话：** Result 表示操作可能成功，也可能失败。

**定义：**
```rust
enum Result<T, E> {
    Ok(T),    // 成功，包含结果
    Err(E),   // 失败，包含错误
}
```

**使用场景：**
- 文件可能不存在 → `File::open()` 返回 `Result`
- 解析可能失败 → `s.parse()` 返回 `Result`
- 网络可能超时 → 网络操作返回 `Result`

**核心价值：** 错误信息是类型的一部分，编译器强制处理。

---

### 卡片3：match 处理 🎯

**一句话：** match 是最完整的处理方式，强制覆盖所有情况。

**Option：**
```rust
let opt: Option<i32> = Some(42);

match opt {
    Some(value) => println!("Got: {}", value),
    None => println!("Nothing"),
}
```

**Result：**
```rust
let result: Result<i32, &str> = Ok(42);

match result {
    Ok(value) => println!("Success: {}", value),
    Err(e) => println!("Error: {}", e),
}
```

**优点：** 编译器保证你处理了所有情况。

---

### 卡片4：if let 简化 ✨

**一句话：** if let 只关心一种情况时使用。

**只关心有值：**
```rust
if let Some(value) = option {
    println!("Got: {}", value);
}
```

**只关心成功：**
```rust
if let Ok(value) = result {
    println!("Success: {}", value);
}
```

**只关心失败：**
```rust
if let Err(e) = result {
    println!("Error: {}", e);
}
```

**优点：** 比 match 更简洁，适合不需要处理所有情况时使用。

---

### 卡片5：unwrap 系列方法 📦

**一句话：** unwrap 取出值，但 None/Err 时会 panic。

| 方法 | 行为 |
|------|------|
| `unwrap()` | 有值返回，无值 panic |
| `unwrap_or(default)` | 有值返回，无值返回默认 |
| `unwrap_or_else(fn)` | 有值返回，无值调用函数 |
| `expect("msg")` | 有值返回，无值 panic + 消息 |

```rust
let opt: Option<i32> = None;

let v = opt.unwrap_or(0);        // 0
let v = opt.unwrap_or_else(|| compute_default()); // 惰性
```

**原则：** 生产代码避免裸 `unwrap()`，用 `unwrap_or` 系列。

---

### 卡片6：? 操作符 ⬆️

**一句话：** ? 自动传播错误，简化错误处理。

**工作原理：**
```rust
let value = some_result?;

// 等价于：
let value = match some_result {
    Ok(v) => v,
    Err(e) => return Err(e.into()),
};
```

**示例：**
```rust
fn process(s: &str) -> Result<i32, ParseError> {
    let num = s.parse::<i32>()?;  // 失败则返回
    Ok(num * 2)
}
```

**注意：** 只能在返回 Result/Option 的函数中使用。

---

### 卡片7：map 和 and_then 🔗

**一句话：** map 转换内部值，and_then 链式处理。

**map：**
```rust
let opt: Option<i32> = Some(2);
let doubled = opt.map(|x| x * 2);  // Some(4)
```

**and_then（链式调用返回 Option/Result 的函数）：**
```rust
let result = opt
    .and_then(|x| if x > 0 { Some(x) } else { None })
    .and_then(|x| Some(x * 2));
```

**区别：**
- `map`: 闭包返回普通值 T
- `and_then`: 闭包返回 Option<T> 或 Result<T, E>

---

### 卡片8：Option 与 Result 转换 🔄

**一句话：** Option 和 Result 可以相互转换。

**Option → Result：**
```rust
let opt: Option<i32> = Some(42);
let result: Result<i32, &str> = opt.ok_or("No value");
```

**Result → Option：**
```rust
let result: Result<i32, _> = "42".parse();
let opt: Option<i32> = result.ok();  // 丢弃错误
```

**使用场景：**
- 给空值添加错误信息：`opt.ok_or("error")?`
- 忽略具体错误：`result.ok()`

---

### 卡片9：WASM 中的应用 🦀

**一句话：** Option 变 undefined，Result 变 try/catch。

**Option：**
```rust
#[wasm_bindgen]
pub fn find_max(arr: &[i32]) -> Option<i32> {
    arr.iter().max().copied()
}
```
```javascript
const max = find_max(arr);
if (max !== undefined) { ... }
```

**Result：**
```rust
#[wasm_bindgen]
pub fn divide(a: f64, b: f64) -> Result<f64, JsValue> {
    if b == 0.0 { Err("div by 0".into()) }
    else { Ok(a / b) }
}
```
```javascript
try {
    const r = divide(10, 0);
} catch (e) { ... }
```

---

### 卡片10：最佳实践总结 🎯

**一句话：** 正确使用 Option 和 Result 是写好 Rust 的关键。

**原则：**
1. **不要裸 unwrap**：用 `unwrap_or` 或 `?`
2. **优先使用 ?**：代码更简洁
3. **Result 用于可恢复错误**：如用户输入、网络请求
4. **Option 用于"可能没有"**：如查找、第一个元素

**模式：**
```rust
// 好：使用 ?
fn process() -> Result<i32, Error> {
    let value = get_value()?;
    Ok(value * 2)
}

// 好：提供默认值
let value = option.unwrap_or(default);

// 好：链式处理
let result = opt
    .filter(|x| x > 0)
    .map(|x| x * 2);
```

---

## 【一句话总结】

**Result 和 Option 是 Rust 类型化处理不确定性的核心机制，通过 `Some/None` 和 `Ok/Err` 在类型层面表达"可能为空"和"可能失败"，编译器强制开发者处理所有边缘情况，配合 `?` 操作符简化错误传播，在 WebAssembly 中分别映射为 JS 的 `undefined` 和 `try/catch`。**

---

## 学习检查清单

完成本知识点学习后，你应该能够：

- [ ] 解释 Option 和 Result 的定义和用途
- [ ] 使用 match 和 if let 处理 Option/Result
- [ ] 正确使用 unwrap 系列方法
- [ ] 使用 ? 操作符简化错误传播
- [ ] 使用 map、and_then 等组合方法
- [ ] 在 Option 和 Result 之间转换
- [ ] 在 WASM 导出函数中正确返回 Option/Result

---

## 下一步学习

掌握 Result 与 Option 后，建议继续学习：

1. **线性内存** - 理解 WASM 的内存模型
2. **导入导出表** - 深入学习 JS-WASM 交互
3. **自定义错误类型** - 学习 Rust 错误处理的高级技巧

---

## 快速参考卡

```rust
// ===== Option =====
let opt: Option<i32> = Some(42);
let none: Option<i32> = None;

// 取值
opt.unwrap()           // 危险
opt.unwrap_or(0)       // 安全
opt.expect("msg")      // panic 带消息

// 检查
opt.is_some()
opt.is_none()

// 转换
opt.map(|x| x * 2)
opt.and_then(|x| Some(x * 2))
opt.ok_or("error")     // -> Result

// ===== Result =====
let ok: Result<i32, &str> = Ok(42);
let err: Result<i32, &str> = Err("error");

// 取值
ok.unwrap()            // 危险
ok.unwrap_or(0)        // 安全
ok.expect("msg")       // panic 带消息

// 检查
ok.is_ok()
ok.is_err()

// 转换
ok.map(|x| x * 2)
ok.map_err(|e| format!("{}", e))
ok.ok()                // -> Option

// ===== ? 操作符 =====
fn process() -> Result<i32, Error> {
    let value = get_value()?;  // Err 时提前返回
    Ok(value * 2)
}

// ===== WASM =====
#[wasm_bindgen]
pub fn opt_fn() -> Option<i32> { Some(42) }

#[wasm_bindgen]
pub fn result_fn() -> Result<i32, JsValue> {
    Ok(42)
    // Err(JsValue::from_str("error"))
}
```

---

**版本：** v1.0
**创建日期：** 2025-01-08
**分类：** 02_Rust基础
