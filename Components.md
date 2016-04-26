The front-end pages are mostly based on the [component system of Mithril.js](https://lhorie.github.io/mithril/components.html). 

## Pages
Each page should be an extension of the `Page` component, as it has the `Navbar` component in it.
```coffeescript
class GroupBrowse extends Page
```

## Components
Each component class should at least have a `view` method (controllers are optional).
