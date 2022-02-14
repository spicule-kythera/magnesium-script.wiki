These are the list of available expressions in the Magnesium Script language.

***

# Alert

![image](./images/alert.png)

This expression is for interacting with a web-browser alert.

There are two possible alert-box types:

1. Alerts with button actions
1. Alerts with text-boxes

The alert expression can accommodate both of those uses cases via the following.

**Accept:**

If the alert has a button-action, the `accept` value will click the default accept or _"Ok"_ button.

```yaml
- alert: accept
```

**Dismiss:**

If the alert has a button-action, the `dismiss` value will click the default dismiss or _"Cancel"_ button.

```yaml
- alert: dismiss
```

**Send Keys:**

If the alert has a text-box action, the `send-keys` value will send input to the text box.

![image](./images/text-box.png)

**Example:** Send the keys _"dingus"_ to the text box
```yaml
- alert: send-keys
  send-keys: 'dingus'
```

**Timeout:**

This expression will block-wait for `alert-exists` before attempting the action. See [Wait Types](./Glossary#wait-types) for more details on this behavior.

The wait timeout may be adjusted via the `timeout` field, where the value is time _(in seconds)_.

**Example:** Accept an alert that will appear in the next 10 seconds.
```yaml
- alert: accept
  timeout: 10
```

***

# Break

This expression is a keyword for breaking out of an iterator-based [Sub-Routine](./Glossary#sub-routines).

It may only be used inside of these exact sub-routines:
* [Do While](#do-while)
* [For](#for)

If it is specified outside of any of the above expressions, an `InvalidExpressionSyntax` Exception will be thrown.

The value specified for the `break` field is inconsequential, and may be any value at all, as the value itself is ignored. The field `break` need only be specified for the expression to take effect.

**Example:** Break from a do-while if an alert appeared

```yaml
- do-while:
    - if:
        wait: 1
        until: alert-exits
      then:
        - break: true
      else:
        ...
  while:
    wait: 10
    until: element-clickable
    locator-type: class
    locator: Next
```

***

# Click

This expression is for clicking on web elements using [Locators](./Glossary#locators).

Two modes of clicking are provided which is specified via the `click` field:
* `element`: Click on an element directly
* `js`: Click on an element via a JS wrapper

**Example:** Click on an element with the selector `.Next` within 5 seconds

```yaml
- click: element
  locator-type: class
  locator: Next
```

**Timeout:**

This expression will block-wait for `element-clickable` before attempting the action. See [Wait Types](./Glossary#wait-types) for more details on this behavior.

The wait timeout may be adjusted via the `timeout` field, where the value is time _(in seconds)_.

**Example:** Click on an element with the selector `.Next` within 5 seconds

```yaml
- click: element
  locator-type: class
  locator: Next
  timeout: 5
```

***

# Do While

This expression is a [Sub-Routine](./Glossary#sub-routines) and an iterator, whereby the `do` block is a list of sub-expressions that will execute, so long as the `while` block predicate successfully resolves.

The `do-while` expression is analogous to the logical do-while operation in most modern-languages. This means that the `do` block is guaranteed to run at least once and the predicate for iteration is checked at the **end** of each iteration rather than the start.

There is currently only one operational mode of the `while` predicate:
1. [Wait Type](./Glossary#wait-types) conditions

In other words, the `do` block will run so long as the `wait` sub-expression embedded in the `while` predicate, executes without throwing any error.

**Example:** Take a snapshot of the page, then go to the next page while there is next-button

```yaml
- do-while:
    - wait: 10
      until: page-loads

    - snapshot: true

    - click: element
      locator-type: class
      locator: Next
  while:
    wait: 10
    until: element-clickable
    locator-type: class
    locator: Next
```

***

# Dump Stack

This expression is a developer/debug tool that may be used for development as well as a tool for sandbox-scripting in a local environment.

This takes the stack of HTML contents captured by [Snapshot](./Expressions#snapshot) expressions and dumps them to disk as a directory of `.html` files.

This operation may throw an `IOException` Exception if there are any issues pertaining to the file system. Issues may include but are not limited to:
1. Permission denied to write to output directory
1. No space available on disk

If left uncaught, this will crash the script runtime.

**Example**: Dump the stack to the user's documents folder in their home directory

```yaml
- dump-stack: '~/Documents'
```

**Tag Name:**

The file-names generated when dumping the stack follow the pattern `<i>-<tag-name>.html` where `i` is the position in the stack that the HTML page was when taken, and `tag-name` is by default _"snapshot"_, _(ex: `0-snapshot.html`)_.

The tag name may be adjusted via the `tag-name` field and can be provided any string of file-name-safe characters.

**Example:** Dump the stack with a tag-name of "dingus"

```yaml
- dump-stack: '~/Documents'
  tag-name: 'dingus'
```

One of the files generated may be: `~/Documents/0-dingus.html`

***

# For

This expression is a [Sub-Routine](./Glossary#sub-routines) and an iterator, whereby the `for` block is an iterator-selector which defines a set of items to iterate on and the `do` block is a list of sub-expressions that will execute for-each item in the iterator-selector.

There is currently only one supported mode of operation

## THIS EXPRESSION IS A WIP BETA FEATURE

***

# Get

This expression will direct the browser to a desired url.

The field `get` must be a valid URL string starting with a valid protocol name and a resulting address, i.e. `<protocol>://<address>`. This operation will throw an `java.net.MalformedURLException` exception if the URL string is invalid.

**Example:** Go to DuckDuckGo

```yaml
- get: 'https://duckduckgo.com'
```

***

# If

This expression is a [Sub-Routine](./Glossary#sub-routines) whereby the `then` block and optional `else` block are lists of sub-expressions that will execute if the `if` block predicate successfully resolves.

Currently, the `if` block only supports one mode of operation, where a single `wait` expression is embedded within which must execute successfully in order to resolve _"true"_ and if a `TimeoutException` is thrown then it resolves to _"false"_.

**Example:** If a button with the class `Next` exists, then click on it then take a snapshot, else take a screenshot.

```yaml
- if:
    wait: 1
    until: element-clickable
    locator-type: class
    locator: Next
  then:
    - click: element
      locator-type: class
      locator: Next

    - snapshot: true
  else:
    - screenshot: '~/Pictures'
```

***

# No Op

This expression performs no operation. The value of the `no-op` field may be anything as it is ignored.


**Example:** Do absolutely nothing

```yaml
- no-op: true
```

***

# Screenshot

This expression takes a rasterized image of the browser and saves it to persistence.

The `screenshot` field is only the path to the directory in which the screenshot will be saved to.

**Example:** Take a screenshot
```yaml
- screenshot: '~/Pictures'
```

The file name of the image follows the pattern `<serial number>-<tag name>.png`, whereby `<serial number>` is time in nanoseconds since epoch, and `<tag name>` by default is `magnesium-script`.

The tag name may be edited via the optional `tag-name` field as a string with file-name-safe characters.

**Example:** Take a screenshot with the tag name `demo` and save it to your home pictures folder

```yaml
- screenshot: '~/Pictures'
  tag: demo
```

***

# Select

This expression interacts with an HTML5 select-dropdown element using [Locators](./Glossary#locators).

These select-by options are available:
* `index`: Select the numeric n'th item in a list
* `text`: Select the item in the list that exactly matches the text content of the option element (case sensitive)
* `value`: Select the item in the list that exactly matches the `value` attribute (case sensitive)


**Example:** Select _"Option A"_ by literal text matching the option's text-value.
```yaml
- select: 'Option A'
  by: text
  locator-type: id
  locator: 'anElementID'
```

***

# Send Keys

This expression is for sending keys to an element with a text-input field using [Locators](./Glossary#locators).

The `send-keys` field itself is a string-literal of the desired keys to input.

**Special Keys:**

Special-keys may be sent in-place-of string or character literals by specifying a key name wrapped in braces `{}`. For instance, the special-key: enter may be sent via `"{enter}"`. The name of the special keys are case-insensitive and dashes `-` and underscores `_` are interchangeable. For example, the arrow-left special key may be specified by `"{ARROW_LEFT}"` or `"{arrow-left}"`, or any variation of these two rules.

The complete list of available special-keys may be found in the [Selenium Documentation](https://www.selenium.dev/selenium/docs/api/java/org/openqa/selenium/Keys.html).

Only one single special-key may be sent per `send-keys` expression. Whether or not the input is a special key is automatically detected by matching the input to the regex pattern `\{[a-zA-Z]+[a-zA-Z\-_]+\}`.

**Input Rate:**

If the input is a string-literal and not a special-key, the time, (in milliseconds), between character may be controlled via the optional `input-rate` field. If this field is not specified, it will input characters one-at-a-time with a delay of 100ms per character.

**Example:** Enter the keys "dingus" with no input delay, then hit enter

```yaml
- send-keys: 'dingus'
  locator-type: class
  locator: Search
  input-rate: 0

- send-keys: '{enter}'
  locator-type: class
  locator: Search
```

***

# Snapshot

This expression is for taking a _"snapshot"_ of a page. A snapshot simply captures all of the HTML content of the current page and saves it to the runtime-program's internal snapshot stack.

The value of the `snapshot` field may be anything as this value is ignored.

**Accessing The Stack:**

The snapshot stack stack may be accessed programmatically via the public Magnesium Script Public Interface, specifically the `Program::getSnapshots()` method. Or the stack may also be accessed via the [Dump Stack](./Expressions#dump-stack) operation, whereby the whole stack is dumped to disk as a list of html files.

**Example:** Take a snapshot

```yaml
- snapshot: true
```

# Try

This expression is a [Sub-Routine](./Glossary#sub-routines) whereby the `try` block is a list of sub-expressions that will attempt to execute, and the `catch` block is a dictionary of catch-conditions, whereby each key in this dictionary is the [Slug Name](./Glossary#slug-name) of an exception, and the value is a list of sub-expressions that will execute if the key-specified expression is thrown inside the `try` block.

**Example:** Wait for an element with the class attribute `.Next` to be clickable and then attempt to click it. If the element is not clickable within 10s, take a screenshot. If the element is not in view or no longer in the DOM by the time we click on it, take a snapshot.

```yaml
- try:
    - wait: 10
      until: element-clickable
      locator-type: class
      locator: Next

    - click: element
      locator-type: class
      locator: Next
  catch:
    TimeoutException:
      - screenshot: '~/Pictures'

    ElementNotScrollableIntoViewException:
      - snapshot: true
```

***

# Wait

This expression will block-wait for any specified [Wait Types](./Glossary#wait-types) using [Locators](./Glossary#locators). Whereby the `wait` field is the time, (in seconds), to wait for a certain condition and the `until` field is the condition to wait for.

If the condition is not met by the time specified a runtime-exception may be thrown. The exact runtime-exception thrown is wholly dependent on the wait-condition specified as well as the state of the DOM and its respective elements.

The most common type of exception thrown when a wait-condition fails to meet is the `org.openqa.selenium.TimeoutException` Exception.

_(Note: This is not an exclusive list, there are many more conditions and edge-cases that may lead to other types of exceptions)_

**Example:** Wait 10 seconds until an element is clickable.

```yaml
- wait: 3
  until: element-clickable
  locator-type: class
  locator: Next
```
