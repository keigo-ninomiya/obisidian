
``` python
names = ["Alice", "Bob", "Charlie"]
scores = [85, 92, 78]

# 2つのリストを同時に取り出す
for name, score in zip(names, scores):
    print(f"{name}さんの得点は {score} 点です。")
```