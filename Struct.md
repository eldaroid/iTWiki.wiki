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

Функция фактически изменяет переменные ширины и высоты прямоугольника.

Поэтому если использовать let вместо var. 

```
let MyRect = Rectangle(width: 100, height: 100)
MyRect.scaleBy(3)
```
Ошибка компиляции, потому что мы пытаемся константную переменную изменить
