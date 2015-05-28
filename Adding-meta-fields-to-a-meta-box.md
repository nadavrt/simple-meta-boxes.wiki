Each meta field is represented by an array, and should be included inside the fields key of the desired metabox. Each field you add to your meta box can accept several keys (arguments).

## Available Field Keys ##
**id** - String. Required. The field id. Should be in slug form and must be unique to this field AND to this box. You cannot use the same field id in different boxes. Example: my_field

**title** -  String. Optional. The title for the field's label. Appears to the left of each field. This is what the end user will see.

**description** - String. Optional A description for the field. Will appear below the actual field.

**class** - Array. Optional. An array of classes that the field will inherit. Can be used for all field types except wysiwyg.

**required** - String. Optional. Add this key to make this a required field. The value of this key should be the string to display if the required field was not filled (or was filled incorrectly). The following field types does not support this feature due to it being redundant: radio,select,colorpicker.

**repeater** - Boolean. Optional. Set to true to make this field a repeater.

**type** - String. Optional. The current field type. The available field types are:
* text
* email
* textarea
* checkbox
* radio
* select
* colorpicker
* file
* wysiwyg

The default field (in case one is not specified) is text. Any illegal field type will be interpreted as a text field. For more information on field types see field types.

## Field Types ##
### text ###
Creates a text input. By default it is not sanitized and can contain HTML and code. If you wish to limit a text field to plain text only pass it through the plain_text sanitation filter. The id and class sanitation filters may also come in handy depending on the situation.
Example:
```php
array(
    'title'    => 'Production Studio',
    'id'      => 'production_studio',
    'type'    => 'text',
),
```

### email ###
Creates an email addresses. Will only accept a valid email address.
Example:
```php
array(
    'title'    => 'Studio Email',
    'id'      => 'studio_email',
    'type'    => 'email',
),
```