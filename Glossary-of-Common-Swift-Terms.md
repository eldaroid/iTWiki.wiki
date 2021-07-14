[Glossary of Common Swift Terms](https://www.hackingwithswift.com/glossary)

"hello, \(name)" - \() это интерполяция (возможность помещать переменные внутри ваших строк) - текст может динамически изменяться

## Property observers

* willSet

* didSet

## Property wrappers

* @State - все то, что изменяется

* @StateObject

* @ObservedObject

* @Publishers

## *Свойство* - numberOfRow: 
```
protocol TableViewViewModelType {
    var numberOfRow: Int { get }
}
```

## *Метод* - numberOfRow:

```
protocol TableViewViewModelType {
    func numberOfRow() -> Int
}
```

## *Экзмепляр класса*

Давайте создадим класс и назовем его `классом Person`. Затем вы создаете `экземпляр класса Person`. Давайте назовем его `Боб`. Итак `bob = Person()`. Дело в том, что и `bob`, и `Person` являются `объектами`. Когда вы делаете `Person()`, вы фактически вызываете конструктор `объекта класса Person`, который дает вам `объект экземпляра`, а именно `bob`.

## *data buinding* 

решает проблему обновления данных, которую решает SwiftUI. То есть data buinding - это имплементация 

## (Non-modal view) Не Модальные окна

- это просто карта например в приложениие Landmarks

## (Modal Popups) Модальные всплывающие окна

- Модальным называется такое представление, при котором ничего нельзя выполнить, пока оно не будет удалено с экрана (всплывающие окна). Как например всплывающее окно при нажатии на edit в Landmarks

When you present a view modally, the destination view covers the source view and replaces the current navigation stack.

You present a view modally when you want to break out of your app’s normal flow.

## inout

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





