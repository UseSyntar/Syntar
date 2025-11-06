# Syntar

Syntar is a **lightweight, modern, C/C#/C++-style programming language** designed to be **fast to compile, expressive, and beginner-friendly**. It combines the familiarity of C-like syntax with minimal boilerplate, optional type inference, and flexible memory management.

---

## 🚀 Key Features

- **C-like syntax**: Curly braces `{}`, semicolons `;`, familiar control structures.
- **Static typing with inference**: Use `var` for inferred types or explicit types like `int`, `float`, `bool`, and `txt`.
- **Flexible text type**: Use `txt` instead of `string` with **dual syntax support**:
  ```Syntar
  var message = txt("Hello, Syntar!");    // constructor style
  var message: txt = "Hello, Syntar!";    // literal + annotation style
  ```
- **Lightweight compilation**: Minimal compile-time overhead, fast builds.
- **Minimal standard library**: Essential functions like `print()`, `len()`, math functions, and array operations.

---

## 🛠 Syntax Examples

### Hello, World!
```Syntar
func main() {
    var message = txt("Hello, Syntar!");
    print(message);

    var farewell: txt = "Goodbye!";
    print(farewell);
}
```

### Variables and Types
```Syntar
var x = 10;         // type inferred
int y = 20;         // explicit integer
float z = 3.14;     // floating-point
bool flag = true;   // boolean
txt greeting = "Hi!";
```

### Functions
```Syntar
func add(int a, int b) -> int {
    return a + b;
}

func main() {
    var sum = add(5, 7);
    print(sum);
}
```

### Loops and Conditionals
```Syntar
for (var i = 0; i < 5; i++) {
    print(i);
}

if (x > y) {
    print("x is bigger");
} else {
    print("y is bigger");
}
```

---

## 📦 Getting Started

1. Clone the repository:
```bash
git clone https://github.com/UseSyntar/Syntar.git
```
2. Follow the **compiler build instructions** in `docs/` (coming soon).
3. Write your first `.syt` program and compile it with:
```bash
syntar hello.syt
```

---

## 📚 Documentation

- Full language specification: [docs/spec.md](docs/spec.md)  
- Syntax reference: [docs/syntax.md](docs/syntax.md)  
- Roadmap & milestones: [docs/roadmap.md](docs/roadmap.md)

---

## 🤝 Contributing

Syntar is open-source! Contributions are welcome:  
- Submit issues for bugs or feature requests.  
- Open pull requests for language features, standard library functions, or compiler improvements.  
- Follow coding guidelines in `CONTRIBUTING.md`.

---

## 🌐 License

Syntar is released under the **HEX License**. See `LICENSE` for details.

---

> Syntar — A sharp, fast, and expressive language for modern developers.
