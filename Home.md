This is primarily documentation for use-cases and examples of the language.

For development documentation [see here](https://github.com/spicule-kythera/magnesium-script/blob/master/README.md)

***

# Getting Started

Every Magnesium Script will start with the following boilerplate

```yaml
version: magnesium

run:
    - <your code here>
```

The `run` block is the necessary discriminator that defines the entry point to the sequence of Selenium instructions. Everything outside of this block is either interpreted as relevant script meta-data or is simply ignored.

See [Expressions](./Expressions) for more details on available instructions.
