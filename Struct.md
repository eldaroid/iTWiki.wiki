Mutating func

У нас есть структура, которая может считать площадь и в ней никакие переменные не меняются. 
```
struct Rectangle {
    var width = 1
    var height = 1
    func area() -> Int {
        return width * height
    }
}
```

Но! Если нам нужна функция, которая изменяет переменные, то нужно использовать mutating.

Функция по масштабированию прямоугольника.
```
struct Rectangle {
    var width = 1
    var height = 1
    mutating func scaleBy(value:Int) -> Int {
        width *= value
        height *= value
    }
}
```


