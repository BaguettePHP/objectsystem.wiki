Teto Objectsystem
=================

Quick...? Start
---------------

このようなプロパティを持った単純なクラスがあるとします。

```php
<?php
namespace MyApp;

final class Book
{
    /** @var string */
    public $title;
    /** @var \MyApp\Author[] */
    public $authors;
    /** @var \MyApp\ISBN */
    public $isbn;
    /** @var string */
    public $lang; // expects en|fr|zh|ru|es|ar
}
```

以下のように書き直すことで、実行時に型チェックをすることができるようになります。

```php
<?php
namespace MyApp;

/**
 * @property string          $title
 * @property \MyApp\Author[] $authors
 * @property \MyApp\ISBN     $isbn
 * @property string          $lang
 */
final class Book
{
    use \Teto\Object\TypedProperty;

    protected static $property_types = [
        'title'   => 'string',
        'authors' => 'MyApp\Author[]',
        'isbn'    => '?MyApp\ISBN',
        'lang'    => 'enum',
    ];

    protected static $property_types = [
        'lang' => ['en', 'fr', 'zh', 'ru', 'es', 'ar'],
    ];
}
```
