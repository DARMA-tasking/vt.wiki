## Policies for C++ Code

### Use `explicit` for constructors

Unless a constructor is intended to have implicit conversion semantics, use `explicit` for single argument constructors for all classes.

### Use `cstdint` typedefs for integers

- Unless you are using a normal 32-bit `int`, use the typedefs in `cstdint` for all other combinations. Using `unsigned`, `long long`, `long`, and so on can vary across platforms are in general and less descriptive when reading the code. Thus, use the following except for the special case of a normal `int`:

| Signed | Unsigned |
| ---- | ---------- |
| `int8_t` | `uint8_t` |
| `int16_t` | `uint16_t` |
| `int32_t` | `uint32_t` |
| `int64_t` | `uint64_t` |

- For integers that must hold a pointer, always use `uintptr_t` or `intptr_t`.

### Initialize all variables in classes (esp. primitive types)

Even if your constructors sets them, always initialize them. This way if another constructor is added we never have to worry about uninitialized variables.

```C++
struct A {

  A() : a(10), b(4.f) { }

  int a = 0;
  float b = 0;
};
```

### Always use `default` for constructors (and the like) if needed and appropriate

```C++
struct A {
 A() { } // don't do this

 A() = default; // do this!
 A(A const&) = default;
 A(A&&) = default;
 A& operator=(A const&) = default;
};
```

When someone reading the code sees `default` they know exactly what it means rather than an empty constructor. It reduces the overhead of reading code and chance of mistakes. If the default behavior is appropriate, don't include them at all.

Please read the [rule of 3/5/0](https://en.cppreference.com/w/cpp/language/rule_of_three)