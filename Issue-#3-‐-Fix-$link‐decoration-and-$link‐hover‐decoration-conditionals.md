# Issue Description & Requirements 

The issue involves a bug introduced by commits #30262 and 7fc4037 in the Bootstrap project. These commits attempted to optimize the handling of link decorations by omitting the `text-decoration` property when the value matches a specific condition. However, this approach led to incorrect behavior, as it did not consider all possible values for `text-decoration`. Specifically, it incorrectly handled the `$link-decoration` and `$link-hover-decoration` variables in various SCSS files. This bug can lead to visual inconsistencies or unexpected rendering of link decorations.

The issue involves the incorrect handling of link decorations in several SCSS files of the application. Specifically, the code attempts to make link decorations DRY by not including the `text-decoration` property when the value matches a particular value. However, this approach does not consider all possible values, leading to incorrect behavior. The fix should ensure that the `text-decoration` property is applied correctly based on the specified conditions.

### Requirements

* Application Type: Web application (Bootstrap framework)
* Context: The issue affects the rendering of link decorations in various components of the Bootstrap framework, impacting the visual appearance and usability of web pages built using Bootstrap.

# Changes to the source code files 

The issue impacts the following SCSS files within the Bootstrap project:
* scss/_buttons.scss
* scss/_card.scss
* scss/_dropdown.scss
* scss/_list-group.scss
* scss/_nav.scss
* scss/_navbar.scss
* scss/_pagination.scss

**Before Fix:**

<img src="https://github.com/MaryJaneLV/bootstrap/assets/387876/1009df4c-fa2c-452e-b5d5-500a7853cd0b" width=70% height=70%>

**After Fix:**

<img src="https://github.com/MaryJaneLV/bootstrap/assets/387876/aa76550a-3ff2-4331-aecb-dce23b44d384" width=70% height=70%>

In these files, the original code attempted to optimize link decoration handling by omitting the text-decoration property under specific conditions. However, this led to incorrect behavior due to incomplete consideration of all possible text-decoration values. The fix aims to rectify this by ensuring proper handling of the text-decoration property based on specified conditions.

# Design of the fix

A proposed fix involves adjusting the condition logic to correctly handle the text-decoration property based on the specified requirements. Here's the proposed fix illustrated in a UML sequence diagram:

![UML - Design of the fix](https://github.com/MaryJaneLV/bootstrap/assets/387876/b3c234ec-92c1-495f-862f-52afe3b6a48f)

## Proposed Fix Design
1. Updated Conditional Logic:
* Remove the original conditionals.
* Set `text-decoration` to `$link-decoration`.

2. Separate link-hover-decoration Handling:
* Use an @if statement to check if `$link-hover-decoration` is not equal to underline.
* If true, set `text-decoration` to `$link-hover-decoration`.

## Fix Source Code

```
// In _buttons.scss, _card.scss, _dropdown.scss, _list-group.scss, _nav.scss, _navbar.scss, _pagination.scss

// Replace the existing code with the following fix
text-decoration: if($link-decoration == none, null, $link-decoration);
@if ($link-hover-decoration != underline) {
  text-decoration: $link-hover-decoration;
}
```

### Test Scenarios

**Scenario 1: Basic Text Decoration Values**
* **Test Values:** 
  * $link-decoration: none
  * $link-decoration: underline
  * $link-decoration: initial (default value)
  * $link-decoration: custom-decoration (a custom value)
* **Expected Behavior:**
  * All links and text elements should have text-decoration set to the corresponding value of $link-decoration.
  * Hover effects should not override the set text-decoration (unless explicitly defined in $link-hover-decoration).

**Scenario 2: Interaction with $link-hover-decoration**
* **Test Values:**
  * $link-decoration: none
  * $link-decoration: underline
  * $link-decoration: custom-decoration
  * $link-hover-decoration: underline (common case)
  * $link-hover-decoration: dotted (different value)
* **Expected Behavior:**
  * When hovering over links, the text-decoration property should change to the value of $link-hover-decoration, overriding the base decoration set by $link-decoration.
  * Non-underline values for $link-hover-decoration should be applied correctly during hover interactions.

# Conclusion
The new approach ensures that `text-decoration` always reflects the value of `$link-decoration`.

The @if statement selectively overrides `text-decoration` with the hover decoration value (`$link-hover-decoration`) only when it's not `underline` (to avoid conflicts).

The fix has been submitted as a pull request on GitHub:
< PR Link >