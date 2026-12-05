# numbertheory.vt — Vortex Number Theory Library

> A single-file elementary number theory library for the Vortex scripting language: primality, sieving, factorization, divisors, Euler's totient, and modular arithmetic.

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## Features

- ✅ **Primality** — `is_prime`, `next_prime`, `primes_below` (sieve of Eratosthenes)
- ✅ **Factorization** — `factorize` returning `[prime, exponent]` pairs, plus `divisors` and `num_divisors`
- ✅ **Totient** — `phi(n)` (Euler's totient function)
- ✅ **Modular arithmetic** — `modpow` (fast modular exponentiation), `modinv` (extended Euclid)
- ✅ **Integer helpers** — `gcd` and `lcm` (wrappers around the `math` built-ins)
- ✅ **Typed exceptions** — invalid ranges and non-invertible values raise `ValueError`
- ✅ **Single file** — no build step required; just `import numbertheory;`

---

## Quick Start

`numbertheory.vt` is a **single-file module**; copy `src/main.vt` into your project as `numbertheory.vt`:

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

## API Reference

All integer functions operate on `long`.

### Primality

| Function | Returns | Description |
| --- | --- | --- |
| `is_prime(n)` | `bool` | `true` when `n` is prime |
| `next_prime(n)` | `long` | Smallest prime strictly greater than `n` |
| `primes_below(n)` | `list` | All primes `< n`, ascending |

```vt
print(numbertheory.is_prime(2));      # true
print(numbertheory.is_prime(91));     # false
print(numbertheory.next_prime(100));  # 101
```

### Factorization and Divisors

| Function | Returns | Description |
| --- | --- | --- |
| `factorize(n)` | `list` | Factors as `[[p, e], ...]`, ascending by prime; requires `n >= 2` |
| `divisors(n)` | `list` | All positive divisors, ascending; requires `n >= 1` |
| `num_divisors(n)` | `long` | Number of positive divisors |

```vt
print(numbertheory.factorize(360));      # [[2, 3], [3, 2], [5, 1]]
print(numbertheory.divisors(28));        # [1, 2, 4, 7, 14, 28]
print(numbertheory.num_divisors(28));    # 6
```

### Totient

| Function | Returns | Description |
| --- | --- | --- |
| `phi(n)` | `long` | Euler's totient function; requires `n >= 1` |

```vt
print(numbertheory.phi(1));    # 1
print(numbertheory.phi(36));   # 12
```

### Modular Arithmetic

| Function | Returns | Description |
| --- | --- | --- |
| `modpow(base, exp, mod)` | `long` | `base ** exp % mod` by repeated squaring; `mod > 0`, `exp >= 0` |
| `modinv(a, mod)` | `long` | Modular inverse of `a` modulo `mod`; throws when `gcd(a, mod) != 1` |

```vt
print(numbertheory.modpow(2, 10, 1000));   # 24
print(numbertheory.modinv(3, 11));         # 4
print(numbertheory.modinv(17, 3120));      # 2753
```

### Integer Helpers

| Function | Returns | Description |
| --- | --- | --- |
| `gcd(a, b)` | `long` | Greatest common divisor (via `math.gcd`) |
| `lcm(a, b)` | `long` | Least common multiple (via `math.lcm`) |

### Exceptions

| Scenario | Thrown |
| --- | --- |
| `factorize(n)` with `n < 2` | `ValueError("NumberTheory: factorize requires n >= 2")` |
| `divisors(n)` / `phi(n)` with `n < 1` | `ValueError("NumberTheory: ... requires n >= 1")` |
| `modpow` with `mod <= 0` or `exp < 0` | `ValueError("NumberTheory: modulus must be positive")` / `"exponent must be non-negative"` |
| `modinv` with `mod <= 0` | `ValueError("NumberTheory: modulus must be positive")` |
| `modinv(a, mod)` when no inverse exists | `ValueError("NumberTheory: inverse does not exist")` |

All are typed exceptions and can be filtered with `catch (ValueError e)`.

---

## Examples

### Prime Search

```vt
import numbertheory;

print(numbertheory.primes_below(50));
# [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47]

print(numbertheory.next_prime(1000));   # 1009
```

### Prime Factorization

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

### Modular Cryptography Building Blocks

```vt
import numbertheory;

# RSA-style: p=61, q=53, n=3233, phi(n)=3120, e=17
long d = numbertheory.modinv(17, 3120);
print(d);                                        # 2753
long c = numbertheory.modpow(65, 17, 3233);
print(c);                                        # 2790
print(numbertheory.modpow(c, d, 3233));          # 65
```

### Error Handling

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

## Design Notes

### Integer Semantics

All arithmetic uses Vortex's 64-bit `long`. Intermediate products in `modpow`, `phi`, and `factorize` are reduced modulo the operand (`modpow`) or divided early, but values outside the 64-bit range still wrap around as two's complement, consistent with the rest of Vortex.

### Algorithms

- `is_prime` — trial division by `2` and odd numbers up to `sqrt(n)`.
- `primes_below` — sieve of Eratosthenes (memory `O(n)`).
- `factorize` — trial division; the returned list always contains primes in ascending order.
- `phi` — uses the factorization `n * Π(1 - 1/p)`.
- `modpow` — square-and-multiply with `long` arithmetic.
- `modinv` — iterative extended Euclidean algorithm.

`divisors` collects factor pairs up to `sqrt(n)` and sorts the result with an insertion sort.

### Exceptions

Invalid inputs are rejected with `ValueError` rather than returning sentinel values, so callers can distinguish "no answer" from a real result.

### Dependencies

Depends only on the built-in `math` module (`gcd`, `lcm`). No external DLLs and no build step.

---

## License

GNU Lesser General Public License v3.0 — see [LICENSE](LICENSE).

---

## Contributing

Issues and PRs are welcome. When submitting, please:

1. Keep `src/main.vt` as a **single file**
2. Verify behaviour with the `vortex` interpreter before opening a PR
3. Keep existing function signatures stable — they are part of the public API

---

## See Also

- [Vortex main repository](https://www.github.com/i8doney/vortex)
- [Vortex language reference](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex usage guide](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs library repository](https://www.github.com/i8donkey/vortex-libs)
