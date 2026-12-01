```bre
new fruits = ["Banana", "Apple", "Melon"]


proto fruits[0] // "Banana"
proto fruits[0, 2] // ["Banana", "Melon"]


new list = [10, "Anna", "John", "Anna", 50]
proto list[="Anna"=] // ["Anna", "Anna"]

proto list[=typeof this == #int, "Anna"=] // [10, 50, "Anna"]

```
