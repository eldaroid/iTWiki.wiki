## Protocol - интерфейс для общения

1. :heavy_check_mark: [100 Days of SwiftUI. Day 11](https://www.hackingwithswift.com/100/swiftui/11)

Протоколы позволяют нам определять минимально необходимую функциональность, как должны работать структуры, классы и перечисления, но не предоставляют внутренний код

> Мы не можем создавать экземпляры этого протокола - это описание того, что мы хотим, а не то, что мы можем создать и использовать напрямую
> В swift невозможно создавать свойства протоколу, которые будут только { set }

### встроенные протоколы

Equatable (==) - это на самом деле не встроено в Swift или что-то еще. Любые два, любой класс может использовать ==, если вы реализуете этот протокол. Таким образом, этот протокол необходим для работы Hashable, но он также заставляет работать оператор ==.

Comparable (>/<) - этот тип можно проверить, чтобы узнать, больше ли он или меньше, чем у другого экземпляра того же типа

CaseIterable - Swift сгенерирует специальное allCases свойство массива для вашего перечисления, которое будет содержать все случаи в том порядке, в котором они были определены

Identifiable (ForEach(array, id: \\.id) - UUID) - уникальный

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

