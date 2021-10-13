Every Magnesium Script will start with the following boilerplate

```yaml
version: magnesium
   
run:
    - <your code here>
```

The `run` block is the necessary discriminator that defines the entry point to the sequence of Selenium instructions to run. Everything outside of this block is either interpreted as relevant script metadata or simply ignored.
