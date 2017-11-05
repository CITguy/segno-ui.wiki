<img width="695" alt="screen shot 2017-09-04 at 12 31 51 am" src="https://user-images.githubusercontent.com/545605/30013090-1a100bd2-910a-11e7-9aaa-6e1562473f1e.png">

<img width="684" alt="screen shot 2017-09-04 at 12 36 54 am" src="https://user-images.githubusercontent.com/545605/30013104-226df3ca-910a-11e7-9ca3-5e6c18b6a0bb.png">

## Settings
* Globally-available settings
* Config switches
* Brand Colors
* variables
* etc.

```
@background-color: #bada55;
@font-size: 16px;
```

## Tools
* Globally-available tools
* Public Mixins
* Helper Functions

```
.font-brand() {
    font-family: 'Roboto', sans-serif;
    font-weight: 400;
}
```

## Generic
* Ground-zero styles
* Low-specificity, far-reaching
* Resets, Normalize, etc.

```
html {
    box-sizing: border-box;
}
*,
*::before,
*::after {
    box-sizing: inherit;
}
```

## Base
* Unclassified HTML elements
* H1-H6, basic links, lists, etc.
* Lowest layer we see type selectors (e.g. `a {}`, `blockquote {}`, etc.)

```
ul {
    list-style-type: square;
}
```

## Objects
* OOCSS
* Design Patterns
* No Cosmetics
* Begin using classes exclusively
* Agnostically named (e.g. `.ui-list {}`)

```
.ui-list {
    margin: 0;
    padding: 0;
    list-style: none;
}
.ui-list__item {
    padding: 1rem;
}
```

## Components
* Designed Pieces of UI
* Still only using classes
* More explicitly named (e.g. `.products-list {}`)

```
.products-list {
    .font-brand();
    border-top: 1px solid @brand-primary;
}
.products-list__item {
    border-bottom: 1px solid @brand-primary;
}
```

## Theme (optional)
* self-explanatory, hopefully

## Trumps
* Overrides, helpers, utilities
* Only affect one piece of the DOM at a time
* May carry `!important`

```
.text-center {
    text-align: center;
}
.text-right {
    text-align: right;
}
.text-justify {
    text-align: justify;
}
```

## Shame (optional)
* If you absolutely cannot figure out where to put a style, put it here and fix later.