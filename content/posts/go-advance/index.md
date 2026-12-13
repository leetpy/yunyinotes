---
title: "Go 进阶"
date: 2026-12-10T10:00:00+08:00
lastmod: 2026-12-11T09:30:00+08:00
draft: false
description: "理解 Go 结构体的内存对齐、字段偏移和填充，并用 unsafe 验证实际布局。"
summary: "同样三个字段，为什么换个顺序就能从 24 字节降到 16 字节？"
tags: ["go"]
categories: ["go"]
---

## 内存对齐

在 `amd64` 上，一个 `uint8`、一个 `uint64` 和一个 `uint16` 的字段大小加起来是 11 字节，但按这个顺序定义的 Go 结构体通常占 24 字节。把 `uint64` 移到最前面，结构体就只占 16 字节。差出来的不是字段数据，而是**填充（padding）**。

### 大小、对齐和偏移是三件事

| 表达式 | 含义 |
| --- | --- |
| `unsafe.Sizeof(x)` | 值本身占多少字节；结构体包含填充，切片只算切片描述符，底层数组另计 |
| `unsafe.Alignof(x)` | 值的起始地址须为多少的整数倍；`unsafe.Alignof(s.F)` 查询字段的对齐要求 |
| `unsafe.Offsetof(s.F)` | 字段 `F` 距结构体起始地址多少字节 |

大小不等于对齐。例如，下面紧凑排列的结构体大小是 16 字节，对齐要求却是 8。Go 规范保证固定宽度整数的大小，并规定结构体的对齐取各字段对齐的最大值（至少为 1）；具体类型的对齐值要看目标架构和编译器。详见 [Go 语言规范](https://go.dev/ref/spec#Size_and_alignment_guarantees)和 [`unsafe` 文档](https://pkg.go.dev/unsafe)。

### 手算结构体布局

对下面这些非零大小的字段，按声明顺序计算：先把当前位置向上取整到字段对齐值的整数倍，再加上字段大小。所有字段放完后，把总大小向上取整到结构体对齐值的整数倍。末尾也要补齐，因为数组中的下一个元素紧跟其后，它的起始地址同样需要对齐。

| `amd64` 上的布局 | `Flag uint8` 偏移 | `ID uint64` 偏移 | `Count uint16` 偏移 | 字段间填充 | 尾部填充 | 总大小 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `Flag → ID → Count` | 0 | 8 | 16 | 7 | 6 | 24 |
| `ID → Count → Flag` | 10 | 0 | 8 | 0 | 5 | 16 |

第一种布局中，`Flag` 后的当前位置是 1，离下一个 8 字节边界还差 7；`Count` 结束后的位置是 18，补 6 才到 24。第二种布局省掉了字段间的空隙，但仍需补 5 字节，让数组里下一个元素从偏移 16 开始。

![amd64 上的逐字节布局：重排前 24 字节，含 7 字节字段间填充和 6 字节尾部填充；重排后 16 字节，仅剩 5 字节尾部填充。](memory-alignment.svg)

图中每格代表 1 字节，斜纹代表填充。下方数字标的是**边界偏移**：例如 `ID` 在重排前覆盖 `[8, 16)`，也就是第 8 到第 15 字节；右端的 `24` 是结构体总大小，不是最后一个字节的编号。

### 用代码验证

把下面的代码保存为 `main.go`，运行 `go run main.go`：

```go
package main

import (
	"fmt"
	"runtime"
	"unsafe"
)

type Before struct {
	Flag  uint8
	ID    uint64
	Count uint16
}

type After struct {
	ID    uint64
	Count uint16
	Flag  uint8
}

func main() {
	var before Before
	var after After
	fmt.Println(runtime.GOARCH)
	fmt.Printf("Before: size=%d align=%d offsets(Flag,ID,Count)=(%d,%d,%d)\n",
		unsafe.Sizeof(before), unsafe.Alignof(before),
		unsafe.Offsetof(before.Flag), unsafe.Offsetof(before.ID), unsafe.Offsetof(before.Count))
	fmt.Printf("After:  size=%d align=%d offsets(Flag,ID,Count)=(%d,%d,%d)\n",
		unsafe.Sizeof(after), unsafe.Alignof(after),
		unsafe.Offsetof(after.Flag), unsafe.Offsetof(after.ID), unsafe.Offsetof(after.Count))
}
```

```text
amd64
Before: size=24 align=8 offsets(Flag,ID,Count)=(0,8,16)
After:  size=16 align=8 offsets(Flag,ID,Count)=(10,0,8)
```

### 实际什么时候值得调整？

- **优先看大量连续存储的值。** 如果一个 `[]After` 的底层数组容量为 100 万，相比同容量的 `[]Before`，元素存储少 8,000,000 字节（约 7.63 MiB）。这个数字不是进程内存降幅；单独分配的对象还受分配器的大小分级影响。
- **先按对齐要求分组，再验证。** 对普通字段，把高对齐要求的字段放前面通常是个好起点。遇到末尾的零大小字段（例如 `struct{}`）时要实际测量：Go 编译器可能在尾部额外填充，所以字段自身大小是 0，并不意味着放在哪都一样。
- **把内存布局和数据格式分开。** 重排字段前，检查无字段名的结构体字面量、按声明顺序编码的逻辑，以及依赖偏移量的 `unsafe` 代码。网络和文件格式应显式定义字段顺序、宽度和字节序，不要直接把 Go 结构体的内存布局当作协议。

## 泛型


