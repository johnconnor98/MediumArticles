<!-- LOGICPP-EXPORT
topic: inheritance
medium-title: C++ Inheritance in Depth — Types, Access Specifiers, Order, and Every Structure Trap
medium-url: PENDING
uploaded: 2026-06-24
-->

> 📝 *Originally published on Medium — link coming soon.*

# C++ Inheritance in Depth — Types, Access Specifiers, Order, and Every Structure Trap

*Inheritance is how C++ expresses "is-a" relationships and shares code across a class hierarchy — get the access mode, construction order, or diamond layout wrong and the whole design breaks.*

---

![cover cpp inheritance](images/cover-cpp-inheritance.png)

---

You have a `Shape`. You add `Circle` and `Rectangle`. They share behavior, they extend behavior, and callers should be able to treat them as `Shape` when drawing on screen.

That is **inheritance** — a derived class **inherits** members from a base class and can **extend or replace** behavior. It is one of the pillars of object-oriented C++ — and one of the most tested topics in interviews.

This guide covers **inheritance in depth**: types, access specifiers, construction/destruction order, function hiding, multiple inheritance, the diamond problem, virtual inheritance, and when **composition beats inheritance**.

**Polymorphism and `virtual`?** Only the basics here — enough to see how inheritance and runtime dispatch connect. A **separate follow-up article** will cover vtables, abstract classes, casting, and polymorphism in full.

**Related:** [constructors in inheritance](../constructor/README.md) | [virtual destructors](../destructor/README.md) | [design patterns](../design_example/README.md)

**Table of contents:**
1. Fundamentals and IS-A
2. Types of inheritance
3. Access specifiers
4. Construction and destruction order
5. Polymorphism and virtual (basics only)
6. Multiple inheritance and diamond problem
7. Composition vs inheritance
8. Common mistakes and quick reference

---

## What Is Inheritance?

```cpp
class Animal {
public:
    void breathe() { std::cout << "breathing\n"; }
};

class Dog : public Animal {
public:
    void bark() { std::cout << "woof\n"; }
};

int main() {
    Dog d;
    d.breathe();  // inherited from Animal
    d.bark();     // Dog's own method
}
```

**Syntax:**

```cpp
class Derived : access-specifier Base {
    // ...
};
```

**IS-A relationship:** a `Dog` **is an** `Animal`. Code expecting an `Animal` can work with a `Dog` (with public inheritance).

**What derived gets:**
- Non-private members of base (depending on access specifier)
- Type relationship for casting and polymorphism
- Responsibility to initialize base subobject in constructors

**What inheritance is NOT:**
- Automatic "has-a" reuse — that is **composition**
- Copying all implementation safely — watch object layout and value-copy traps
- Always the right design — prefer composition when you do not need substitutability

![inheritance types](images/01-inheritance-types.png)

---

## Types of Inheritance

### 1. Single inheritance

One base, one derived. The default mental model.

```cpp
class Employee { /* ... */ };
class Manager : public Employee { /* ... */ };
```

### 2. Multilevel inheritance

Chain across generations.

```cpp
class Person { };
class Employee : public Person { };
class Manager : public Employee { };
```

Construction: `Person` → `Employee` → `Manager`  
Destruction: reverse.

### 3. Hierarchical inheritance

One base, multiple derived classes.

```cpp
class Shape { };
class Circle : public Shape { };
class Square : public Shape { };
```

Foundation for shared base types (e.g. `Shape` with many derived shapes).

### 4. Multiple inheritance

More than one direct base.

```cpp
class Printable { };
class Serializable { };
class Document : public Printable, public Serializable { };
```

Powerful but introduces **ambiguity** and the **diamond problem** (covered later).

### 5. Hybrid

Real systems mix patterns — e.g. hierarchical + multiple. Design for clarity, not diagram aesthetics.

---

## Access Specifiers — public, protected, private Inheritance

The **access specifier on inheritance** controls how base members appear **inside the derived class's relationship to the outside world**.

