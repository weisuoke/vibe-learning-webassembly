# WebAssembly 核心概念 - 知识点列表

> WebAssembly 学习 - 大类三：WebAssembly 核心概念

---

## 知识点列表

| 编号 | 知识点名称 | 重要性 | 状态 |
|------|-----------|--------|------|
| 01 | Module 与 Instance | ⭐⭐⭐ 核心 | ✅ 已完成 |
| 02 | 线性内存 | ⭐⭐⭐ 核心 | ✅ 已完成 |
| 03 | 导入导出表 | ⭐⭐⭐ 核心 | ✅ 已完成 |
| 04 | 数值类型系统 | ⭐⭐⭐ 核心 | ✅ 已完成 |

---

## 学习目标

完成本大类学习后，你应该能够：

- [ ] 理解 WebAssembly Module 和 Instance 的关系
- [ ] 掌握线性内存的读写操作
- [ ] 理解导入导出机制及其应用
- [ ] 知道 WASM 只有 4 种数值类型
- [ ] 理解为什么 WASM 没有原生字符串类型
- [ ] 能够在 JS 中正确加载和实例化 WASM 模块

---

## 与前端开发的关联

WebAssembly 核心概念是连接前端 JavaScript 与 WASM 模块的桥梁：

1. **Module 与 Instance**：类似 ES Module 与 new Class() 的关系
2. **线性内存**：本质是一个超大的 ArrayBuffer，JS 通过 TypedArray 视图读写
3. **导入导出表**：类似 import/export 语句，定义 JS ↔ WASM 的接口
4. **数值类型系统**：理解类型限制，才能正确传递数据

---

## 学习建议

1. **先理解 Module/Instance**：这是使用 WASM 的第一步
2. **重点掌握线性内存**：这是 JS ↔ WASM 数据交换的核心
3. **理解类型限制**：知道 WASM 只有数字，字符串需要特殊处理
4. **多写代码**：通过实际操作加深理解

---

## 前置知识

学习本大类前，建议已掌握：

- [ ] ArrayBuffer 与 TypedArray 的基本概念
- [ ] Rust 所有权与借用基础
- [ ] JavaScript 异步编程（async/await）

---

**版本：** v1.0
**最后更新：** 2025-01-08
