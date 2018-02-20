# Core overriding

This module overwrites some core classes using the Magento plugin system or `di.xml` with the `prefer` tag for example.

The following list will give you some more info on how the module works.

## Database
The module adds a single column to the `eav_attribute` table. This table keeps track of attribute properties. The column added is `tooltip` with the type `TEXT`. This stores the tooltip content.

## di.xml

### `Magento\Catalog\Block\Adminhtml\Product\Attribute\Edit\Tab\Main`:

This file is used to create the main tab for *Stores > Attributes > Product > Edit (any attribute)* and add a `tooltip` field.

- Override the `__construct` method to inject a WYSIWYG config instance
- Override `_prepareForm` to add an extra `editor` field using the WYSIWYG config.

### `Magento\Catalog\Block\Product\View\Attributes`:
- Override `getAdditionalData` to add the `tooltip` field to the result array. This method is used for the product details on the product view page.

Around line ~30 in `Block/Product/View/Attributes.php` see:
```php
 $data[$attribute->getAttributeCode()] = [
     'label' => __($attribute->getStoreLabel()),
     'value' => $value,
     'code' => $attribute->getAttributeCode(),
     'tooltip' => $attribute->getData('tooltip'),
];
```

