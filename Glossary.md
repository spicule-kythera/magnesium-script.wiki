# Locators

A locator is an important noun in the Selenium framework. It is a descriptor of an element or set of elements that may or may not exist in the DOM.

Locators may be identified by these means:
* `class`: Element class
* `css`: Custom css selector (See W3 Schools resource below)
* `id`: Element id
* `link-text`: Exact text match of an element's `src` attribute
* `partial-link-text`: Fuzzy text match of an element's `src` attribute
* `name`: Element's `name` attribute
* `tag-name`: Element's DOM tag, _(e.g.: p, div, ul)_
* `xpath`: Hierarchical path to the element in the DOM

Wherever there may be a `locator` field in Ms, a `locator-type` must accompany it, in order to specify the locating method of the desired element(s).

See [W3 Schools](https://www.w3schools.com/cssref/css_selectors.asp) for more information on how to use each of these locator types as well as best practices.

***

# Slug Names

A slug-name is simply the lowest or right-most segment of a class-path or class-name.

For example, if an exception such as `org.openqa.selenium.TimeoutException` is specified, its slug-name is `TimeoutException`.

***

# Sub-Routines

Sub-Routines are expressions which have one or more expressions embedded in its execution. For instance, the [Do While](./Expressions#do-while) is a sub-routine because the `do` block has a list of instructions to run, so long as the `while` predicate resolves or is true.

Sub-routines are responsible for calling parse on each of sub-expressions within its own parse phase. Upon successful parsing, each sub-routine generates and contains its own `Program` which is executed as part of its own execute-phase.

***

# Wait Types

Wait types are simply-put: different conditions to wait on. All of these conditions are block-wait, meaning that the driver will wait for the browser up to a `timeout` interval, and will stop waiting as soon as the condition is cleared.

If the condition is not cleared within the `timeout` interval, an `org.openqa.selenium.support.ui.WebDriverWait.timeoutException` exception will be thrown, which, if left uncaught, will crash a script runtime.

Available conditions are:
* `alert-exists`: Wait until an alert appears in the browser
* `element-exists`: Wait until the specified locator is found in the DOM
* `element-visible`: Wait until the specified locator is visible _(enabled)_ in the DOM
* `element-clickable`: Wait until the specified locator is a valid clickable element
* `page-loads`: Wait until the `document.readyState` attribute on the DOM changes to _"complete"_
* `true`: Wait unconditionally for the entire `timeout` duration
* `false`: Do not wait at all for any condition, _(logically equivalent to a `no-op` expression)_

Some of these conditions are hierarchical in nature. For example, the `element-clickable` will, as the name suggests, wait for the element to be clickable. However, it is induced that the element must first exist, then be visible before it can be clickable. So an `element-clickable` is implicitly also `element-exists` and `element-visible`.
