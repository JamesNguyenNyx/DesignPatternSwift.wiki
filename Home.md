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
* The model-view-controller pattern separates objects into three types: models, views, and controllers. **Model** hold onto application data. They are often simple structures or direct subclasses of NSObject. **View** display visual elements and controls. They are usually subclasses of UIView. **Controller** coordinate between the model and view. They are usually subclasses of UIViewController.
### When should you use it?
* Use this pattern as a starting point for creating an iOS app.
`
import UIKit

class AddressViewController: UIViewController {
  
  var address: Address!
  
  var addressView: AddressView {
    return view as! AddressView
  }
  
  //  For simple views, it's okay to put outlets on the controller
  //  @IBOutlet var streetTextField: UITextField!
  //  @IBOutlet var stateTextField: UITextField!
  //  @IBOutlet var zipCodeTextField: UITextField!
}

class AddressView: UIView {
  
  @IBOutlet var streetTextField: UITextField!
  @IBOutlet var cityTextField: UITextField!
  @IBOutlet var stateTextField: UITextField!
  @IBOutlet var zipCodeTextField: UITextField!
}

struct Address {
  
  var street: String
  var city: String
  var state: String
  var zipCode: String
}
`