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

This expression is a
