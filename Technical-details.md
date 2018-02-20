# Intro

This module overwrites some core classes using the Magento plugin system or `di.xml` with the `prefer` tag for example.

The following list will give you some more info on how the module works.

## Database
The module adds a single column to the `eav_attribute` table. This table keeps track of attribute properties. The column added is `tooltip` with the type `TEXT`. This stores the tooltip content.

## Extending the core

### `Magento\Catalog\Block\Adminhtml\Product\Attribute\Edit\Tab\Main`:
Extended by: `Spaggel\Tooltip\Block\Adminhtml\Product\Attribute\Edit\Tab\Main`

This class is used to create the main tab for *Stores > Attributes > Product > Edit (any attribute)* and add a `tooltip` field.

- Override the `__construct()` method to inject a WYSIWYG config instance
- Override `_prepareForm()` to add an extra `editor` field using the WYSIWYG config.

### `Magento\Catalog\Block\Product\View\Attributes`:
Extended by: `Spaggel\Tooltip\Block\Product\View\Attributes` 

This class is used for the product details on the product view page.

- Override `getAdditionalData()` to add the `tooltip` field to the result array.

Around line ~30 in (the module) file `Block/Product/View/Attributes.php` see:
```php
 $data[$attribute->getAttributeCode()] = [
     'label' => __($attribute->getStoreLabel()),
     'value' => $value,
     'code' => $attribute->getAttributeCode(),
     'tooltip' => $attribute->getData('tooltip'), // add the tooltip content
];
```

### `Magento\ConfigurableProduct\Model\ConfigurableAttributeData`:
Extended by: `Spaggel\Tooltip\Model\ConfigurableAttributeData`

This class provides the swatch attribute data for configurable products. 

- Override `getAttributesData()` to add the `tooltip` field to the result array. The data from getAttributes data is used in `getJsonConfig()` which is found in the `Magento\ConfigurableProduct\Block\Product\View\Type\Configurable` class.

#### Overriding the configurable products renderer (ProductSwatchPlugin)

 The `getJsonConfig()` method outputs the config as JSON object on the product view page. The (default)template which calls this method is: `Magento_Swatches::product/view/renderer.phtml`. This template is defined as a constant (in Magento 2.2) and is called using the `getRendererTemplate()` in the `ConfigurableAttributeData` class. This prevents us from setting a template using XML.

This is where the `ProductSwatchPlugin` class comes is. This plugin intercepts the `setTemplate` call using a *before* handler (`beforeSetTemplate`) and sets it to the custom template (`vendor/spaggel/tooltip/view/frontend/templates/product/view/renderer.phtml`).

**More info about why we need a custom template is coming soon**

### 