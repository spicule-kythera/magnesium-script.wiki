These are the list of available expressions in the Magnesium Script language.

# Alert

![image](./images/alert.png)

The alert expression is for interacting with a web-browser alert.

There are two possible alert-box types:

1. Alerts with button actions
1. Alerts with text-boxes

The alert expression can accommodate both of those uses cases via the following.

## Accept

If the alert has a button-action, the `accept` value will click the default accept or _"Ok"_ button.

```yaml
- alert: accept
```

## Dismiss

If the alert has a button-action, the `dismiss` value will click the default dismiss or _"Cancel"_ button.

```yaml
- alert: dismiss
```

## Send Keys

If the alert has a text-box action, the `send-keys` value will send input to the text box.

![image](./images/text-box.png)

```yaml
- alert: send-keys
  send-keys: '<your input>'
```
