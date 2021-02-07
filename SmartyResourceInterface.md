##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\Smarty\Extension\SmartyResourceInterface

Defines custom smarty resource type

## Implements:
Imponeer\Contracts\Smarty\Extension\SmartyExtensionInterface



## Methods

| Name | Description |
|------|-------------|
|[getBasename](#smartyresourceinterfacegetbasename)|Gets basename for compiled filename|
|[getContent](#smartyresourceinterfacegetcontent)|Load template's source into current template|
|[getName](#smartyresourceinterfacegetname)|Gets name how to register this extension|
|[populate](#smartyresourceinterfacepopulate)|Populate source with meta data from resource|




### SmartyResourceInterface::getBasename

**Description**

```php
public getBasename (\Smarty_Template_Source $source)
```

Gets basename for compiled filename



**Parameters**

* `(\Smarty_Template_Source) $source`
: source object

**Return Values**

`string`

> resource's basename


<hr />


### SmartyResourceInterface::getContent

**Description**

```php
public getContent (\Smarty_Template_Source $source)
```

Load template's source into current template



**Parameters**

* `(\Smarty_Template_Source) $source`
: source

**Return Values**

`string`

> template source


**Throws Exceptions**


`\SmartyException`
> if source cannot be loaded

<hr />


### SmartyResourceInterface::getName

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


### SmartyResourceInterface::populate

**Description**

```php
public populate (\Smarty_Template_Source $source, \Smarty_Internal_Template $template)
```

Populate source with meta data from resource



**Parameters**

* `(\Smarty_Template_Source) $source`
: source
* `(\Smarty_Internal_Template) $template`
: template

**Return Values**

`void`


<hr />

