## Supported Browsers

Essentially, IE11 and evergreen browsers.

IE    | Edge   | Chrome | Safari | Firefox
----- | ------ | ------ | ------ | -------
11    | Latest | Latest | Latest | Latest


## SegnoUI
Custom Element Library

* Component Explorer / Documentation at [segno-ui.com](http://segno-ui.com/)

### Goals
* Build custom elements with consistent functionality across browsers
* Build component explorer documentation with interactive demos.

### Design Principles
* Brang-agnostic (i.e. grayscale)
    * Additional CSS stylesheet needed to apply branding/theme (see Fanfare below)
* CSS: 
    * Provides styles to apply to custom elements before they've been upgraded 
      (also for polyfilled browser support)

### Deliverable Assets
* Components
    * `segno-ui.js`
    * `segno-ui.min.js` + sourcemap
    * `segno-ui.css`
    * `segno-ui.min.css` + sourcemap
* Grid
    * `segno-ui-grid.css`
    * `segno-ui-grid.min.css` + sourcemap



## Fanfare
Central theme for personal projects.

### Design Principles
* Professional yet accessible
* Easy on the eyes

### Usage
Use in conjunction with SegnoUI and other 3rd party libraries to build modern 
web applications.

### Assets
* Minified CSS
    * reset box-sizing
    * apply theming/branding on top of grayscale segno-ui.css