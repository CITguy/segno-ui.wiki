> In music, "D.C." (da capo, i.e. "from the top") is a term that instructs the 
> musician to start over from the beginning of the composition. A similar term is 
> "D.S." (dal segno, i.e. "from the sign") that works similar except the musicion 
> begins again from the sign (https://en.wikipedia.org/wiki/File:Music-segno.png), 
> partway through the composition. 
> 
> Dal Segno is a term that embodies how web developers should view their 
> applications -- iterate without starting over from scratch.  We should use what
> we've learned to move the "sign" forward allowing for quicker and more focused
> iteration.
> 
> Appropriately, this project is named Segno (i.e. "sign") after "Dal Segno" and 
> definitions will use "ds" as their prefix.
>
> Let's move forward to compose masterpieces.
>
> \- CITguy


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
* Add built-in accessibility, when possible. (See [Using ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques))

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