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

The `run` block is the necessary discriminator that defines the entry point to the sequence of Selenium instructions to run. Everything outside of this block is either interpreted as relevant script metadata or simply ignored.

See the [expressions and instructions](./Expressions.md) page for per-instruction details.
