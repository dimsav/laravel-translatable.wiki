Laravel translatable follows [semantic versioning](http://semver.org/).

In this guide you will find descriptions about how to update from a major version of the package to another.

### From `5.*` to `6.*`

In versions prior to 6, to define a translation as fillable you had to define the fillable fields in both Country and CountryTranslation. This is no longer a requirement.

#### Before 

```php
class Country extends Eloquent {

    use \Dimsav\Translatable\Translatable;

    public $translatedAttributes = array('name');
    protected $fillable = ['code', 'name'];

}

class CountryTranslation extends Eloquent {

    public $timestamps = false;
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