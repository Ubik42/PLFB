# PLFB

本科《生物信息编程》（PLFB）课程的 C 语言实验与大作业代码：包括 GenBank 转 FASTA、DNA 序列的暴力与 KMP 匹配、数组算法练习，以及基于种子匹配的 FASTQ 中 DNA 序列压缩与解压缩。

> **English summary:** C code for an undergraduate bioinformatics programming course (PLFB). Labs cover command-line string handling, process memory layout, a GenBank-to-FASTA converter built with static libraries, brute-force vs. KMP pattern matching on random DNA sequences (CMake), and array algorithm exercises. The final project compresses and decompresses DNA sequences from a FASTQ file with a seed-matching scheme. Coursework only, not maintained.

## 项目性质

- 本科课程作业，保存课堂实验与大作业记录，不再维护。
- 代码为学习过程中的实现，部分程序含 Windows 绝对路径或已知问题（见各目录说明），需要改路径后再编译。

## 目录结构

| 目录 | 内容 |
| --- | --- |
| `lab2/` | 命令行参数练习：`10.c` 把十进制字符串转为二进制输出，`11.c` 判断子串是否存在 |
| `lab3/` | `test.c` 打印全局变量、静态变量、栈变量和字符串常量的地址，观察进程内存布局 |
| `lab4/` | GenBank 转 FASTA：`src/genbank.c`、`src/fasta.c` 编译为静态库 `lib/libgenbank.a`、`lib/libfasta.a`；读取 `data/genbank/NM000207.gb`，提取 ORIGIN 序列，解析 gene、mRNA、CDS 的序列与 `/gene` 属性，把 CDS 按密码子表翻译为氨基酸。详见 `lab4/说明.txt` |
| `lab5/` | 生成 10 条随机序列写入 FASTA 文件，分别用暴力查找和 KMP 算法匹配模式串；用 CMake 构建 |
| `lab6/` | 数组算法：最大子数组和、数组中最大差值、两数之和（暴力法与双指针）、快速排序 |
| `project/` | 大作业：FASTQ 中 DNA 序列的压缩与解压缩，见下文 |

## 大作业：DNA 序列压缩（`project/`）

1. `preprocess.c`：从 `data/BA1.fastq` 分离 DNA 序列和非序列信息，序列统一转为大写。
2. `compress.c`：以固定长度的片段作为种子，在序列中出现次数达到阈值时进行替换压缩，输出压缩结果 `done.txt` 和种子及位置信息 `seed.txt`。
3. `decompress.c`：根据 `seed.txt` 把 `done.txt` 还原为原序列 `decompression.txt`。

设计说明见 `project/README.md`，伪代码见 `project/Pseudocode.md`。

## 编译与运行（Quick Start）

lab5 使用 CMake 构建：

```bash
cd lab5 && mkdir -p build && cd build
cmake .. && make && ./match
```

大作业先把 `main.c` 和 `src/*.c` 中的 Windows 绝对路径改为本地路径，再用 makefile 编译：

```bash
cd project
make
./main
```

单文件实验直接用 gcc 编译，例如 lab2：

```bash
gcc lab2/10.c -o lab2/10.out && ./lab2/10.out 42
```

`lab4/bin/transform.static` 为已编译的静态链接程序，在 Linux 下运行可由 `NM000207.gb` 生成 `NM000207.fasta`。

## 许可证（License）

本仓库代码以 [MIT 许可](LICENSE) 发布。
