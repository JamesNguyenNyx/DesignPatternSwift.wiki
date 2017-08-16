# **iOS Design Pattern in Swift**

## The three types of design patterns you learned about in the prior theory slides:
1. **Structural patterns** describe how objects are composed.
* Model-View-Controller (MVC)
* Model-View-ViewModel (MVVM)
* Facade
2. **Behavioral patterns** describe how objects communicate.
* Delegation
* Strategy
3. **Creational patterns** create objects for you.
* Factory Method
* Singleton

## Model-View-Controller (MVC)
### What is it?
* The model-view-controller pattern separates objects into three types: models, views, and controllers. **Model** hold onto application data. They are often simple structures or direct subclasses of NSObject. **View** display visual elements and controls. They are usually subclasses of UIView. **Controller** coordinate between the model and view. They are usually subclasses of UIViewController