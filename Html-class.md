> **Important:** This documentation is still under construction, methods and/or properties may be missing  or not fully documented

The HTML Helper file contains functions that assist in working with HTML, provides a set of static methods for generating commonly used HTML tags

Nearly all of the methods in this class allow setting additional html attributes for the html tags they generate. You can specify, for example, `class`, `style` or `id` for an html element using the `$options` parameter. See the documentation of the `tag()` method for more details.

> **Note**: If your markup is nearly static, it's better to use HTML directly. There's no need to wrap absolutely everything in Html helper calls.

## Generating tags

The code for generating a tag looks like the following:
```php
// Load the namespace
use JPWPToolkit\Helpers\Html;

echo Html::tag( 'p', 'Lorem ipsum dolor sit amet', ['class' => 'text-justify'] );
```
The first argument is the tag name. The second one is the content to be enclosed between the start and end tags. The third one is an array of HTML attributes. In this array the key is the name of the attribute (such as `class`, `href` or `target`), and the value is its value. You can also use a query string to set the tag attributes.

The code above will generate the following HTML:

```html
<p class="text-justify">Lorem ipsum dolor sit amet</p>
```

## Usage

To use this helper you can importing to an fully qualified name or refer with an alias at top of document, [read more](https://www.php.net/manual/en/language.namespaces.importing.php).

In this documentation it is assumed that you are using the recommended statement.

```php
// Import (Recommended)
use JPWPToolkit\Helpers\Html;
echo Html::tag($tag, $content, $attributes);

// Alias (If you want use alongside other Html class)
use JPWPToolkit\Helpers\Html as MyAlias;
echo MyAlias::tag($tag, $content, $attributes);

// Fully Qualified Name
echo JPWPToolkit\Helpers\Html::tag($tag, $content, $attributes);
```

## Arbitrary tag
Build an arbitray HTML tag.
```php
Html::tag($tag, $content = '', $attributes = []);
```
### Parameters
**$tag** _(string)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;The HTML tag, this parameter allows some shorthands, similar to basic css selectors sintaxis.

**$content** _(string)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;Arbitrary content to put inside the tag. This parameter is ignored when is a [void element](http://w3c.github.io/html/syntax.html#void-elements).

**$attrbutes** _(string|array)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;Parse the HTML attributes to put in label, you can use query string or associative array.

### Examples
```php
// Usage of $tag parameter
echo Html::tag('div');
    // Outputs <div></div>

echo Html::tag('span.class-name');
    // Outputs <span class="class-name"></span>

echo Html::tag('p.class-name.other-class');
    // Outputs <p class="class-name other-class"></p>

echo Html::tag('foo#id');
    // Outputs <foo id="id"></foo>

echo Html::tag('bar#id.class-name');
    // Outputs <bar id="id" class="class-name"></bar>

// Usage of $content parameter
echo Html::tag('div', 'My content');
    // Outputs <div>My content</div>

// Usage of $attibutes parameters
echo Html::tag('div', 'My content', 'id=id&class=class-name&data-attr=custom-attr');
echo Html::tag('div', 'My content', ['id' => 'id', 'class' => 'class-name', 'data-attr' => 'custom-attr']);
    // Both outputs <div id="id" class="class-name" data-attr="custom-attr">My content</div>

// Self closing tags
echo Html::tag('br');
    // Outputs <br />

echo Html::tag('meta', '', 'charset=utf-8');
    // Outputs <meta charset="utf-8" />

// Note that $content parameter is ignored
echo Html::tag('link', 'Any content', [ 'rel' => 'icon', 'href' => 'favicon.ico']);
    // Outputs <link rel="icon" href="favicon.ico" />
```

## Lists
Build an ordered/unordered list.
```php
Html::ol($list, $attributes = []);
Html::ul($list, $attributes = []);
```
### Parameters
**$list** _(array)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;Array with elements to list in ul/ol tag. Nested arrays is allowed, see example.

**$attrbutes** _(string|array)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;Parse the HTML attributes to put in label, you can use query string or associative array.

### Examples

```php
$simple_list = [ 'red', 'blue', 'green', 'yellow' ];
echo Html::ul( $simple_list )

    // Outputs
    // <ul>
    //   <li>red</li>
    //   <li>blue</li>
    //   <li>green</li>
    //   <li>yellow</li>
    // </ul>

$nested_list = [
    'colors'  => [ 'red', 'blue', 'green', 'yellow' ],
    'numbers' => [ 'one', 'two', 'three', 'four', ]
];
echo Html::ol( $nested_list );

    // Outputs
    // <ol>
    //   <li>colors
    //     <ol>
    //       <li>red</li>
    //       <li>blue</li>
    //       <li>green</li>
    //       <li>yellow</li>
    //     </ol>
    //   </li>
    //   <li>numbers
    //     <ol>
    //       <li>one</li>
    //       <li>two</li>
    //       <li>three</li>
    //       <li>four</li>
    //     </ol>
    //   </li>
    // </ol>
```

## Mailto
Builds a mailto link with converted email addresses characters to HTML entities to block spam bots. This function uses the WordPress' function `antispambot()`.

```php
Html::mailto($email, $content = '', $attributes = []);
```
### Parameters
**$email** _(string)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;The email address.

**$content** _(string)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;Arbitrary content to put inside the tag, if is empty shows the $email value.

**$attrbutes** _(string|array)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;Parse the HTML attributes to put in label, you can use query string or associative array.

### Examples
```php
echo Html::mailto('mail@domain.com', 'My Email');
    // Outputs <a href="[ofuscated email]">My Email</a>

echo Html::mailto('mail@domain.com');
    // Outputs <a href="[ofuscated email]">[ofuscated email]</a>

// Note that when $content is an email is ofuscated but if is an
// string that contains more than an email is passed without ofuscate

echo Html::mailto('mail@domain.com', 'mail@domain.com');
    // Outputs <a href="[ofuscated email]">[ofuscated email]</a>

echo Html::mailto('mail@domain.com', 'Write to mail@domain.com');
    // Outputs <a href="[ofuscated email]">Write to mail@domain.com</a>
```

## tag()
Generates a complete HTML tag.

```php
Html::tag( $tag, $content = '', $attributes = [] );
```
**$tag** _(string|boolean|null)_ <br>
The HTML tag, this parameter allows some shorthands, similar to basic css selectors sintaxis. If `$tag` is `null` or `false`, the corresponding content will be rendered without any tag.

**$content** _(string)_ <br>
The content to be enclosed between the start and end tags. This parameter is ignored when is a [void element](http://w3c.github.io/html/syntax.html#void-elements).

**$attrbutes** _(string|array)_ <br>
The HTML tag attributes in terms of name-value pairs. These will be rendered as the attributes of the resulting tag, you can use query string or associative array. The values will be escaped using the [esc_attr()](https://developer.wordpress.org/reference/functions/esc_attr/). See the documentation of the [parse_attributes()](#parse_attributes) method for more details.

**return** _(string)_ <br>
The generated HTML tag

#### Example
```php
echo Html::tag( 'p', 'Lorem ipsum dolor sit amet', ['class' => 'text-justify'] );
```
The code above will generate the following HTML:

```html
<p class="text-justify">Lorem ipsum dolor sit amet</p>
```
## img()
Generates an img tag. Note that it is not the intention of this method to replace WordPress functions such as `get_post_thumbnail()` or `wp_get_attachment_image()`.

```php
Html::img( string $src, array|string $attributes = [] );
```
**$src** _(string)_ <br>
The `$src` parameter allow a url or `data:image`, however in this parameter you can add filters to allows use of shorthands, please refer to `pixel`, `not_available` or `placeholder` shorthand documentation for more information.

**$attrbutes** _(string|array)_ <br>
The HTML tag attributes in terms of name-value pairs. These will be rendered as the attributes of the resulting tag, you can use query string or associative array. The values will be escaped using the [esc_attr()](https://developer.wordpress.org/reference/functions/esc_attr/). See the documentation of the [parse_attributes()](#parse_attributes) method for more details.

**return** _(string)_ <br>
The generated HTML tag

#### Example
```php
echo Html::img( 'http://path/to/image.jpg', [ 'class' => 'img-fluid' ] );
```
The code above will generate the following HTML:

```html
<img src="http://path/to/image.jpg" class="img-fluid" />
```

## open()
Generates an open HTML tag.

```php
Html::open( string $tag, array|string $attributes = [] );
```
**$tag** _(string)_ <br>
Required. The HTML tag, this parameter allows some shorthands, similar to basic css selectors sintaxis. If `$tag` is a [void element](http://w3c.github.io/html/syntax.html#void-elements) will be generated with the trailing slash.

**$attrbutes** _(string|array)_ <br>
The HTML tag attributes in terms of name-value pairs. These will be rendered as the attributes of the resulting tag, you can use query string or associative array. The values will be escaped using the [esc_attr()](https://developer.wordpress.org/reference/functions/esc_attr/). See the documentation of the [parse_attributes()](#parse_attributes) method for more details.

**return** _(string)_ <br>
The generated open HTML tag.

#### Example
```php
echo Html::open( 'p', ['class' => 'text-justify'] );
```
The code above will generate the following HTML:

```html
<p class="text-justify">
```

## close()
Generates a close HTML tag.

```php
Html::close( string $tag );
```
**$tag** _(string)_ <br>
Required. The HTML tag, this parameter allows some shorthands, similar to basic css selectors sintaxis. If `$tag` is a [void element](http://w3c.github.io/html/syntax.html#void-elements) will be generated with the trailing slash.

**return** _(string)_ <br>
The generated close HTML tag.

#### Example
```php
echo Html::close( 'p' );
```
The code above will generate the following HTML:

```html
</p>
```

## Magic Methods
Allows to you use a tag name as method aliases of `HTML::tag()`
```php
Html::{$tag}($content = '', $attributes = []);
```

**$tag** _(string)_ <br>
Required. The HTML tag, this parameter allows some shorthands, similar to basic css selectors sintaxis. If `$tag` is a [void element](http://w3c.github.io/html/syntax.html#void-elements) will be generated with the trailing slash.

**$content** _(string)_ <br>
The content to be enclosed between the start and end tags. This parameter is ignored when is a [void element](http://w3c.github.io/html/syntax.html#void-elements).

**$attrbutes** _(string|array)_ <br>
The HTML tag attributes in terms of name-value pairs. These will be rendered as the attributes of the resulting tag, you can use query string or associative array. The values will be escaped using the [esc_attr()](https://developer.wordpress.org/reference/functions/esc_attr/). See the documentation of the [parse_attributes()](#parse_attributes) method for more details.

**return** _(string)_ <br>
The generated HTML tag

#### Example
```php
// Using tag() method
echo Html::tag( 'p', 'Lorem ipsum dolor sit amet', ['class' => 'text-justify'] );
// Using magic method
echo Html::p( 'Lorem ipsum dolor sit amet', ['class' => 'text-justify'] );
```
Both codes above will generate the following HTML:

```html
<p class="text-justify">Lorem ipsum dolor sit amet</p>
```

## parse_attributes()
Parse the query string or associative array to convert to html attributes

```php
Html::parse_attributes( array $attributes = [] );
```
**$attrbutes** _(string|array)_ <br>
The HTML tag attributes in terms of name-value pairs. These will be rendered as the attributes of the resulting tag, you can use query string or associative array. The values will be escaped using the [esc_attr()](https://developer.wordpress.org/reference/functions/esc_attr/).

**return** _(string)_ <br>
The generated attributes for HTML tag

#### Example
```php
$attributes = [
    // defined, will be generated as pair key/value
    'attribute_defined' => 'value',
    // empty string, will be generated as pair key/value
    'attribute_empty'   => '',
    // null, will be generated as key only
    'attribute_null'    => null,
    // false, will not be generated
    'attribute_false'   => false,
    // true, will be generated as key only
    'attribute_true'   => true,
    // value only, will be generated as key only
    'only_value',
];

echo Html::parse_attributes( $attributes );
```
The code above will generate the following string:

```html
attribute_defined="value" attribute_empty="" attribute_null attribute_true only_value
```
Note that the attribute with value `false` is omitted, when the value is `true`, `null` or don't have a name, then is rendered as [boolean attribute](https://html.spec.whatwg.org/multipage/common-microsyntaxes.html#boolean-attributes). A practical example for this behavior like the following:

```php
$attributes = [
    'class'    => 'form-control',
    'type'     => 'text',
    'readonly' => false,
    'value'    => '',
    'disabled' => null,
    'required',
];

echo Html::tag( 'input', '', $attributes );
```
The code above will generate the following string:

```html
<input class="form-control" type="text" value="" disabled required />
```
Note that, in this example, the `readonly` attribute is not rendered but the `disabled` and `required` does.

## See Aso

* [Form](Form-class.md)

## Changelog
Version | Description
--------| -------------
0.1.0   | Introduced
