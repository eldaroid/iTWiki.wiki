# static

1. :heavy_check_mark: [Static properties and methods](https://www.hackingwithswift.com/sixty/7/11/static-properties-and-methods)

static - определяет область видимости (т.е. текущую переменную можно увидеть только изнутри этого класса)

```swift
class MyClass{
    static let typeProperty = "API_KEY"
    static var instancesOfMyClass = 0
    var price = 9.99
    let id = 5
}

let obj = MyClass()
obj.price // 9.99
obj.id // 5
obj.typeProperty // error

MyClass.typeProperty // "API_KEY"
MyClass.instancesOfMyClass // 0
```

`static var` принадлежит самому типу, в то время как var принадлежит экземпляру (конкретному значению определенного типа) класса.

```swift
struct Car {
    static var numberOfWheels = 4
    var plateNumber: String
}

Car.numberOfWheels = 3
let myCar = Car(plateNumber: "123456")
```

У всех автомобилей одинаковое количество колес. И вы можете изменить количество только у всех типов Car. Чтобы изменить номерной знак, вам нужно иметь экземпляр Car. Например, myCar.

> 1. static принадлежит самой структуре, а не экземплярам структуры
> 
> 2. обращаться к этой переменной нужно только вызвав саму структуру: {name of struct}.{static var}
>
> 3. Без static ключевого слова нужно было бы создать новый экземпляр структуры только для чтения одной переменной
>
> 4. Если нам никогда не нужно будет создавать экземпляр структуры, то лучше использовать перечисление в таких случаях
> 
> 5. переменная static всегда должна иметь дефолтное значение:  `static let numberOfWheels` - error: type annotation missing in pattern. `static let numberOfWheels: Int` - error: 'static var' declaration requires an initializer expression or getter/setter specifier 

# Float or Double

1. :heavy_check_mark: [Types of Data](https://www.hackingwithswift.com/read/0/3/types-of-data#:~:text=Float%20and%20Double)

Cледует использовать официальную рекомендацию Apple, `Double` потому что она имеет наивысшую точность.

# Any & AnyObject are special types
Эти типы обычно использовались для совместимости со старыми интерфейсами Objective-C API.
Переменные типа Any может содержать что-то любого типа (AnyObject содержит только классы).
Swift - сильно типизированный язык, поэтому вы не можете вызвать метод на Any.
Сначала нужно преобразовать его в конкретный тип.

Downcasting
Casting с "as?" не только для "Any & Any0bject".
Ты можешь бросить любого типа как? в любой другой тип, который имеет смысл.
В основном это будет приведение объекта из одного из его супер-классов в подкласс.

Пример "понижения" из супер-класса в подкласс.
let vc: UIViewController = ConcentrationViewController()
Тип vc - UIViewController (потому что мы его явно напечатали).
И назначение является законным, потому что ConcentrationViewController является UIViewController.
Но мы не можем сказать, например, vc.flipCard(…), так как vc набран как UIViewController.
Однако, если мы приведем vc в качестве ConcentrationViewController, то мы сможем использовать его .
```
if let cvc = vc as? ConcentrationViewController {
cvc. flipCard(…) // this is okay
```
Это называется "Downcasting".
# Интересный класс в Foundation - NsObject. 
NsObject - это корневой класс всех классов из OBJ-c. Все вещи, такие как UIViewController, все классы UIKit, все те вещи, которые были разработаны в ONj-c мире и совместимы до сих пор с OBj-c. Их корневой класс, вещь, от которой они унаследовали в конце концов на вершине, является NSObject, потому что часть RUNTIME была встроена в этот класс, а не находится в реальном времени выполнения, как это происходит в SWIFT(because some of RUNTIME was built into this class rather than being in the actual runtime like it is in SWIFT).

Вторым интересным классом является NSNumber, в OBJ-c, когда вы передаете числа вокруг, вы на самом деле передаете их с помощью этого класса (ссылочного типа). Так что если вы хотите передать что-то объектно-ориентированным способом, вам нужно передать этот NSNumber. Он представляет собой любой вид чисел:  floating point, integer, anything. Это что-то вроде generic number holder, даже boolean. You can it to swift types like this: photo of lecture_NSNumber

# Optional

1. :heavy_check_mark: [100 Days of SwiftUI. Day 12](https://www.hackingwithswift.com/100/swiftui/12)
2. :heavy_check_mark: [Unwrapping optionals](https://www.hackingwithswift.com/sixty/10/2/unwrapping-optionals)
3. 

## Что такое optional и какие проблемы они решают?

optional позволяет переменной любого типа представить ситуацию "отсутствие значения". В Objective-C «отсутствие значения» было доступно только в ссылочных типах с использованием специального значения nil. У типов-значений (value types), вроде int или float, такой возможности не было.
Swift расширил концепцию «отсутствия значения» на типы-значения. Переменная optional может содержать либо значение, либо nil, сигнализирующее об отсутствии значения.

## nil

Нулевые ссылки - буквально, когда переменная не имеет значения - были изобретены Тони Хоаром еще в 1965 году. Когда его спросили о нем в ретроспективе, он сказал: «Я называю это своей ошибкой на миллиард долларов», потому что они приводят к очень большому количеству проблем.

### В чём разница между nil и .none?

Нет никакой разницы, Optional.none (кратко .none) и nil эквивалентны.
Фактически, следующий оператор вернёт true: `nil == .none`

Использование nil более общепринято и рекомендовано.

## Развертывание опционала

[Подробнее почитать про это. -> Beginner-> устный вопрос -> 5](https://habr.com/ru/post/449410/)

**Всего 7 способов развернуть optional.**

Принудительное развёртывание (**forced unwrapping**) — небезопасно.

1. :heavy_check_mark: [Force unwrapping](https://www.hackingwithswift.com/sixty/10/4/force-unwrapping)
2. :heavy_check_mark: [Когда следует принудительно развернуть опции в Swift?](https://www.hackingwithswift.com/quick-start/understanding-swift/when-should-you-force-unwrap-optionals-in-swift)
3. :negative_squared_cross_mark: [Swift: Banning force unwrapping optionals](https://blog.timac.org/2017/0628-swift-banning-force-unwrapping-optionals/)
```swift
let a: String = x!
```
Неявное развертывание (**implicitly unwrapped optional**) — небезопасно.

1. :heavy_check_mark: [Implicitly unwrapped optionals](https://www.hackingwithswift.com/sixty/10/5/implicitly-unwrapped-optionals)
2. :heavy_check_mark: [Why does Swift need both implicitly unwrapped optionals and regular optionals?](https://www.hackingwithswift.com/quick-start/understanding-swift/why-does-swift-need-both-implicitly-unwrapped-optionals-and-regular-optionals)

```swift
var a = x!
--или--
var a: Int! = nil
```
**Optional chaining** — безопасно.

1. :heavy_check_mark: [Optional chaining](https://www.hackingwithswift.com/sixty/10/7/optional-chaining)
2. :heavy_check_mark: [Why is optional chaining so important?](https://www.hackingwithswift.com/quick-start/understanding-swift/why-is-optional-chaining-so-important)

```swift
let names = ["John", "Paul", "George", "Ringo"]
let beatle = names.first?.uppercased()
```

`first` вернет первое имя массива если оно есть или вернет nil. Если она вернет nil, то Swift не будет пытаться использовать `uppercased()` и сразу установит `beatle` = nil

**Optional binding** — безопасно.
```swift
if let a = x {
  print("x was successfully unwrapped and is = \(a)")
}
```
> x обязательно должен быть опционалом. x: String - ошибка компиляции, x: String? - корректно

```swift
func yearAlbumReleased(name: String) -> Int? {
    if name == "Red" { return 2012 } else { return nil }
}

var year = yearAlbumReleased(name: "Red")

if year == nil {
    print("There was an error")
} else {
    print("It was released in \(year)") // "It was released in Optional(2012)", потому что это не то же саме что и if let year = year { print("There wasn't an error") }
}
```

Оператор **Guard** — безопасно.

1. :heavy_check_mark: [Unwrapping with guard](https://www.hackingwithswift.com/sixty/10/3/unwrapping-with-guard)
```swift
guard let a = x else {
  return
}
```
> Альтернатива if let - это guard let, которая также разворачивает опционалы. Отличия: 
> 1) guard let развертывает элемент с использованием return, который означает, что вы выйдете из функции, цикла или условия, в котором вы его использовали если развернуть не удалось. 
> 2) развернутый необязательный параметр остается пригодным для использования после guard кода.

**Nil coalescing operator** — безопасно.

1. :heavy_check_mark: [Nil coalescing](https://www.hackingwithswift.com/sixty/10/6/nil-coalescing)
2. :heavy_check_mark: [When should you use nil coalescing in Swift?](https://www.hackingwithswift.com/quick-start/understanding-swift/when-should-you-use-nil-coalescing-in-swift)

```swift
let a = first() ?? second() ?? ""
```

Это запустит first(), и если это вернет nil, попытается запустить second(), и если это вернет nil, тогда будет использоваться пустая строка.

> Чтение ключа словаря всегда будет возвращать nil если такого ключа нет, поэтому вы можете использовать здесь nil coalescing:

```swift
let scores = ["Picard": 800, "Data": 7000, "Troi": 900]
let crusherScore = scores["Crusher"] ?? 0
--или--
let crusherScore = scores["Crusher", default: 0]
```

**Optional pattern** — безопасно.
```swift
if case let a? = x {
  print(a)
}
```
