Any & AnyObject are special types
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
