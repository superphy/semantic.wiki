The front-end pages are mostly based on the [component system of Mithril.js](https://lhorie.github.io/mithril/components.html). 
Each component class should at least have a `view` method (controllers are optional). In `coffeescript`, if the component is a class and it has a controller object with other variables/methods in it, it can be passed to the view if you `return @` (equivalent to `this` in javascript).

## Pages
Each page should be an extension of the `Page` component, as it has the `Navbar` component in it.
```coffeescript
class GroupBrowse extends Page
```

## Components
Each component class should at least have a `view` method (controllers are optional).

WARNING: Do not put request methods in a view, as views are redrawn for most user actions like scrolling. Use a config method instead (see Matrix component for example).
