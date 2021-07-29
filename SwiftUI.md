Изучение SwiftUI:

:negative_squared_cross_mark:

:heavy_check_mark:

https://github.com/vp6111998/IOS-Development-Resources/wiki

1. [Develop Apps with SwiftUI](https://developer.apple.com/tutorials/app-dev-training)

2. - [ ] [Introducing SwiftUI](https://developer.apple.com/tutorials/swiftui/) 

3. [100 Days of SwiftUI -  focuses on SwiftUI](https://www.hackingwithswift.com/100/swiftui)

4. [100 Days of Swift - focuses UIKit, SpriteKit, and more](https://www.hackingwithswift.com/100)

5. [Glossary of Common Swift Terms](https://www.hackingwithswift.com/glossary)

6. [SwiftUI by Example](https://www.hackingwithswift.com/quick-start/swiftui)

[Animation TabBar](https://www.youtube.com/watch?v=SythDf1r4oE)

[Debug in Xcode](https://cocoacasts.com/debugging-applications-with-xcode-where-to-start)

## NavigationLink

- [x] [NavigationView](https://www.hackingwithswift.com/articles/216/complete-guide-to-navigationview-in-swiftui)

Код: 

```
var body: some View {
    NavigationView {
               NavigationLink(destination: LandmarkDetail(landmark: landmark)) {
                        LandmarkRow(landmark: landmark)
                    }
}
```

Для того, чтобы при нажатии на button можно было переключиться на новую MVC, мы создаем NavigationLink

<img src="https://github.com/eldaroid/pictures/blob/master/Swift/SwiftUI.png" alt="alt text" width="530" height="90">

в сам код передаем нажимаемую кнопку:

<img src="https://github.com/eldaroid/pictures/blob/master/Swift/SwiftUI2.png" alt="alt text" width="320" height="90">

в destination передаем то, куда мы хотим переключиться при нажатии:

<img src="https://github.com/eldaroid/pictures/blob/master/Swift/SwiftUI3.png" alt="alt text" width="260" height="450">

Таким образом, при нажатии на Turtle Rock мы переходим на развернутое его описание

---
## Property wrappers(@)

### @State все то, что изменяется

@State - это чтобы при нажатии сохранялись сами данные.Cледует использовать с простыми типами структур, которые включают String и Int.  атрибут, который является эквивалентом типа класса. 
The first one is straightforward: @State should be used when you have a value-type property that is owned by the current view. So, integers, strings, arrays of stuff, and more are all great candidates for @State.

### @StateObject

@StateObject because the “state” part means “this is owned by the current view.”

`Важно помнить, что @State и @StateObject означает «это представление владеет данными», в то время как другие оболочки свойств, такие как @ObservedObject и @EnvironmentObjectнет.`

### @ObservedObject

@ObservedObject - ваше представление не владеет объектом (когда владеет - это @StateObject, а observed просто хранит)(он может быть уничтожен в любое время). Кто-то другой должен создать и передать его вам, и они сохранят его живым для вас. Хитроумно, что это будет терпеть неудачу только иногда , поэтому вы можете подумать, что ваш код в порядке, только для того, чтобы позже он отказал в какой-то случайный момент.

Problems: When you push views onto navigation view and come back to the root view, you observed object's gone because swiftUI has destroyed your view and did not keep the model alive.

### @Published - это чтобы эти обновленные данные выводились непостредственно на экране.

## Property observers

Не работают, если их обернуть в Property wrappers(@), но есть решение `onChange()`.

```
struct ContentView: View {
    @State private var rating = 0.0

    var body: some View {
        Slider(value: $rating)
            .onChange(of: rating) { value in
                print("Rating changed to \(value)")
            }
    }
}
```

То же самое, что и этот код, но он не работает:

```
struct ContentView: View {
    @State private var rating = 0.0 {
        didSet {
            print("Rating changed to \(rating)")
        }
    }

    var body: some View {
        Slider(value: $rating)
    }
}
```

## some View

Вместо использования `func() -> some View`:

```swift
extension View {
    public func eraseToAnyView() -> AnyView {
        AnyView(self)
    }
}

private func printText() -> some View {
    return Text("text").eraseToAnyView()
}
```

Нужно использовать: `var: some View` с `@ViewBuilder`, который позволит избавиться от erase'ов

```swift
@ViewBuilder
private var printText: some View {
     Text("text")
}
```

## SwiftUI + UIKit

* Which protocol do you use to bridge UIKit view controllers into SwiftUI?

Create a structure that conforms to **UIViewControllerRepresentable** and implement the protocol requirements to include a UIViewController in your SwiftUI view hierarchy.

* In which method do you create a delegate or data source for a UIViewControllerRepresentable type?

Return an instance of the coordinator type from **makeCoordinator()**. SwiftUI manages its life cycle and provides it as part of the context parameter in other required methods.

SwiftUI - отличный фреймворк, но иногда нам нужно повторно использовать классы UIKit, которые мы годами использовали в iOS SDK . К счастью, это очень просто сделать с помощью протокола UIViewRepresentable