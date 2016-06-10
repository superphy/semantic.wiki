This page will give you an introduction to the front-end of the SuperPhy application. It will cover the combination of software products and programming languages currently being used to create the application.

Applications typically have two software components: client-side and server-side, also known as front-end and back-end.

## Front-end (client-side) tech stack

- Mithril.js
- Coffeescript

## Front-end structure
```
mithril
├── bower_components
│   └── mithril-components
├── coffee
│   ├── Components
│   ├── Models
│   └── Pages
│       └── Auth
├── coffee_old
├── css
│   └── font-awesome-4.5.0
├── images
├── js
│   └── d3
└── less
```
####bower-components/
Currently only has the [mithril components by eddyystop](https://github.com/eddyystop/mithril-components)
####coffee/
Holds all the `coffee` files for the front-end pages. Folder is split up into more directories:
- `Components`: [Reusable components](https://github.com/superphy/semantic/wiki/Components) of the pages
- `Models`: [Data models](https://github.com/superphy/semantic/wiki/Models)
- `Pages`: Page "skeletons" for the components

All `coffee` pages are compiled into a one-page Javascript file.

####coffee_old/
Old Coffeescript code. Most likely not relevant anymore.

####css/
Compiled CSS from the less files, in addition to CSS libraries (i.e. Font Awesome and Bootstrap). All of these files are gitignored.

####less/
All Less styling files.
