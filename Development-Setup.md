We provide a [ddev](https://ddev.com) setup for developers which helps you to:

- Setup the developnment environment in Docker
- Install Magento test environments for Magento 2.3 and Magento 2.4
- Commmands to run qa checka and PHPUnit tests

If you have ddev installed on your machine then clone the forked repository and run:

```sh
ddev start
```

The ddev setup should install all Composer dependencies and setup test Magento instances.

## Tests

### QA Check

Check code against coding standard rules.

```sh
ddev qa
```

### Test Magento 2.4

```sh
ddev unit-test-24
```

### Test Magento 2.3

```sh
ddev unit-test-23
```