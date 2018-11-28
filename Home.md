**NOTE** - This project is currently archived and it is uncertain if it will ever be unarchived.
If you're looking for a similar open source web component library, check out `helix-ui` on NPM.

-----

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
Modern browsers that support Custom Elements v1 and Shadow DOM v1 APIs.

As of November 2018, this includes Firefox 63+, Chrome, Safari, and Opera.


## SegnoUI
Custom Element Library

### Goals
* Build custom elements with consistent functionality across browsers
* Build component explorer documentation with interactive demos.
* Add built-in accessibility, when possible. (See [Using ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques))
* Modular consumption (opt-in to as much as you want)

### Design Principles
* Brand-agnostic (i.e. grayscale)
    * Additional CSS stylesheet is needed to apply branding/theme
* Minimal Styling
    * Provides minimal CSS styles to apply basic appearance to custom elements, 
      before they've been upgraded (also for polyfilled browser support)