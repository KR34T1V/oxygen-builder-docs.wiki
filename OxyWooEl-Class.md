# Class OxyWooEl

The `OxyWooEl` class extends the `OxyEl` class and provides additional functionality for WooCommerce elements.

## Table of Contents

- [Class Details](#class-details)
- [Methods](#methods)

## Class Details

- **Class Name**: `OxyWooEl`
- **Extends**: `OxyEl`

### Properties

| Property      | Type     | Description                                 |
|---------------|----------|---------------------------------------------|
| El            | Variable | Instance of the `OxyEl` class.               |
| woo_button_place | Function | Returns the placement of the WooCommerce button. |

### Methods

The `OxyWooEl` class provides the following methods:

| Method             | Parameters                   | Return Type | Description                                                           |
|--------------------|------------------------------|-------------|-----------------------------------------------------------------------|
| `init`             | -                            | Void        | Initializes the class and sets the assets path.                       |
| `render`           | `$options`, `$defaults`, `$content` | Void        | Renders the element and checks if the product is available.           |
| `class_names`      | -                            | Array       | Returns an array of class names for the WooCommerce element.          |
| `woo_button_place` | -                            | String      | Returns the placement of the WooCommerce button.                      |
| `button_place`     | -                            | String      | Returns the placement of the WooCommerce button in a specific format. |

### `init`

```php
function init()
```

Initializes the `OxyWooEl` class by using AJAX controls and setting the assets path.

### `render`

```php
function render($options, $defaults, $content)
```

Renders the element based on the provided options, defaults, and content. It also checks if the product is available and calls the corresponding WooCommerce template if available.

### `class_names`

```php
function class_names()
```

Returns an array of class names for the WooCommerce element.

### `woo_button_place`

```php
function woo_button_place()
```

Returns the placement of the WooCommerce button.

### `button_place`

```php
function button_place()
```

Returns the placement of the WooCommerce button in a specific format.

Please note that this documentation is based on the given code snippet and may not include all the properties, methods, or details of the actual implementation.