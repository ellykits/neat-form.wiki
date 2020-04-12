### NeatForm Views

Every neat form view must implement all the methods declared in the `NFormView` contract. Every view extending this interface must define how to handle the following: 

* How it will track required field
* How it will pass value
* How it will reset its value when the field becomes hidden
* How it will validate its value
* How it will use the view properties obtained from the JSON

The view then delegates the functionality for building the form to its `ViewBuilder` class. The NeatForm view classes are `final` by default and cannot be overridden. You can however override the ViewBuilder classes. 

The `FormBuilder` has a map of the supported views that you override to supply the form builder with your own custom views. 

Also note that if you provided a layout for the form builder, it will only be able to interpret custom neat form views. Each neat form view extends an Android view. E.g. `EditTextNFormView` extends `AppCompatEditText`

Refer to the wiki on the specification of each supported view on neat form.