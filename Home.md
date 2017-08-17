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

## 1. Model-View-Controller (MVC)
### What is it?
* The model-view-controller pattern separates objects into three types: models, views, and controllers. **Model** hold onto application data. They are often simple structures or direct subclasses of NSObject. **View** display visual elements and controls. They are usually subclasses of UIView. **Controller** coordinate between the model and view. They are usually subclasses of UIViewController.
### When should you use it?
* Use this pattern as a starting point for creating an iOS app.
### Is there anything to be careful about?
* Watch out for view controller growing too big.

## 2. Model-View-ViewModel (MVVM)
### What is it?
* The Model-View-ViewModel (MVVM) pattern is derived from the model-view-controller (MVC) pattern. It separates classes into three types: models, views, and view models. Both models and views are the same as in MVC. 
* Controllers still exist, but their functionality is divided into "controller logic" and "view model" logic.
* The controller also still coordinates between the model and view, but its view configuration (for example, set up) is limited.
* Instead, the view model is responsible for transforming the model into a useful form and configuring the view.
### When should you use it?
* MVVM can help break down large view controllers into smaller component classes. It's especially helpful if a view controller is managing many subviews (for example, table view or collection view cells).

## 3. Facade
### What is it?
* A facade is a simplified interface to a complex system. It's named after an architectural facade; like buildings, a simple outward appearance can hide a very complex structure.
### When should you use it?
* The facade pattern can expose an easier-to-understand interface for a group of classes or library. If you have several related, complex, classes, you should consider creating a facade to provide a simplified way to interact with them.
### Is there anything to be careful about?
* Be careful about creating a "God" object that knows about every other class in a system. A facade should have a single purpose, and it should stick to it. It's okay to create more than one facade. For example, if you notice a facade has functionality that some classes needed and other functionality that different classes need, consider splitting it into two or facades as necessary.
## 4. Delegation

### What is it?
* Delegation is where instead of performing an action itself, an object asks another helper object, or "delegate", to do a task.
### When should you use it?
* Delegation can help you break up large classes and create generic, reusable components. Delegate relationship is common throughout Apple framework, especially UIKit. Both dataSource and delegate objects actually follow a "delegate" pattern, as they both involve one object asks another to do something.
### Is there anything to be careful about?
* Delegates are extremely useful, but they can be overused too. Be careful about creating too many delegates for an object. If a controller needs several delegates, it may be an indicator that it's doing too much. In this case, consider creating multiple classes for specific cases, instead of catch-all class.
### Alternatives
* **Notification** - prefer for one-to-many, broadcast without a callback.
* **Closures** - prefer for anonymous callbacks.

## 5. Strategy
### What is it?
* The strategy pattern defines a family of interchangeable objects that can be exchanged at runtime.
### When should you use it?
* Use this pattern when you have several different behaviors or actions that are interchangeable.
### Is there anything to be careful about?
* Be careful about overusing this pattern. In particular, if a behavior won't _ever_ change, it's okay to leave it directly within a context.
* The trick to this pattern is knowing _when_ to pull out behaviors. It's okay to do this lazily as you go along.

## 6. Factory Method
### What is it?
* The factory method pattern provides a means to instantiate objects without having to specify the exact class or way that objects should be created.
### When should you use it?
* This pattern is useful for abstracting creation details, grouping related objects together, and/or deferring object type creation until runtime.
### Is there anything to be careful about?
* Be careful that a reasonable default value exists when using this pattern.
* If none exists, either consider using a simple factory instead (where the exact class is always known) or ensure no situation calls for a default value (e.g. every possible case has a defined value).

## 7. Singleton
### What is it?
* The singleton pattern restricts a class to have only _one_ instance.
* The "singleton plus" pattern is also common, in which there's a single "shared" instance, but it's also possible to create other instances too.
### When should you use it?
* The singleton pattern is appropriate when a class should be restricted to only one, shared instance.
* You can use the singleton plus pattern when it makes sense to have a shared instance, but sometimes custom instances are also needed. An example of this is `NSFileManager`: you can use `NSFileManager.defaultManager` for the singleton instance, or create your own instance if you want to set its delegate.
### Is there anything to be careful about?
* The singleton pattern is easy to overuse.
* If you encounter a situation where you're tempted to use a singleton, first consider other ways to accomplish your task.
* For example, singletons are usually not appropriate for simply passing around shared state/model objects; instead, consider passing models into another class via an initializer or property.
* If you actually do need a singleton, consider depending on a protocol instead of the singleton directly. This way, should your design change, you're less coupled to the implementation details of the singleton object.
### Alternatives
Initializer Injection
*/
/*:
Setter Injection
*/
/*:
Or a combination of both
*/

