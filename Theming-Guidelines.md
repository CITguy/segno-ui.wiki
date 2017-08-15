## Layout Properties
* **Avoid**:
  * `margin` (this will affect user layouts, just avoid it)
  * `position` (`top/left/right/bottom`)
* **Use Sparingly** _(the following should be set on `:host` to be overridable)_
  * `padding`
  * `display`
  * `z-index`
* **Seek**:
  * `color`
  * `background-*` (`background-image`, `background-color`, etc.)
  * `border` (`border-radius`, `border-width`)
  * `box-shadow` (doesn't affect calculated geometry)