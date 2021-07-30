# MVC-N(network) [Model-View-Controller](https://github.com/eldaroid/CS193P-Stanford-iOS-lectures/blob/master/Lecture%202%20-%20MVC/Lecture%202%20-%20MVC.md)

Те, кто столкнулись с проблемой Massive View Controller должны переходить на Model-View-Controller.
MVC - архитектура вашего приложения. Единственный паттерн, которые пропагандирует Apple для разработки своих приложений.
* M (Model) - каркас для данных, то есть это объект определяющий, что будте отображаться.
* V (View) - объекты класса UIView, которые могут быть представлены многими его подклассами. VIEW используется CONTROLIER для отображения данных.
* C (Controller) - объект отвечающий за то, как будут отображаться данные, то есть он берет MODEL и использует ее для отображения данных, контроллер отвечает за то, как будут отображаться данные

![alt](https://github.com/eldaroid/pictures/blob/master/Swift/MVC-1.jpg))

# MVVM [Model-View-ViewModel](https://www.toptal.com/ios/swift-tutorial-introduction-to-mvvm#:~:text=MVVM%20To%20the%20Rescue) (представлен Microsoft в 2005г.)

1. :negative_squared_cross_mark: [Modern MVVM iOS App Architecture with Combine and SwiftUI](https://www.vadimbulavin.com/modern-mvvm-ios-app-architecture-with-combine-and-swiftui/)

Наверняка вы уже успели столкнуться с тем, что ViewController в паттерне MVC принимает много обязанностей и начинает "разбухать", так как на него взваливается слишком много работы. Паттерн MVVM, который пришла на помощь "разбухающему" MVC.

Наш Controller присоединяется к View:

![alt text](https://github.com/eldaroid/pictures/blob/master/Swift/MVVM.jpg)

Появляется ViewModel:

![alt text](https://github.com/eldaroid/pictures/blob/master/Swift/MVVM2.jpg)

Наш Controller становится единым центром с View:

![alt text](https://github.com/eldaroid/pictures/blob/master/Swift/MVVM3.jpg)

Таким образом, View (controller) содержит ViewModel, а ViewModel содержит Model.











