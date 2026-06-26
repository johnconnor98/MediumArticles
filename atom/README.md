<!-- LOGICPP-EXPORT
topic: atom
medium-title: std::atomic in C++ — Lock-Free Operations, Memory Orders, and compare_exchange Explained
medium-url: https://medium.com/@chetanp.verma98/std-atomic-in-c-lock-free-operations-memory-orders-and-compare-exchange-explained-28c4e5aa0672
uploaded: 2026-06-26
published: Sun, 21 Jun 2026 03:31:01 GMT
-->

> 📝 Originally published on [Medium](https://medium.com/@chetanp.verma98/std-atomic-in-c-lock-free-operations-memory-orders-and-compare-exchange-explained-28c4e5aa0672).

# std::atomic in C++ — Lock-Free Operations, Memory Orders, and compare_exchange Explained

*Synchronize without mutexes when the operation fits. atomics, memory orders, and why trivially copyable types matter.*

---

![cover cpp atomic](images/cover-cpp-atomic.png)

---

Two threads increment a counter. You reach for a mutex — correct, but heavy.

For a **single integer** or flag, **`std::atomic`** gives **lock-free, thread-safe** operations without locking. No `lock()`. No kernel transition. Hardware atomic instructions instead.

But atomics are not "mutex but smaller." Wrong type, wrong memory order, or wrong `compare_exchange` pattern — and you still get races or subtle ordering bugs.

---

## Why This Matters

**Atomic operation:** an operation that **cannot be observed partially** by another thread — lock-free thread-safe updates at the hardware level.

Use atomics for:

- Counters, flags, reference counts
- Lock-free queues and spinlocks (advanced)
- Avoiding mutex overhead on **simple** shared state

Use mutexes when:

- Multiple variables must stay **consistent together**
- Critical sections are **complex**

---

## Basic atomic Usage

```cpp
#include <atomic>
#include <iostream>
#include <thread>

std::atomic<int> counter{0};

void increment() {
    counter.fetch_add(1);
    // or: ++counter;
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);
    t1.join();
    t2.join();
    std::cout << counter << '\n';  // 2
}
```

**`fetch_add`** — read, add, return old value (RMW operation).

**`operator++`** — also atomic for `atomic<int>`.

![atomic vs mutex](images/01-atomic-vs-mutex.png)

---

## What Types Can Be atomic?

### Built-in (always available)

`int`, `bool`, `long`, pointers (`atomic<T*>`), etc.

### User-defined — must be trivially copyable

```cpp
struct Point { int x; int y; };  // OK — bitwise copyable
std::atomic<Point> p;
```

**NOT OK:**

```cpp
struct Bad { std::string s; };  // NOT trivially copyable — heap data
// std::atomic<Bad> b;  // undefined / ill-formed for non-trivial types
```

**Trivially copyable means:**

- No user-defined copy/move constructor or destructor
- No virtual functions
- Can be copied **bitwise** (like `memcpy`)

![trivially copyable](images/02-trivially-copyable.png)

---

## is_lock_free() — Don't Assume

```cpp
std::atomic<int> a{0};
std::atomic<Point> p{};

std::cout << a.is_lock_free() << '\n';  // often 1 (true)
std::cout << p.is_lock_free() << '\n';  // may be 0 on some platforms
```

**Lock-free** means hardware atomics — no internal mutex.

Larger or custom structs may **fall back to locking** inside the compiler's `atomic` implementation. **Platform-dependent.**

CPUs natively support certain sizes (often 1, 2, 4, 8 bytes). An 8-byte `Point` might be lock-free on your machine but not another.

![is lock free](images/03-is-lock-free.png)

---

## Core Operations

| Operation | Typical use |
|-----------|-------------|
| `load()` | Read |
| `store(val)` | Write |
| `++` / `--` | Integer increment/decrement |
| `fetch_add(n)` | Integer add-and-fetch |
| `exchange(val)` | Swap and return old |
| `compare_exchange_weak/strong` | Lock-free CAS |

**Note:** `fetch_add` / `++` are for **integral** atomics. Custom types use load/store/exchange/CAS.

---

## compare_exchange: weak vs strong

**Canonical pattern (update only if value unchanged):**

```cpp
int expected = 5;
int desired = 10;
if (a.compare_exchange_strong(expected, desired)) {
    // success: a was 5, now 10
} else {
    // failed: expected updated to current value of a
}
```

### compare_exchange_weak

- May **spuriously fail** even when value matches (hardware optimization)
- Use in a **loop**:

```cpp
int expected = a.load();
while (!a.compare_exchange_weak(expected, expected + 1)) {
    // retry with updated expected
}
```

### compare_exchange_strong

- **Never** fails spuriously — fails only if value ≠ expected
- Use in **`if`** — no loop required
- **Slower** on some CPUs — compiler may retry internally on weak-only hardware

![compare exchange](images/04-compare-exchange.png)

**Interview line:** weak maps closer to hardware; strong is simpler logic but can cost more.

---

## Memory Orders

Default operations use **`memory_order_seq_cst`** — strongest, **slowest**.

You can pass explicit orders to `load`, `store`, `fetch_add`, `compare_exchange`:

### memory_order_relaxed

- **Atomicity only** — no ordering or synchronization between threads
- No guarantees about visibility of **other** memory
- Never mix relaxed atomics with mutex-protected invariants without careful design

### memory_order_acquire

- **Nothing after** this operation can be reordered **before** it
- Use when **acquiring** a lock / reading a synchronization flag

### memory_order_release

- **Nothing before** this operation can be reordered **after** it
- Use when **releasing** a lock / publishing data to other threads

### memory_order_acq_rel

- Acquire + release — read-modify-write ops like `fetch_add`

### memory_order_seq_cst (default)

- **Strongest** — global total order of all seq_cst atomics
- All threads agree on operation order
- Example guarantee: if thread A does `x.store(1)` then `y.store(1)`, no thread sees `y==1` before `x==1`
- **Slowest** — use when you don't know what you need; optimize later with profiling

![memory orders](images/05-memory-orders.png)

```cpp
a.store(1, std::memory_order_relaxed);
flag.store(true, std::memory_order_release);  // publish
```

![seq cst ordering](images/06-seq-cst-ordering.png)

---

## Code Examples: Three Tiers

### Beginner — atomic counter

```cpp
std::atomic<int> count{0};
++count;
```

### Practical — shutdown flag

```cpp
std::atomic<bool> shutdown{false};
// worker checks: while (!shutdown.load()) { ... }
```

### Idiomatic — CAS retry loop (lock-free increment pattern)

```cpp
void lock_free_increment(std::atomic<int>& a) {
    int expected = a.load(std::memory_order_relaxed);
    while (!a.compare_exchange_weak(expected, expected + 1,
            std::memory_order_release, std::memory_order_relaxed)) {}
}
```

---

## Common Mistakes

1. **`atomic<StructWithString>`** — not trivially copyable
2. **Assuming `is_lock_free()` always true** — check on target platforms
3. **Using relaxed everywhere for speed** — breaks synchronization with non-atomic data
4. **`compare_exchange_strong` in a loop** — use weak in loops
5. **Replacing every mutex with atomic** — multi-variable invariants need mutex or careful lock-free design

---

## atomic vs mutex (Interview)

| | `std::atomic` | `std::mutex` |
|---|---------------|--------------|
| Scope | Usually single variable | Arbitrary critical section |
| Blocking | Lock-free (often) | Blocks threads |
| Kernel | Usually avoided | May enter kernel |
| Complexity | High for non-trivial logic | Lower for complex state |
| Memory ordering | You choose (or default seq_cst) | Full critical section protection |

Mutex implementations often use atomics internally — but atomics alone don't replace mutex for complex sections.

---

## Best Practices

1. **Default `atomic<int>` / flags** — fine with default seq_cst while learning
2. **Check `is_lock_free()`** for performance-critical custom types
3. **Only trivially copyable** types in `atomic<T>`
4. **Use `compare_exchange_weak` in loops**, strong in `if`
5. **Relax memory orders only with profiling and understanding** — not for "free speed"
6. **Spinlock implementation** — built from atomics (separate video in your series)

---

## Quick Reference

![quick reference](images/07-quick-reference.png)

| Need | Tool |
|------|------|
| Simple counter | `atomic<int>` + `fetch_add` / `++` |
| Flag / done signal | `atomic<bool>` |
| Lock-free update | `compare_exchange_weak` loop |
| Strongest ordering | `memory_order_seq_cst` (default) |
| Publish data | `release` store + `acquire` load |

---

## Summary

- **Atomic ops** are indivisible — no partial observation by other threads
- **`atomic<T>`** requires **trivially copyable** `T` for custom types
- **`is_lock_free()`** — verify on target hardware; not guaranteed for structs
- **`compare_exchange_weak`** — loop; **strong** — one-shot `if`
- **Memory orders:** relaxed → acquire/release → seq_cst (default, strongest, slowest)
- **Atomics for simple ops; mutex for complex invariants**

---

## One Question for You

Have you ever used `memory_order_relaxed` and gotten a heisenbug — or do you always stick with seq_cst?

---

## Want to See This Compiled and Stepped Through?

Watch the full atomic operations walkthrough on Logicpp: [atomic in C++](https://www.youtube.com/@Logicpp)

Full threading series: [Multithreading playlist](https://www.youtube.com/playlist?list=PLFQk306RkiqZqx2aKOes1i-R-kxPeDWcg)

Subscribe: [@Logicpp](https://www.youtube.com/@Logicpp)

---
