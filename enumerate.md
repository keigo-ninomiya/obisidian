
``` python
fruits = ["apple", "banana", "cherry"]

# インデックスと要素を同時に取り出す
for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")
```

``` python
fruits = ["apple", "banana", "cherry"]

# 1からカウントをスタートする
for i, fruit in enumerate(fruits, start=1):
    print(f"第{i}位: {fruit}")
```