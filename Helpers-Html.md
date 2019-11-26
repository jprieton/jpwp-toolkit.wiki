## Import/Aliasing

To use this helper you can importing to an fully qualified name or refer with an alias at top of document, [read more](https://www.php.net/manual/en/language.namespaces.importing.php). In this documentation it is assumed that you are using the recommended statement.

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
&nbsp;&nbsp;&nbsp;&nbsp;Arbitrary content to put inside the tag. This parameter is ignored when is a void element, [read more](http://w3c.github.io/html/syntax.html#void-elements).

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

## Image tag
Builds a img tag. Note that it is not the intention of this method to replace WordPress functions such as `get_post_thumbnail()` or `wp_get_attachment_image()`.

```php
Html::img($src, $attributes = '');
```
### Parameters
**$src** _(string)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp; The `$src` parameter allow a url or data:image, however in this parameter you can use a shorthand, please refer to `pixel`, `not_available` or `placeholder` shorthand for more information.

**$attrbutes** _(string|array)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;Parse the HTML attributes to put in label, you can use query string or associative array.

### Examples
```php
echo Html::img( 'http://path.to/image.jpg' );
    // Outputs <img src="http://path.to/image.jpg" />'

echo Html::img( 'http://path.to/image.jpg', ['class' = 'img-class'] );
    // Outputs <img src="http://path.to/image.jpg"  class="img-class" />'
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

## Magic Methods
Allows to you use a tag name as method aliases of `HTML::tag()`
### Usage
```php
Html::{tag}($content = '', $attributes = []);
```
### Parameters
**$content** _(string)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;Arbitrary content to put inside the tag

**$attrbutes** _(string|array)_ <br>
&nbsp;&nbsp;&nbsp;&nbsp;Parse the HTML attributes to put in label, you can use query string or associative array.

### Examples
```php
echo Html::div( 'My content', [ 'class' => 'foo' ] );
// Is an aliases of
echo Html::tag('div', 'My content', [ 'class' => 'foo' ] );
// Both outputs <div class="foo">My content</div>

// Other examples
echo Html::foo( 'My content', [ 'class' => 'foo' ] );
    // Outputs <foo class="foo">My content</foo>
echo Html::bar( 'Other content', [ 'class' => 'bar' ] );
    // Outputs <bar class="bar">Other content</bar>

// You can also use this but is not recommended because it is poorly readable
$tag = 'div.class-name#id';
echo Html::$tag( 'My content' );
    // Outputs <div id="my-id" class="my-class">My content</foo>
```

## Utils
**Html::parse_attributes(** $attributes **)**

Parse the query string or associative array to convert in html attributes


## Changelog
Version | Description
--------| -------------
0.1.0   | Introduced
