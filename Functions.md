1. :heavy_check_mark: [100 Days of SwiftUI. Day 6](https://www.hackingwithswift.com/100/swiftui/6)

Swift позволяет нам использовать функции, как и любой другой тип, например строки и целые числа. Это означает, что вы можете создать функцию и присвоить ее переменной, вызвать эту функцию, используя эту переменную, и даже передать эту функцию другим функциям в качестве параметров. Функции, используемые таким образом, называются замыканиями

## inout

1. :heavy_check_mark: [When should you use inout parameters?](https://www.hackingwithswift.com/quick-start/understanding-swift/when-should-you-use-inout-parameters)
2. :heavy_check_mark: [inout parameters](https://www.hackingwithswift.com/sixty/5/10/inout-parameters)

Параметры функции изменять нельзя, и, чтобы обойти это ограничение, добавим inout-параметр, который допускает изменение. Это тот же указатель в си (*), для передачи переменной в качестве inout необходимо добавить &.

```
var num1: Int = 1
var char1 = "a"

func changeNumber(num: Int) {
    var num = num
    num = 2
}
changeNumber(num: num1)
print(num1) // 1

func changeChar(char: inout String) {
    char = "b"
}
changeChar(char: &char1)
print(char1) // b
```

> нельзя передавать константы (let) как inout параметр (&my_let)

---

## mutating func

1. :heavy_check_mark: [Mutating methods](https://www.hackingwithswift.com/sixty/7/5/mutating-methods)

Когда вы создаете структуру, Swift не знает, будете ли вы использовать ее с константами или переменными, поэтому по умолчанию используется безопасный подход: Swift не позволит вам писать методы, которые изменяют свойства, если вы специально не запросите это.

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

Функция по масштабированию прямоугольника:

```swift
struct Rectangle {
    var width = 1
    var height = 1
    mutating func scaleBy(_ value:Int) -> Int {
        width *= value
        height *= value
    }
}
```

Функция фактически изменяет свойства ширины и высоты прямоугольника. Поэтому мы не можем использовать scaleBy() при let.

> Пометка методов как mutating остановит вызов метода для константных структур, даже если сам метод не изменяет никаких свойств. Если вы говорите, что метод что-то меняет, то Свифт вам поверит!

```swift
let MyRect = Rectangle(width: 100, height: 100)
MyRect.scaleBy(3)
```
Будет ошибка компиляции, потому что мы пытаемся константную переменную изменить.

### throw/throws

1. :heavy_check_mark: [Working with throwing functions in Swift](https://www.donnywals.com/working-with-throwing-functions-in-swift/)
2. :heavy_check_mark: [When should you write throwing functions?](https://www.hackingwithswift.com/quick-start/understanding-swift/when-should-you-write-throwing-functions)
3. :heavy_check_mark: [Running throwing functions](https://www.hackingwithswift.com/sixty/5/9/running-throwing-functions)
4. :heavy_check_mark: [Why does Swift make us use try before every throwing function?](https://www.hackingwithswift.com/quick-start/understanding-swift/why-does-swift-make-us-use-try-before-every-throwing-function)
5. :heavy_check_mark: [Optional try](https://www.hackingwithswift.com/sixty/10/8/optional-try)

Пример, [взятый отсюда](https://www.hackingwithswift.com/sixty/5/8/writing-throwing-functions): 

```swift
enum PasswordError: Error {
    case obvious
}

func checkPassword(_ password: String) throws -> Bool {
    if password == "password" {
        throw PasswordError.obvious
    }

    return true
}

do {
    try checkPassword("password")
    print("That password is good!")
} catch {
    print("You can't use that password.") // You can't use that password.
}
```

> Обязательно должен быть `Error` протокол у enum;
>
> Обратить внимание где пишется `throws`, а где `throw`;
>
> Swift не позволит вам случайно запустить `throws` функцию, поэтому нужно использовать do (запускает раздел кода, который может вызвать проблемы), try (используется перед каждой функцией, которая может вызвать ошибку), catch позволяет вам корректно обрабатывать ошибки;

