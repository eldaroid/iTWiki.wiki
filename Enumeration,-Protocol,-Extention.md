# Enumeration

1. :heavy_check_mark: [Enum explained in-depth with examples in Swift](https://www.avanderlee.com/swift/enumerations/)

### Raw value

Если мы устанавливаем raw value type как Int, то Swift автоматически пронумерует case spades = 0, case hearts = 1, case diamonds = 2, case clubs = 3

```swift
    enum Suit: Int {
        case spades
        case hearts
        case diamonds
        case clubs
    }
```

Если мы устанавливаем raw value type как String, то Swift автоматически пронумерует case spades = "spades", case hearts = "hearts", case diamonds = "diamonds", case clubs = "clubs"

```swift
    enum Suit: String {
        case spades
        case hearts
        case diamonds
        case clubs
    }
```

### CaseIterable

С помощью `CaseIterable` протокола легко выполнить итерации по перечислению или получить общее количество наблюдений. Swift предоставляет коллекцию всех случаев как свойство `.allCases` типа перечисления, что дает возможность использовать функциональные методы: `forEach`, `filter`, и `map`.

```swift
enum SocialPlatform: String, CaseIterable {
    case twitter
    case facebook
    case instagram
}

print(SocialPlatform.allCases) // twitter, facebook, instagram
```

### fallthrough

Ключевое слово fallthrough заставляет выполнение программы продолжаться от одного случая в операторе switch к следующему случаю. Пример:

```swift
enum ImageType {
    case jpeg
    case png
    case gif
}

let imageTypeToDescribe = ImageType.gif
var description = "The image type \(imageTypeToDescribe) is"

switch imageTypeToDescribe {
case .gif:
    description += " animatable, and also"
    fallthrough
default:
    description += " an image."
}

print(description) // The image type gif is animatable, and also an image.
```

### throw/throws

1. :heavy_check_mark: [Working with throwing functions in Swift](https://www.donnywals.com/working-with-throwing-functions-in-swift/)
2. :heavy_check_mark: [When should you write throwing functions?](https://www.hackingwithswift.com/quick-start/understanding-swift/when-should-you-write-throwing-functions)
3. :heavy_check_mark: [Running throwing functions](https://www.hackingwithswift.com/sixty/5/9/running-throwing-functions)
4. :heavy_check_mark: [Why does Swift make us use try before every throwing function?](https://www.hackingwithswift.com/quick-start/understanding-swift/why-does-swift-make-us-use-try-before-every-throwing-function)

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

# Protocol

1. :heavy_check_mark: [100 Days of SwiftUI. Day 11](https://www.hackingwithswift.com/100/swiftui/11)

Протоколы позволяют нам определять минимально необходимую функциональность, как должны работать структуры, классы и перечисления, но не предоставляют внутренний код

> Мы не можем создавать экземпляры этого протокола - это описание того, что мы хотим, а не то, что мы можем создать и использовать напрямую
> В swift невозможно создавать свойства протоколу, которые будут только { set }

# Extention 

1. :heavy_check_mark: [Extensions](https://www.hackingwithswift.com/sixty/9/3/extensions)
2. :heavy_check_mark: [Protocol extensions](https://www.hackingwithswift.com/sixty/9/4/protocol-extensions)

Расширения позволяют вам предоставлять код внутри ваших методов, но влияют только на один тип данных - вы не можете добавить метод к множеству типов одновременно.

> Вы можете написать расширения для встроенных протоколов Swift, таких как [Identifiable](https://www.hackingwithswift.com/sixty/9/5/protocol-oriented-programming) или для типов ([Int](https://www.hackingwithswift.com/sixty/9/3/extensions))

### mutating

Если расширение меняет саму себя, то нужно использовать `mutating` префикс перед функциями, чтобы сделать self `mutable`

```swift
extension String {
	mutating func append(_ other: String) {
		self += other
	}
}
```

> Методы, добавленные с использованием расширений, неотличимы от методов, которые изначально были частью типа, но есть разница для свойств: расширения не могут добавлять новые сохраненные свойства, а только вычисляемые свойства


