# Oxygen Builder Custom Element Documentation

## Table of Contents

- [Introduction](#introduction)
- [Global Variables](#global-variables)
- [Classes](#classes)
- [Functions](#functions)

## Introduction

This documentation provides a comprehensive guide to developing custom elements in Oxygen Builder. It covers various aspects of creating, configuring, and customizing elements to enhance the functionality of Oxygen Builder.

## Global Variables

| Variable                  | Description                                                          | Link                                                                    |
|---------------------------|----------------------------------------------------------------------|-------------------------------------------------------------------------|
| `$custom_element_manager` | The instance of the custom element manager.                           | [Link](#custom-element-manager)                                         |
| `$custom_elements`        | An array containing registered custom element instances.              | [Link](#custom-elements)                                                |

### Detailed Explanations

#### Custom Element Manager

**Description:** The `$custom_element_manager` variable represents the instance of the custom element manager. It is responsible for managing and registering custom elements in Oxygen Builder.

**Code Example:**
```php
global $custom_element_manager;
```

#### Custom Elements

**Description:** The `$custom_elements` variable is an array that holds instances of registered custom elements. It stores references to all the custom elements available in Oxygen Builder.

**Code Example:**
```php
global $custom_elements;
```

## Classes

| Class                       | Description                                                             | Link                                                                    |
|-----------------------------|-------------------------------------------------------------------------|-------------------------------------------------------------------------|
| `Custom_Element_Manager`    | The class responsible for managing custom elements in Oxygen Builder.    | [Link](#custom-element-manager-class)                                   |
| `Custom_Element_Base`       | The base class for creating custom elements.                             | [Link](#custom-element-base-class)                                      |
| `Custom_Element_Example`    | An example custom element class.                                         | [Link](#custom-element-example-class)                                   |

### Detailed Explanations

#### Custom Element Manager Class

**Description:** The `Custom_Element_Manager` class is responsible for managing custom elements in Oxygen Builder. It provides methods for registering, retrieving, and managing custom elements.

**Code Example:**
```php
class Custom_Element_Manager {
    // Custom element manager implementation...
}
```

#### Custom Element Base Class

**Description:** The `Custom_Element_Base` class serves as the base class for creating custom elements. It provides essential methods and properties that custom element classes can extend and override.

**Code Example:**
```php
class Custom_Element_Base {
    // Custom element base implementation...
}
```

#### Custom Element Example Class

**Description:** The `Custom_Element_Example` class is an example custom element implementation. It showcases the structure and implementation of a custom element class in Oxygen Builder.

**Code Example:**
```php
class Custom_Element_Example extends Custom_Element_Base {
    // Custom element example implementation...
}
```

## Functions

| Function                          | Description                                                      | Link                                                                 |
|----------------------------------|------------------------------------------------------------------|----------------------------------------------------------------------|
| `custom_element_register()`      | Registers a custom element in Oxygen Builder.                     | [Link](#custom-element-register-function)                            |
| `custom_element_deregister()`    | Deregisters a custom element from Oxygen Builder.                 | [Link](#custom-element-deregister-function)                          |
| `custom_element_exists()`        | Checks if a custom element exists in Oxygen Builder.              | [Link](#custom-element-exists-function)                              |
| `custom_element_get_instance()`  | Retrieves an instance of a registered custom element.             | [Link](#custom-element-get-instance-function)                        |
| `custom_element_get_instances()` | Retrieves instances

 of all registered custom elements.            | [Link](#custom-element-get-instances-function)                       |

### Detailed Explanations

#### custom_element_register() Function

**Description:** The `custom_element_register()` function is used to register a custom element in Oxygen Builder. It takes the custom element class name as a parameter and adds it to the list of registered elements.

**Code Example:**
```php
function custom_element_register($class_name) {
    // Custom element registration implementation...
}
```

#### custom_element_deregister() Function

**Description:** The `custom_element_deregister()` function is used to deregister a custom element from Oxygen Builder. It removes the custom element from the list of registered elements.

**Code Example:**
```php
function custom_element_deregister($class_name) {
    // Custom element deregistration implementation...
}
```

#### custom_element_exists() Function

**Description:** The `custom_element_exists()` function checks if a custom element exists in Oxygen Builder. It takes the custom element class name as a parameter and returns a boolean value indicating whether the element is registered.

**Code Example:**
```php
function custom_element_exists($class_name) {
    // Custom element existence check implementation...
}
```

#### custom_element_get_instance() Function

**Description:** The `custom_element_get_instance()` function retrieves an instance of a registered custom element. It takes the custom element class name as a parameter and returns an instance of the element if it exists.

**Code Example:**
```php
function custom_element_get_instance($class_name) {
    // Custom element instance retrieval implementation...
}
```

#### custom_element_get_instances() Function

**Description:** The `custom_element_get_instances()` function retrieves instances of all registered custom elements. It returns an array containing instances of all the registered elements.

**Code Example:**
```php
function custom_element_get_instances() {
    // Custom element instances retrieval implementation...
}
```