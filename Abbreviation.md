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

## *data buinding* 

решает проблему обновления данных, которую решает SwiftUI. То есть data buinding - это имплементация 

## *Экзмепляр класса*

## (Non-modal view) Не Модальные окна

- это просто карта например в приложениие Landmarks

## (Modal Popups) Модальные всплывающие окна

- Модальным называется такое представление, при котором ничего нельзя выполнить, пока оно не будет удалено с экрана (всплывающие окна). Как например всплывающее окно при нажатии на edit в Landmarks

When you present a view modally, the destination view covers the source view and replaces the current navigation stack.

You present a view modally when you want to break out of your app’s normal flow.

## inout

Параметры функции изменять нельзя, и, чтобы обойти это ограничение, добавим inout-параметр, который допускает изменение.

```
func changeText(st: inout String, new: String) {
    st += new
}




