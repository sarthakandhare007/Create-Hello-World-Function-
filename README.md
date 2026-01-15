Here’s a **simple and clean JavaScript solution** for **LeetCode 2667 – Create Hello World Function** 👇

---

## ✅ Problem Summary (Easy)

You need to write a function `createHelloWorld` that:

* Returns **another function**
* The returned function:

  * Can take **any number of arguments**
  * **Always returns `"Hello World"`**, no matter what

---

## ✅ JavaScript Solution

```javascript
var createHelloWorld = function() {
    return function(...args) {
        return "Hello World";
    };
};
```

---

## 🔍 Explanation (Beginner-Friendly)

* `createHelloWorld` returns a **new function**
* The returned function uses `...args`:

  * This allows it to accept **any number of arguments**
* Arguments are **ignored**
* It **always returns** `"Hello World"`

---

## ▶️ Example Usage

```javascript
const f = createHelloWorld();

f();                 // "Hello World"
f({}, null, 42);     // "Hello World"
f(1, 2, 3, 4);       // "Hello World"
```

---
---

If you want the **shortest one-liner version** or explanation of **why closures are used**, just tell me 😊
