## Struct

1. :heavy_check_mark: [100 Days of SwiftUI. Day 8: Structs, properties, and methods](https://www.hackingwithswift.com/100/swiftui/8)
2. :heavy_check_mark: [100 Days of SwiftUI. Day 9: Access control, static properties, and laziness](https://www.hackingwithswift.com/100/swiftui/9)

Структуры позволяют нам создавать собственные типы данных из нескольких небольших типов. Например, вы можете объединить три строки и логическое значение и сказать, что это представляет пользователя в вашем приложении.

### Иерархия структуры

Если нам необходимо использовать структуру в другой области видимости и по иерархии выше, то нам необходимо использовать `import Assessment` там, где мы будем использовать эту структуру. 
И саму структуру поменять на `public struct`, а также внутри использовать `public init() {}` + SwiftUI `public var body: some View`

---
## Func
### Mutating func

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

Поэтому если мы будем использовать let вместо var. 

```
let MyRect = Rectangle(width: 100, height: 100)
MyRect.scaleBy(3)
```
Будет ошибка компиляции, потому что мы пытаемся константную переменную изменить.

---
## Protocol
That not actually built into Swift or anything. All that does is look for this method. So any two, any class can use can do == as long as you implements this protocol. So this protocol is required to make the Hashable work, but it also makes the == operator work. 










