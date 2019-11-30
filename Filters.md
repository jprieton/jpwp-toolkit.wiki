> **Important:** This documentation is still under construction, some filters may be missing  or not fully documented

## jpwp_toolkit_social_network_links

Filters the array of list of social network links that can be edited in the **Social** page of the **Settings** section in the WordPress admin.

```php
apply_filter('jpwp_toolkit_social_network_links', array $networks );
```
**`$networks`** _(array)_ <br>
The `keyword => label` array of social networks.

**return** _(array)_ <br>
The updated social network array

#### Example

The following example the code adds a *GitHub* field.
```php
function add_github_link($networks) {
    $networks['github'] = 'GitHub';
    return $networks;
}

add_filter('jpwp_toolkit_social_network_links', 'add_github_link');
```

<br>

## jpwp_toolkit_helpers_form_options

This hook filter the content passed to [Form::options()](https://github.com/jprieton/jpwp-toolkit/wiki/Form-class#formoptions) method before construct the HTML elements. Is a quick method to add a shorthand to options.

```php
apply_filter('jpwp_toolkit_helpers_form_options', array|string $options );
```

**`$options`** _(array|string)_ <br>
An array with the options

**return** _(array)_ <br>
The updated options array.

#### Example

The following example the code adds the `colors` shorthand.

```php
function add_color_options($options) {
    // Always check if $options is your shorthand before process it.
    if ('colors' != $options) {
        // Isn't 'colors' shorthand, then returns the value unfiltered.
        return $options;
    }

    $colors = [
        '#FFFFFF' => __( 'White', 'textdomain' ),
        '#808080' => __( 'Gray', 'textdomain' ),
        '#000000' => __( 'Black', 'textdomain' ),
        '#FF0000' => __( 'Red', 'textdomain' ),
        '#FFFF00' => __( 'Yellow', 'textdomain' ),
        '#008000' => __( 'Green', 'textdomain' ),
        '#0000FF' => __( 'Blue', 'textdomain' ),         
    ];

    return $colors;
}

add_filter('jpwp_toolkit_helpers_form_options', 'add_color_options');
```

Now you can use the `colors` shorthand to show these options.

```php
echo Form::options( 'colors' );
```

The code above will generate the following HTML:

```html
<option value="#FFFFFF">White</option>
<option value="#808080">Gray</option>
<option value="#000000">Black</option>
<option value="#FF0000">Red</option>
<option value="#FFFF00">Yellow</option>
<option value="#008000">Green</option>
<option value="#0000FF">Blue</option>
```

<br>

 