![access specifiers](images/02-access-specifiers.png)

| Base member | `public` inheritance | `protected` inheritance | `private` inheritance |
|-------------|---------------------|-------------------------|-------------------------|
| `public` | stays `public` in Derived | becomes `protected` | becomes `private` |
| `protected` | stays `protected` | stays `protected` | becomes `private` |
| `private` | not accessible in Derived | not accessible | not accessible |

### public inheritance — IS-A (default for polymorphism)

```cpp
class Base { public: void f(); };
class Derived : public Base { };

Base* p = new Derived();  // OK - IS-A
```

Use when **Derived is-a Base** and should be substitutable wherever Base is used.

### protected inheritance — rare

Implementation inheritance within a hierarchy. Outside code cannot treat `Derived` as `Base`.

### private inheritance — implemented-in-terms-of

```cpp
class Stack : private std::vector<int> {
public:
    void push(int x) { push_back(x); }  // using vector's push_back
};
```

```cpp
Stack s;
std::vector<int>* v = &s;  // ERROR - not IS-A
```

Often **composition** (`vector<int> data;`) is clearer than private inheritance.

### Member access recap (inside classes)

| Access | Base class | Derived class | Outside |
|--------|------------|---------------|---------|
| `public` | yes | yes | yes |
| `protected` | yes | yes | no |
| `private` | yes | no | no |

**Note:** `private` base members are never accessible in derived — but may still affect layout and friendship.

---

## Construction and Destruction Order

![ctor dtor order](images/03-ctor-dtor-order.png)

### Construction — top down

1. Base subobject constructed (base member initializer list, then base ctor body)
2. Derived members constructed (declaration order)
3. Derived constructor body runs

```cpp
class Base {
public:
    Base() { std::cout << "Base ctor\n"; }
};

class Derived : public Base {
public:
    Derived() : Base() {
        std::cout << "Derived ctor\n";
    }
};
```

**Output:** `Base ctor` then `Derived ctor`

### Base has no default constructor?

Derived **must** call a base constructor in the initializer list:

```cpp
class Base {
public:
    Base(int id) { /* ... */ }
};

class Derived : public Base {
public:
    Derived() : Base(42) { }  // REQUIRED
};
```

Forget `: Base(42)` → compile error.

### Destruction — bottom up

1. Derived destructor body
2. Derived members destroyed (reverse declaration order)
3. Base subobject destroyed

**Output for local `Derived d`:** `Derived dtor` then `Base dtor`

### Multiple bases

Bases constructed **left to right** in the base list; destroyed **reverse**.

```cpp
class Derived : public BaseA, public BaseB { };
// ctor: BaseA, BaseB, Derived members, Derived body
// dtor: ~Derived, ~BaseB, ~BaseA
```

### Virtual calls during construction/destruction

Calling a **virtual** function from a base constructor runs the **base version**, not the derived override. The derived subobject does not exist yet (or is already destroyed). Never rely on polymorphism in constructors/destructors.

Full constructor/destructor deep dives: [constructors](../constructor/README.md) | [destructors](../destructor/README.md)

---

## Polymorphism and Virtual — Basics Only

> **Coming next:** a dedicated article on runtime polymorphism — vtables, abstract classes, `override`/`final`, object slicing, `dynamic_cast`, and RTTI.

Inheritance is the **structure** polymorphism builds on. You only need these essentials here; the follow-up article goes deep.

![polymorphism vtable](images/04-polymorphism-vtable.png)

### Function hiding (no `virtual`)

```cpp
class Base {
public:
    void draw() { std::cout << "Base draw\n"; }
};

class Derived : public Base {
public:
    void draw() { std::cout << "Derived draw\n"; }  // hides Base::draw
};

Derived d;
d.draw();           // Derived draw

Base* p = &d;
p->draw();          // Base draw — static type of p is Base*
```

