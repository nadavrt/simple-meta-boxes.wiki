## Available Sanitation Filters
All the sanitation filters are defined as methods inside sanitation-methods.php. The following sanitation filters are available out of the box:
* plain_text
* id
* class
* color_picker
* email

Please note that by default the colorpicker and email field types are sanitized using their respective filter (color_picker and email). Changing the methods for these filter will also alter the way the colorpicker and email fields are filtered.

## Using Sanitation Filters
To use a filter add the 'sanitize' key to your field array. The value of the key should be an array containing all the names of the sanitation methods to be used (without the sanitize_ prefix). For example, to use the sanitize_id method on an input field one may create the following field:
array(
    'title'    => 'This will be sanitized:',
    'id'      => 'example_text',
    'type'    => 'text',
    'sanitize' => array('id'),
),

## Creating Custom Sanitation Filters/Methods
With the simple Meta Boxes class creating a filter is as easy as creating a new method in sanitation-methods.php. There are three important rules to consider when creating a new sanitation method:

1. The name of the method must begin with sanitize_ because SMB uses this prefix to index its sanitation methods when it is instantiated.
2. The method must accept a parameter that will hold the data to be sanitized (usually refered to as $data). SMB will automatically pass the required data to this parameter.
3. The method must return the sanitized data, or else the data will be lost.