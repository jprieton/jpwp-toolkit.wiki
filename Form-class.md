> **Important:** This documentation is still under construction, methods and/or properties may be missing  or not fully documented

<br>

The `Form` class is a helper that provides a set of static methods for generating commonly used HTML form tags.

Nearly all of the methods in this class allow setting additional attributes for the HTML tags they generate. You can specify, for example, `class`, `style` or `id` for an HTML element using the `$attributes` parameter. See the [`HTML::tag()`](#htmltag) for more details.

> **Note**: If your markup is nearly static, it's better to use HTML directly. There's no need to wrap absolutely everything in Html helper calls.

<br>

## Generating tags

The code for generating a tag looks like the following:

```php
// Load the namespace
use JPWPToolkit\Helpers\Form;

$attributes   = [
    'name'  => 'username',
    'id'  	=> 'username',
    'value' => '',
    'type'  => 'text'
];
echo Form::input( $attributes );
```

The `$attributes` is an array of HTML attributes. In this array the key is the name of the attribute (such as `class`, `value` or `id`), and the value is its value. You can also use a query string to set the tag attributes.

The code above will generate the following HTML:

```html
<input name="username" value="" type="text" id="username" />
```

<br>

## Form::input()

Generates a complete HTML input tag. Can be used for generate almost any input tag, some of the other methods in this class are partially a shorthand of this method.

```php
Form::input( array $attributes = [ 'value' => '', 'type'  => 'text' ] )
```

**`$attributes`** _(array|string) (Optional)_ <br>
Associative array of attributes with name-value pairs. These will be rendered as HTML attributes of the resulting tag. See [Html::parse_attributes()](https://github.com/jprieton/jpwp-toolkit/wiki/Html-class#htmlparse_attributes) for more details.

**return** _(string)_ <br>
The generated `input` tag.

#### Example

```php
$attributes = [
    'class' => 'form-control'
];

echo Form::input( $attributes );
```

The code above will generate the following HTML:

```html
<input value="" type="text" class="form-control" />
```

<br>

## Form::textarea()

Generates a complete HTML textarea tag.

```php
Form::textarea( string $content, array $attributes = [ ] )
```

**`$content`** _(string) (Optional)_ <br>
The content to be enclosed between the start and end tags. This parameter is escaped using [esc_textarea()](https://developer.wordpress.org/reference/functions/esc_textarea/).

**`$attributes`** _(array|string) (Optional)_ <br>
Associative array of attributes with name-value pairs. These will be rendered as HTML attributes of the resulting tag. See [Html::parse_attributes()](https://github.com/jprieton/jpwp-toolkit/wiki/Html-class#htmlparse_attributes) for more details.

**return** _(string)_ <br>
The generated `textarea` tag.

#### Example

```php
$attributes = [
    'class' => 'form-control'
];

echo Form::textarea( 'Textarea content' ,$attributes );
```

The code above will generate the following HTML:

```html
<textarea class="form-control">Textarea content</textarea>
```

<br>

## Form::label()

Generates a label tag.

```php
Form::label( string $content, array $attributes = [ ] )
```

**`$content`** _(string) (Optional)_ <br>
The content to be enclosed between the start and end tags. This parameter is escaped using [esc_textarea()](https://developer.wordpress.org/reference/functions/esc_textarea/).

**`$attributes`** _(array|string) (Optional)_ <br>
Associative array of attributes with name-value pairs. These will be rendered as HTML attributes of the resulting tag. 

**return** _(string)_ <br>
The generated `textarea` tag.

#### Example

```php
$attributes = [
     'for' => 'field-id'
];

echo Form::label( 'Field label', $attributes );
// This method is an aliases of the following
echo Html::tag( 'label' , 'Field label', $attributes );
```

In the code above both examples will generate the following HTML:

```html
<label for="field-id">Field label</label>
```

<br>

## Form::options()

Generates a set of options tags.

```php
Form::options( array|string $options, string $selected = '' )
```

**`$options`** _(array|string) (Required)_ <br>
An array with elements to list as `option`  sets. Nested arrays are allowed, in this case the `option` tags will be grouped in `optgroup`. The available shorthands are `weekdays` and `months`  and you can add your own shorthands.

**`$selected` _(string) (Optional)_ <br>
Value to check in the array to mark as `selected`, this value is compared with the key of array.

**return** _(string)_ <br>
The generated `option` tags.

#### Example (simple)

```php
$colors = [
    '#FFFFFF' => __( 'White', 'textdomain' ),
    '#808080' => __( 'Gray', 'textdomain' ),
    '#000000' => __( 'Black', 'textdomain' ),
    '#FF0000' => __( 'Red', 'textdomain' ),
    '#FFFF00' => __( 'Yellow', 'textdomain' ),
    '#008000' => __( 'Green', 'textdomain' ),
    '#0000FF' => __( 'Blue', 'textdomain' ),         
];

echo Form::options( $colors );
```

In the code above will generate the following HTML:

```html
<option value="#FFFFFF">White</option>
<option value="#808080">Gray</option>
<option value="#000000">Black</option>
<option value="#FF0000">Red</option>
<option value="#FFFF00">Yellow</option>
<option value="#008000">Green</option>
<option value="#0000FF">Blue</option>
```

#### Example (advanced)

```php
$animals = [
    'Sky'    => [
        'crow'    => 'Crow',
        'peacock' => 'Peacock',
        'dove'    => 'Dove',
        'sparrow' => 'Sparrow',
        'owl'     => 'Owl',
    ],
    'Ground' => [
        'squirrel' => 'Squirrel',
        'dog'      => 'Dog',
        'lion'     => 'Lion',
        'mouse'    => 'Mouse',
        'horse'    => 'Horse',
    ],
    'Sea'    => [
        'whale'    => 'Whale',
        'seahorse' => 'Seahorse',
        'shark'    => 'Shark',
        'octopus'  => 'Octopus',
        'fish'     => 'Fish',
    ],
];

echo Form::options( $animals, 'octopus' );
```

In the code above will generate the following HTML:

```html
<optgroup label="Sky">
    <option value="crow">Crow</option>
    <option value="peacock">Peacock</option>
    <option value="dove">Dove</option>
    <option value="sparrow">Sparrow</option>
    <option value="owl">Owl</option>
</optgroup>
<optgroup label="Ground">
    <option value="squirrel">Squirrel</option>
    <option value="dog">Dog</option>
    <option value="lion">Lion</option>
    <option value="mouse">Mouse</option>
    <option value="horse">Horse</option>
</optgroup>
<optgroup label="Sea">
    <option value="whale">Whale</option>
    <option value="seahorse">Seahorse</option>
    <option value="shark">Shark</option>
    <option value="octopus" selected>Octopus</option>
    <option value="fish">Fish</option>
</optgroup>
```

Note that the options is grouped in `optgroup` and the `octopus` option is selected.



<br>









## See Also

* [Html Class](https://github.com/jprieton/jpwp-toolkit/wiki/Html-class)

<br>

## Change log
Version | Description
--------| -------------
0.1.0   | Introduced
