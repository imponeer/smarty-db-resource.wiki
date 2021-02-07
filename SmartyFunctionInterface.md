##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\Smarty\Extension\SmartyFunctionInterface

Interface that lets to define smarty function extension

## Implements:
Imponeer\Contracts\Smarty\Extension\SmartyExtensionInterface



## Methods

| Name | Description |
|------|-------------|
|[execute](#smartyfunctioninterfaceexecute)|Execute function|
|[getName](#smartyfunctioninterfacegetname)|Gets name how to register this extension|




### SmartyFunctionInterface::execute

**Description**

```php
public execute (array $params, \Smarty_Internal_Template $template)
```

Execute function



**Parameters**

* `(array) $params`
: Parameters used to call function
* `(\Smarty_Internal_Template) $template`
: Current smarty object instance

**Return Values**

`string|void`




<hr />


### SmartyFunctionInterface::getName

**Description**

```php
public getName (void)
```

Gets name how to register this extension



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />

