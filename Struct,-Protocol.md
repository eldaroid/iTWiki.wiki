## Struct

1. :heavy_check_mark: [100 Days of SwiftUI. Day 8: Structs, properties, and methods](https://www.hackingwithswift.com/100/swiftui/8)
2. :heavy_check_mark: [100 Days of SwiftUI. Day 9: Access control, static properties, and laziness](https://www.hackingwithswift.com/100/swiftui/9)
3. :heavy_check_mark: [Строки, целые числа, массивы, словари и логические значения - это структуры](https://www.hackingwithswift.com/quick-start/understanding-swift/why-are-strings-structs-in-swift)
> Это не случайно: структуры в Swift простые, быстрые и эффективные, а это значит, что мы можем создавать и уничтожать их столько, сколько нам нужно, не слишком заботясь о производительности.
4. :heavy_check_mark: [Why using isEmpty is faster than checking count == 0](https://www.hackingwithswift.com/articles/181/why-using-isempty-is-faster-than-checking-count-0)
5. :heavy_check_mark: [!!! How do Swift’s memberwise initializers work?](https://www.hackingwithswift.com/quick-start/understanding-swift/how-do-swifts-memberwise-initializers-work)
6. :heavy_check_mark: [Why can variable properties in constant classes be changed?](https://www.hackingwithswift.com/quick-start/understanding-swift/why-can-variable-properties-in-constant-classes-be-changed)
7. :negative_squared_cross_mark: [Structs and mutation in Swift](https://chris.eidhof.nl/post/structs-and-mutation-in-swift/)

Структуры позволяют нам создавать собственные типы данных из нескольких небольших типов. Например, вы можете объединить три строки и логическое значение и сказать, что это представляет пользователя в вашем приложении.

## init()

Без init() нам обязательно нужно указывать при создании экземпляра структура нужно обязательно указать имя.

```swift
struct User {
    var username: String
}
var user = User(username: "twostraws")
```

С init() нам не обязательно указывать имя, это называется custom initializer:

```swift
struct User {
    var username: String

    init() {
        username = "Anonymous"
        print("Creating an anonymous employee…")
    }
}

// Не работает!!!
// var user = User(username: "twostraws")
// Работает:
var user = User()
user.username = "twostraws"
```

Также можно использовать memberwise initializers:

```swift
struct User {
    var name: String = "Anonymous"
    var yearsActive = 0
}

var user = User(name: "Alan", yearsActive: 32)
```

### Failable initializer

1. :heavy_check_mark: [Failable initializers](https://www.hackingwithswift.com/sixty/10/9/failable-initializers)
```swift
let str = "5"
let num = Int(str)
print(num) // Optional(5)
```

У нас `num: String? = Optional(5)`, потому что str может быть не 5, тогда будет равен `num = nil`. Можно самостоятельно написать такой инициализатор, используя `init?()`.

## Иерархия структуры

Если нам необходимо использовать структуру в другой области видимости и по иерархии выше, то нам необходимо использовать `import Assessment` там, где мы будем использовать эту структуру. 
И саму структуру поменять на `public struct`, а также внутри использовать `public init() {}` + SwiftUI `public var body: some View`

---
## Protocol - интерфейс для общения

1. :heavy_check_mark: [100 Days of SwiftUI. Day 11](https://www.hackingwithswift.com/100/swiftui/11)

Протоколы позволяют нам определять минимально необходимую функциональность, как должны работать структуры, классы и перечисления, но не предоставляют внутренний код

> Мы не можем создавать экземпляры этого протокола - это описание того, что мы хотим, а не то, что мы можем создать и использовать напрямую
> В swift невозможно создавать свойства протоколу, которые будут только { set }

### встроенные протоколы

Equatable (==) - это на самом деле не встроено в Swift или что-то еще. Любые два, любой класс может использовать ==, если вы реализуете этот протокол. Таким образом, этот протокол необходим для работы Hashable, но он также заставляет работать оператор ==.

Comparable (>/<) - этот тип можно проверить, чтобы узнать, больше ли он или меньше, чем у другого экземпляра того же типа

CaseIterable - Swift сгенерирует специальное allCases свойство массива для вашего перечисления, которое будет содержать все случаи в том порядке, в котором они были определены

Identifiable (ForEach(array, id: \.id) - UUID) - уникальный

> C enumerated нужно будет использовать `id: \.element` или `id: \.offset` (вместо id: \.id), поскольку эти два модификатора используются с кортежами.

Hashable

1. :heavy_check_mark: [CaseIterable](https://www.hackingwithswift.com/quick-start/understanding-swift/when-should-you-force-unwrap-optionals-in-swift#:~:text=conform%20to%20the%20CaseIterable)

> Вместо того, чтобы копировать всю функциональность Equatable в Comparable, Swift просто использует наследование протоколов, чтобы наследовать Comparable от Equatable

### Protocol inheritance

1. :heavy_check_mark: [Protocol inheritance](https://www.hackingwithswift.com/sixty/9/2/protocol-inheritance)
2. :heavy_check_mark: [When should we use protocol inheritance?](https://www.hackingwithswift.com/quick-start/understanding-swift/when-should-we-use-protocol-inheritance)

Вы можете создавать протоколы поверх других протоколов, аналогично классам.

> В отличие от классов, вы можете наследовать сразу от нескольких протоколов, прежде чем добавлять свои собственные настройки поверх них.

## Protocol-oriented programming (POP)

1. :heavy_check_mark: [Protocol extensions](https://www.hackingwithswift.com/sixty/9/4/protocol-extensions)
2. :heavy_check_mark: [When are protocol extensions useful in Swift?](https://www.hackingwithswift.com/quick-start/understanding-swift/when-are-protocol-extensions-useful-in-swift)
3. :heavy_check_mark: [Protocol-oriented programming](https://www.hackingwithswift.com/sixty/9/5/protocol-oriented-programming)
4. :heavy_check_mark: [!!!How is protocol-oriented programming different from object-oriented programming?](https://www.hackingwithswift.com/quick-start/understanding-swift/how-is-protocol-oriented-programming-different-from-object-oriented-programming)
5. :negative_squared_cross_mark: [WWDC15: Protocol-Oriented Programming in Swift](https://developer.apple.com/videos/play/wwdc2015/408/)

Протокольное программирование - это попытка уйти от наследования

> Вы можете написать расширения для встроенных протоколов Swift, таких как [Identifiable](https://www.hackingwithswift.com/sixty/9/5/protocol-oriented-programming) или для типов ([Int](https://www.hackingwithswift.com/sixty/9/3/extensions))

