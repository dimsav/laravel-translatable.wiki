Laravel translatable follows [semantic versioning](http://semver.org/).

In this guide you will find descriptions about how to update from a major version of the package to another.

## From `5.*` to `6.*`

### Fillable fields

In versions prior to 6, to define a translation as fillable you had to define the fillable fields in both Country and CountryTranslation. This is no longer a requirement.

#### Before 

```php
class Country extends Eloquent {

    use \Dimsav\Translatable\Translatable;

    public $translatedAttributes = array('name');
    protected $fillable = ['code', 'name'];

}

class CountryTranslation extends Eloquent {

    protected $fillable = ['name'];

}
```

#### After


```php
class Country extends Eloquent {

    use \Dimsav\Translatable\Translatable;

    public $translatedAttributes = array('name');
    protected $fillable = ['code'];

}

class CountryTranslation extends Eloquent {

    protected $fillable = ['name'];

}
```

### Always fillable option

The [always_fillable](https://github.com/dimsav/laravel-translatable/blob/a1fa9a0b55a4ef76d8726b76c45bb0184317006a/src/config/translatable.php#L62-L74) setting has been removed for good practice and security reasons. Now that fillable fields in translation models are setup like in any other Laravel model.

Remove this line from the config file `translatable.php`:

```php
[
    'always_fillable' => false,`
]
```