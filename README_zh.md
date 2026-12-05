# numbertheory.vt — Vortex 数论库

> 面向 Vortex 脚本语言的单文件初等数论库：素性判定、筛法、质因数分解、约数、欧拉函数以及模运算。

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## 特性

- ✅ **素性** — `is_prime`、`next_prime`、`primes_below`（埃拉托斯特尼筛法）
- ✅ **因式分解** — `factorize` 返回 `[质数, 指数]` 对，另有 `divisors` 与 `num_divisors`
- ✅ **欧拉函数** — `phi(n)`
- ✅ **模运算** — `modpow`（快速模幂）、`modinv`（扩展欧几里得）
- ✅ **整数辅助** — `gcd`、`lcm`（封装 `math` 内建）
- ✅ **类型化异常** — 非法范围与不可逆值抛出 `ValueError`
- ✅ **单文件** — 无需构建，`import numbertheory;` 即可使用

---

## 快速开始

`numbertheory.vt` 是一个**单文件模块**：把 `src/main.vt` 复制到你的工程中并命名为 `numbertheory.vt`：

```
my_project/
    main.vt
    numbertheory.vt
```

```vt
import numbertheory;

print(numbertheory.is_prime(97));          # true
print(numbertheory.primes_below(30));      # [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
print(numbertheory.factorize(360));        # [[2, 3], [3, 2], [5, 1]]
print(numbertheory.phi(36));               # 12
print(numbertheory.modpow(2, 10, 1000));   # 24
print(numbertheory.modinv(3, 11));         # 4
```

---

## API 参考

所有整数函数均使用 `long`。

### 素性

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `is_prime(n)` | `bool` | `n` 为质数时返回 `true` |
| `next_prime(n)` | `long` | 严格大于 `n` 的最小质数 |
| `primes_below(n)` | `list` | 所有小于 `n` 的质数（升序） |

```vt
print(numbertheory.is_prime(2));      # true
print(numbertheory.is_prime(91));     # false
print(numbertheory.next_prime(100));  # 101
```

### 因式分解与约数

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `factorize(n)` | `list` | 分解为 `[[p, e], ...]`，按质数升序；要求 `n >= 2` |
| `divisors(n)` | `list` | 全部正约数（升序）；要求 `n >= 1` |
| `num_divisors(n)` | `long` | 正约数个数 |

```vt
print(numbertheory.factorize(360));      # [[2, 3], [3, 2], [5, 1]]
print(numbertheory.divisors(28));        # [1, 2, 4, 7, 14, 28]
print(numbertheory.num_divisors(28));    # 6
```

### 欧拉函数

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `phi(n)` | `long` | 欧拉函数；要求 `n >= 1` |

```vt
print(numbertheory.phi(1));    # 1
print(numbertheory.phi(36));   # 12
```

### 模运算

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `modpow(base, exp, mod)` | `long` | 用平方-乘算法计算 `base ** exp % mod`；要求 `mod > 0`、`exp >= 0` |
| `modinv(a, mod)` | `long` | `a` 模 `mod` 的逆元；`gcd(a, mod) != 1` 时抛出异常 |

```vt
print(numbertheory.modpow(2, 10, 1000));   # 24
print(numbertheory.modinv(3, 11));         # 4
print(numbertheory.modinv(17, 3120));      # 2753
```

### 整数辅助

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `gcd(a, b)` | `long` | 最大公约数（调用 `math.gcd`） |
| `lcm(a, b)` | `long` | 最小公倍数（调用 `math.lcm`） |

### 异常

| 场景 | 抛出 |
| --- | --- |
| `factorize(n)` 且 `n < 2` | `ValueError("NumberTheory: factorize requires n >= 2")` |
| `divisors(n)` / `phi(n)` 且 `n < 1` | `ValueError("NumberTheory: ... requires n >= 1")` |
| `modpow` 且 `mod <= 0` 或 `exp < 0` | `ValueError("NumberTheory: modulus must be positive")` / `"exponent must be non-negative"` |
| `modinv` 且 `mod <= 0` | `ValueError("NumberTheory: modulus must be positive")` |
| `modinv(a, mod)` 不存在逆元 | `ValueError("NumberTheory: inverse does not exist")` |

它们都是类型化异常，可用 `catch (ValueError e)` 精确捕获。

---

## 示例

### 质数搜索

```vt
import numbertheory;

print(numbertheory.primes_below(50));
# [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47]

print(numbertheory.next_prime(1000));   # 1009
```

### 质因数分解

```vt
import numbertheory;

auto fs = numbertheory.factorize(7560);
for (pe in fs) {
    print(pe[0], "^", pe[1]);
}
# 2 ^ 3
# 3 ^ 3
# 5 ^ 1
# 7 ^ 1
```

### 模运算构件（RSA 风格）

```vt
import numbertheory;

# p=61, q=53, n=3233, phi(n)=3120, e=17
long d = numbertheory.modinv(17, 3120);
print(d);                                        # 2753
long c = numbertheory.modpow(65, 17, 3233);
print(c);                                        # 2790
print(numbertheory.modpow(c, d, 3233));          # 65
```

### 异常处理

```vt
import numbertheory;

try {
    numbertheory.factorize(1);
} catch (ValueError e) {
    print("caught:", e);        # caught: NumberTheory: factorize requires n >= 2
}

try {
    numbertheory.modinv(2, 4);
} catch (ValueError e) {
    print("caught:", e);        # caught: NumberTheory: inverse does not exist
}
```

---

## 设计说明

### 整数语义

所有算术均使用 Vortex 的 64 位 `long`。`modpow`、`phi`、`factorize` 中的中间乘积要么按模约简（`modpow`），要么提前整除；但超出 64 位的值仍按二进制补码回绕，与 Vortex 其余部分一致。

### 算法

- `is_prime` —— 试除 `2` 和不超过 `sqrt(n)` 的奇数。
- `primes_below` —— 埃拉托斯特尼筛法（内存 `O(n)`）。
- `factorize` —— 试除法；返回列表中的质数始终升序。
- `phi` —— 使用公式 `n * Π(1 - 1/p)`。
- `modpow` —— 平方-乘算法，`long` 运算。
- `modinv` —— 迭代式扩展欧几里得算法。

`divisors` 收集到 `sqrt(n)` 为止的因子对，再用插入排序整理结果。

### 异常

非法输入统一抛出 `ValueError`，而不是返回哨兵值，以便调用方区分“无解”与真实结果。

### 依赖

仅依赖内置 `math` 模块（`gcd`、`lcm`）。没有外部 DLL，也没有构建步骤。

---

## 许可证

GNU Lesser General Public License v3.0 — 见 [LICENSE](LICENSE)。

---

## 贡献

欢迎提交 Issue 与 PR。提交时请：

1. 保持 `src/main.vt` 为**单文件**
2. 提交前用 `vortex` 解释器验证行为
3. 保持现有函数签名稳定（属于公共 API）

---

## 另见

- [Vortex 主仓库](https://www.github.com/i8doney/vortex)
- [Vortex 语言参考](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex 使用指南](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs 库仓库](https://www.github.com/i8donkey/vortex-libs)