Same name without `virtual` → derived **hides** the base function. The call is resolved at **compile time** from the pointer/reference type.

Call the base version explicitly: `d.Base::draw();`

### `virtual` — the one-line idea

Mark a base function `virtual` and a derived class can **override** it. Calls through a **base pointer or reference** then use the **actual object type** at runtime.

```cpp
class Base {
public:
    virtual void draw() { std::cout << "Base draw\n"; }
    virtual ~Base() = default;  // see destructor article
};

class Derived : public Base {
public:
    void draw() override { std::cout << "Derived draw\n"; }
};

Base* p = new Derived();
p->draw();   // Derived draw
delete p;
```

Use **`override`** on derived functions so the compiler catches signature mistakes. Details, vtable layout, and `final` — in the polymorphism article.

### One inheritance trap: object slicing (preview)

```cpp
Derived d;
Base b = d;  // copies only the Base part — Derived slice lost
```

If you need polymorphic behavior, use **pointers or references**, not value copies of derived objects. Full treatment in the polymorphism article.

### What the next article will cover

- vtable / vptr and how dispatch works
- Pure virtual and abstract classes
- `override`, `final`, covariant returns
- Upcasting, downcasting, `dynamic_cast`, RTTI
- Polymorphic containers and interfaces

For now: **`public` inheritance + `virtual` + `virtual ~Base()`** is the usual combo when a base pointer owns derived objects. See [destructors](../destructor/README.md) for the delete-through-base-pointer rule.

---

## Multiple Inheritance and the Diamond Problem

![diamond problem](images/06-diamond-problem.png)

```cpp
class Device { public: int id; };
class Printer : public Device { };
class Scanner : public Device { };

class MultiFunction : public Printer, public Scanner { };

MultiFunction m;
// m.id;  // ERROR - ambiguous: Printer::id or Scanner::id?
```

Two separate `Device` subobjects inside `MultiFunction`.

### Virtual inheritance — fix

```cpp
class Printer : virtual public Device { };
class Scanner : virtual public Device { };
class MultiFunction : public Printer, public Scanner { };
// single shared Device subobject
```

**Rule:** most derived class is responsible for initializing virtual base(s):

```cpp
MultiFunction() : Device(1), Printer(), Scanner() { }
```

Virtual inheritance adds complexity and memory overhead — use when modeling shared abstractions (e.g. interfaces), not by default.

### Mixins and small interfaces

Multiple inheritance works well for **small interface-style bases** (often abstract — covered in the polymorphism article):

```cpp
class Printable { public: virtual void print() = 0; virtual ~Printable() = default; };
class Saveable  { public: virtual void save()  = 0; virtual ~Saveable()  = default; };
class Report : public Printable, public Saveable { /* ... */ };
```

Avoid deep diamond hierarchies in application code when composition or aggregation works.

---

## Other Inheritance Rules Worth Knowing

### Static members

**Not duplicated** per derived object — one `static` member per class hierarchy level, shared across instances of that class.

```cpp
class Base { public: static int count; };
class Derived : public Base { };
// Base::count and Derived::count refer to Base's static if not hidden
```

### Friends

**Friendship is not inherited.** If `Base` friends `Foo`, `Derived` does not automatically friend `Foo`.

### Assignment

`operator=` is **not virtual** by default. Polymorphic assignment is tricky — covered with polymorphism patterns in the follow-up article.

### `using` declarations — unhide overloads

```cpp
class Derived : public Base {
public:
    using Base::foo;  // bring all Base::foo overloads into scope
    void foo(int x);  // add overload without hiding Base::foo()
};
```

---

## Composition vs Inheritance

| | Inheritance (IS-A) | Composition (HAS-A) |
|---|-------------------|---------------------|
| Relationship | substitutable interface | owns or uses another type |
| Coupling | tighter | looser |
| Runtime polymorphism | needs `virtual` (separate article) | needs interfaces / templates |
| When to use | true subtype, Liskov holds | reuse implementation only |

