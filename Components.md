The front-end pages are mostly based on the [component system of Mithril.js](https://lhorie.github.io/mithril/components.html). 
Each component class should at least have a `view` method (controllers are optional). In `coffeescript`, if the component is a class and it has a controller object with other variables/methods in it, it can be passed to the view if you `return @` (equivalent to `this` in javascript).

## Pages
Each page should be an extension of the `Page` component, as it has the `Navbar` component in it.
```coffeescript
class GroupBrowse extends Page
```

## Components
Each component class should at least have a `view` method (controllers are optional).

### Class components
- When creating a class component, make sure the controller does `return @`, otherwise the arguments will not be accessible in the view.

####Example
```coffeescript
class Foo
    controller: (args) ->
        @someString = args.arg1
        @method1= () ->
            console.log(args.arg2)
        return @
    view: (ctrl, args) ->
        ctrl.method1() ## Logs "world"
        m('.', "Some div")

App =
    m.component(Foo, {
        arg1: "hello"
        arg2: "world"
    })
```
In the example above, the object `{arg1: "hello", arg2: "world"}` is passed in as an argument to `Foo`, and can be accessed through the `args` parameter (in both the controller and view). Furthermore, the controller can be accessed in the view through the `ctrl` parameter.


_**WARNING**: Do not put request methods in a view, as views are redrawn for most user actions like scrolling. Use a config method instead (see Matrix component for example)._
