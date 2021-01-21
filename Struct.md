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