```cpp
// Composition - often clearer
class Car {
    Engine engine;  // HAS-A
public:
    void start() { engine.ignite(); }
};
```

**Guideline:** if you cannot say "Derived **is a** Base" without lying, use composition.

---

## Code Examples: Three Tiers

### Beginner — extend a base class

```cpp
class Employee {
protected:
    std::string name;
public:
    Employee(std::string n) : name(std::move(n)) {}
    void print() const { std::cout << name << '\n'; }
};

class Manager : public Employee {
    int teamSize;
public:
    Manager(std::string n, int team)
        : Employee(std::move(n)), teamSize(team) {}
    void print() const {
        Employee::print();
        std::cout << "team: " << teamSize << '\n';
    }
};
```

### Practical — initialize base from derived

```cpp
class Account {
protected:
    int id;
public:
    Account(int id) : id(id) {}
};

class SavingsAccount : public Account {
    double rate;
public:
    SavingsAccount(int id, double rate)
        : Account(id), rate(rate) {}  // must init base
};
```

### Idiomatic — private inheritance vs composition

```cpp
// HAS-A is often clearer than private inheritance
class Stack {
    std::vector<int> data;
public:
    void push(int x) { data.push_back(x); }
    int pop() {
        int v = data.back();
        data.pop_back();
        return v;
    }
};
```

For polymorphic `Shape` / `Circle` examples, see the upcoming polymorphism article.

---

## Common Mistakes

1. **Not initializing base** when base lacks default ctor
2. **Private/protected inheritance** when you meant IS-A — outsiders cannot upcast
3. **Assuming hidden function is an override** — without `virtual`, no runtime dispatch
4. **Calling virtual from constructor** — only base version runs (see constructor article)
5. **Diamond ambiguity** — duplicate base subobjects without virtual inheritance
6. **Multiple inheritance of heavy stateful bases** — prefer composition
7. **Using inheritance only to reuse code** — composition is often cleaner
8. **Forgetting `virtual ~Base()`** when deleting derived via base pointer — see [destructors](../destructor/README.md)
9. **Object slicing** — `Base b = derived;` — preview only; full topic in polymorphism article
10. **Confusing function hiding with overriding** — same name is not enough; need `virtual`

---

## Quick Reference

![quick reference](images/07-quick-reference.png)

| Topic | Rule |
|-------|------|
| IS-A | `public` inheritance |
| Ctor order | Base → Derived |
| Dtor order | Derived → Base |
| Base init | `: Base(args)` in derived ctor |
| Hiding | same name, no `virtual` |
| Runtime dispatch | `virtual` + base ptr/ref (basics — see next article) |
| Diamond | `virtual` inheritance |
| Code reuse | consider composition first |

---

## Summary

- **Inheritance** models **IS-A**, shares interface and implementation
- **public / protected / private** inheritance control how base members appear in derived
- **Construct bases first**, destroy derived first; initialize base in ctor init list
- **Function hiding** vs **`virtual` override** — only basics here; polymorphism article next
- **Multiple inheritance** needs care; **virtual inheritance** solves diamond duplication
- **Composition** often beats inheritance for code reuse alone
- Pair with **constructors**, **destructors**, and the upcoming **polymorphism** article for full OOP

---

## One Question for You

Which inheritance trap hit you hardest — forgetting to init the base, the diamond ambiguity, or private inheritance when you meant IS-A?

---

## Want to See This Compiled and Stepped Through?

Watch on Logicpp: [@Logicpp](https://www.youtube.com/@Logicpp)

OOP playlist: [OOP in C++](https://www.youtube.com/playlist?list=PLFQk306RkiqYpNjTnWtlsKkt3jLudcio_)

**Series:** [Constructors](../constructor/README.md) → [Destructors](../destructor/README.md) → **Inheritance (this article)** → Polymorphism (coming soon)

Subscribe: [@Logicpp](https://www.youtube.com/@Logicpp)

---
