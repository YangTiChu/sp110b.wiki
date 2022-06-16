這個簡單的編譯器可以編譯我們在JavaScript中使用Swift的尾閉包語法，將其變成正常的JavaScript語法。

關於Swift的閉包如果你不是很理解，可以參考Swift關於[閉包](https://docs.swift.org/swift-book/LanguageGuide/Closures.html)的文檔

通過這個編譯器我們可以將下面的代碼：

```
a(){}
```

轉換為：


```
a(() => {});
```
或者將：


```
a(1, "hello"){ b, c in
    d()
    d{}
    d(1, "hello")
    d(1, "hello"){}
    d(1, "hello"){ e, f in
        g()
    }
}
```

轉換為：

```
a(1, "hello", (b, c) => {
    d();
    d(() => {});
    d(1, "hello");
    d(1, "hello", () => {});
    d(1, "hello", (e, f) => {
        g()
    })
})
```