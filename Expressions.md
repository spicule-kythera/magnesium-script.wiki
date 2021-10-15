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

This expression is a keyword for breaking out of an iteration cycle early.

It may only be used inside of the iteration expressions:
* [Do While](#do-while)
* [For](#for)

If it is specified outside of any of the above expressions, an `InvalidExpressionSyntax` Exception will be thrown.

The value specified for the `break` field is inconsequential, and may be any value at all, as the value itself is ignored. The field `break` need only be specified for the expression to take effect.

**Example:** Break from a do-while if an alert appeared

```yaml
- do:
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

This expression is a [Sub-Routine](./Glossary#sub-routines) and an iterator, where by the `do` block is a list of sub-expressions that will execute, so long as the `while` block predicate successfully resolves.

The `do-while` expression is analogous to the logical do-while operation in most modern-languages. This means that the `do` block is guaranteed to run at least once and the predicate for iteration is checked at the **end** of each iteration rather than the start.

There is currently only one operational mode of the `while` predicate:
1. [Wait Type](./Glossary#wait-types) conditions

In other words, the `do` block will run so long as the `wait` sub-expression embedded in the `while` predicate, executes without throwing any error.

**Example:** Take a snapshot of the page, then go to the next page while there is next-button

```yaml
- do:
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

This expression is a [Sub-Routine](./Glossary#sub-routines) and an iterator, where by the `for` block is an iterator-selector which defines a set of items to iterate on and the `do` block is a list of sub-expressions that will execute for-each item in the iterator-selector.

There is currently only one supported mode of operation
