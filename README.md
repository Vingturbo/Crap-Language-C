<!-- markdownlint-disable MD033 -->
# Crap-Language (C Edition)

> Crap++ 是一门以符号承载语义的编程语言
> 源自仓库(Dome): [Crap-Language](https://github.com/alittleshark-dev/Crap-Language) (暂停维护)

<h1 align="center">Crap++</h1>

<p align="center">
  A programming language where syntax relies entirely on symbols for semantics.
</p>

## 语法

| 语句 | 说明 | 示例 |
| :--- | :---: | :--- |
| `> <内容>;` | 输出语句 | `> "Hello World!";` |
| `[变量] < <输出提示>;` | 输入语句 | `input < "请输入";` |
| `<变量名> <值>;` | 创建变量(其实相当于一个特殊的列表) | `a 24;` |
| `{<列表名>} <值1> <值2>...;` | 列表 | `{list} 1 1;` |
| `{<列表名>}[<索引>];` | 列表访问 | `{list}[0];` |
| `{<列表名>}[<索引>] <值>;` | 列表元素赋值 | `list[0] 1;` |
| `+ - * /` | 仅支持四则运算 | `1 + 3;` |
| `<条件> ? <真分支> : <假分支>;` | 条件判断 (If) | `a ?= 1 : > "是"; : > "不是":;` |
| `:<语句>:;` | 死循环 | `:a + 1; :;` |
| `!;` | 中断/跳出 (Break) | `!;` |
| `! (<[表达式]>);` | !作为返回值时 | `! (a + b);` |
| `?=` | 等于 (Equal) | `x ?= 10;` |
| `?<` | 小于 | `x ?< 10;` |
| `?>` | 大于 | `x ?> 10;` |
| `<函数名> [<参数1>, <参数2> ... <参数n>]: <函数体> !<返回值>;:` | 函数(Function) | `add a b : !a + b; :` |
| `<函数名> [<参数1>, <参数2> ... <参数n>];` | 函数调用(Function Call) | `> add 1 1;` |

开源协议

本项目遵循AGPL协议开源

---
Copyright © 2026, 2027 alittleshark-dev
