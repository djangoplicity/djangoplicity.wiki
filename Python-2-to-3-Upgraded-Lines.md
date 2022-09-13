# Tools
Official Python 2to3, installed along with Python 3: https://docs.python.org/3/library/2to3.html

# Upgrades

This is a list of manually Upgraded Lines in the process of adding Python 3 Support

## ImportError: cannot import name 'force_unicode' from 'django.utils.encoding' 

Django implements this method for backward compatibility in Python 2 only, in Python 3 the same is implemented by `force_text`

### From
```python
from django.utils.encoding import force_unicode
```
### To
```python
from django.utils.encoding import force_text
```
### Commit
- https://github.com/djangoplicity/djangoplicity/pull/23/commits/5cdc4e4a59eb40a34ae670fa87588328d95432db
### Documentation
- https://docs.djangoproject.com/en/1.11/topics/python3/#string-handling

## TypeError: 'mappingproxy' object does not support item assignment

Since Python 3.3, Class Attributes cannot be assigned via `Class.__dict_[new_class_attribute] = 'new value'`, because the `__dict__` of a class is now a mapping proxy that is read-only, therefore a different function to dynamically add attributes to classes is required, in this case: `setattr`.

### From
```python
def add_model_value( attrs, value, name ):
    if name in attrs:
        raise ImproperlyConfigured( _( 'Cannot add attribute to Model from Archive - attribute name %s already exists' % name ) )
    attrs[name] = value


def add_field( metaclass, attrs, name, default_value, fieldclass, **field_kwargs ):
    try:
        value = getattr( metaclass, name )
    except AttributeError:
        value = default_value
        add_model_value( metaclass.__dict__, value, name )

    if value:
        try:
            field_name = getattr( metaclass, '%s_fieldname' % name )
        except AttributeError:
            field_name = name
            add_model_value( metaclass.__dict__, field_name, '%s_fieldname' % name )
        add_model_field( attrs, fieldclass, field_name, **field_kwargs )
```
### To
```python
def add_model_value( metaclass, value, name ):
    if name in metaclass.__dict__:
        raise ImproperlyConfigured( _( 'Cannot add attribute to Model from Archive - attribute name %s already exists' % name ) )
    setattr(metaclass, name, value)


def add_field( metaclass, attrs, name, default_value, fieldclass, **field_kwargs ):
    try:
        value = getattr( metaclass, name )
    except AttributeError:
        value = default_value
        add_model_value( metaclass, value, name )

    if value:
        try:
            field_name = getattr( metaclass, '%s_fieldname' % name )
        except AttributeError:
            field_name = name
            add_model_value( metaclass, field_name, '%s_fieldname' % name )
        add_model_field( attrs, fieldclass, field_name, **field_kwargs )
```
### Commit
- https://github.com/djangoplicity/djangoplicity/pull/23/commits/4877d4795f649fab86c6962ce24130899186e7b7
### Documentation
- https://docs.python.org/3/library/types.html#types.MappingProxyType
- https://stackoverflow.com/a/32720603/4873750
- https://docs.python.org/2/library/functions.html#setattr
- https://www.toptal.com/python/python-class-attributes-an-overly-thorough-guide

## ImportError: cannot import name 'smart_unicode' from 'django.utils.encoding' 

Django implements this method for backward compatibility in Python 2 only, in Python 3 the same is implemented by `smart_text`
### From
```python
from django.utils.encoding import smart_unicode
```
### To
```python
from django.utils.encoding import smart_text
```
### Commit
- https://github.com/djangoplicity/djangoplicity/pull/23/commits/2d6994f33c5eead93a8f7ee2847543220ba7ec68
### Documentation
- https://docs.djangoproject.com/en/1.11/topics/python3/#string-handling

## TypeError: '<' not supported between instances of 'Country' and 'Country'

The ordering of countries was broken because Country classes from pycountry are not comparable in Python 3, the solution is to sort based on what is available, in this case, the country code

### From
```python
    def getter( x ):
        try:
            return pycountry.countries.get( alpha2=x[0].upper() if x[0] != 'uk' else 'GB' )  # Special case for UK
        except KeyError:
            return x[0]

    countries_list = list(countries.items())
    countries_list.sort( key=getter )
```
### To
```python
    countries_list = list(countries.items())
    countries_list.sort(key=lambda x: x[0])
```
### Commit
- https://github.com/djangoplicity/djangoplicity/pull/23/commits/16dbe8502c9d11abe18cc38a8db529215d61c8bd

## 'Calendar' object has no attribute 'as_string'

### From
```python
return cal.as_string()
```
### To
```python
return cal.to_ical()
```
### Commit
- https://github.com/djangoplicity/djangoplicity/pull/33/commits/f5fb8cc70295f2a47adf2fc6d0e5227344ff88f1
### Documentation
- https://github.com/collective/icalendar/issues/32

## ModuleNotFoundError: No module named 'dp_settings'

In Python 3 the import systems changed to absolute imports, that's why we should explicitly tell that an import is relative.

### From
```python
from dp_settings import *
```
### To
```python
from .dp_settings import *
```
### Commit
- https://github.com/djangoplicity/djangoplicity/pull/33/commits/1fccff3d400ff49145e0d7fe7974e2badd356fec
### Documentation
- https://docs.python.org/2.5/whatsnew/pep-328.html

## Syntax error unpacking tuples in lambda function

In Python 2, unpacking a tuple inside lambda functions parameters was allowed, but it was removed in [Python 3.0](https://www.python.org/dev/peps/pep-3113/)

### From
```python
def _get_ordered(obj, klass):
    fields = [(name, o) for name, o in list(obj.__dict__.items()) if isinstance(o, klass)]
    fields.sort(lambda (name1, obj1), (name2, obj2): cmp(obj1.creation_counter, obj2.creation_counter))
    return fields
```
### To
```python
def _get_ordered(obj, klass):
    fields = [(name, o) for name, o in list(obj.__dict__.items()) if isinstance(o, klass)]
    fields.sort(lambda tuple1, tuple2: cmp(tuple1[1].creation_counter, tuple2[1].creation_counter))
    return fields
```
### Commit
- https://github.com/djangoplicity/djangoplicity/pull/23/commits/3b73836018f8a2c7e261215a28246cc27da6eddd
### Documentation
- https://www.python.org/dev/peps/pep-3113/
- https://stackoverflow.com/questions/11328312/python-lambda-does-not-accept-tuple-argument

## Decoding str is not supported

In this case, there was not a simple solution, it was necessary to check the Python version to keep the same code for Python 2, and solve the issue only for Python3

### From
```python
            for row in report_result.rows:
                cells = []

                for x in row:
                    if isinstance( x, str ):
                        cells.append( str(x, encoding='utf8' ).encode(encoding) )
                    elif isinstance( x, str ):
                        cells.append( x.encode( encoding ) )
                    else:
                        cells.append( str(x).encode(encoding) )

                    # Replace newlines in fields to prevent problems with loading
                    # CSV file.
                    cells = [x.replace("\r\n", '  ') for x in cells]
                    cells = [x.replace("\n", '   ') for x in cells]
```
### To
```python
            for row in report_result.rows:
                import sys

                cells = []

                for x in row:
                    if sys.version_info[0] < 3:
                        if isinstance( x, str ):
                            cells.append( x.encode( encoding ) )
                        else:
                            cells.append( str(x).encode(encoding) )
                    else:
                        cells.append(x)

                    # Replace newlines in fields to prevent problems with loading
                    # CSV file.
                    cells = [x.replace("\r\n", '  ') for x in cells]
                    cells = [x.replace("\n", '   ') for x in cells]
```
### Commit
- https://github.com/djangoplicity/djangoplicity/pull/23/commits/7b204bb439a3b117bd94d553396733d79bf73323
### Documentation
- https://stackoverflow.com/questions/9079036/how-do-i-detect-the-python-version-at-runtime

## TypeError: 'cmp' is an invalid keyword argument for sort()

The `cmp` argument of the method sort has been removed in Python 3, but there is a new `key` argument that can be used and transform the old parameter into the new one using the `cmp_to_key` from the `functools` library.

### From
```python
fileslist = sorted(os.listdir(tiles_dir), cmp=tile_cmp)
```
### To
```python
from functools import cmp_to_key
fileslist = sorted(os.listdir(tiles_dir), key=cmp_to_key(tile_cmp))
```
### Commit
- https://github.com/djangoplicity/djangoplicity/pull/46/commits/436bb0f1adaba6b73af716b6efde7b83adbb64bd
### Documentation
- https://docs.python.org/3/howto/sorting.html#the-old-way-using-the-cmp-parameter
- https://docs.python.org/3/library/functools.html#functools.cmp_to_key
- https://stackoverflow.com/questions/28502774/typeerror-cmp-is-an-invalid-keyword-argument-for-this-function

## TypeError: Unicode-objects must be encoded before hashing

Hashlib receives a bytes-like object as parameter for hashing data. In Python 3, the default storing of strings is unicode, so the string must be encoded before hashing.

### From
```python
email_hash = hashlib.md5(email).hexdigest()
...
m.update(list_id)
```
### To
```python
email_hash = hashlib.md5(str(email).encode("utf-8")).hexdigest()
...
m.update(str(uuid).encode("utf-8"))
```
### Commit
- https://github.com/djangoplicity/djangoplicity-newsletters/commit/69577f7a728becfc7ca46379c70fc31443b4e7a8
### Documentation
- https://docs.python.org/3/library/hashlib.html
- https://stackoverflow.com/questions/7585307/how-to-correct-typeerror-unicode-objects-must-be-encoded-before-hashing
- https://www.xspdf.com/resolution/51003779.html

## TypeError: a bytes-like object is required, not 'str'

In Python 3 there are `bytes` (binary) and `str` (text) objects, former `unicode` type is the same as `str` in Python 3. 
In Python 3 you convert `str` to bytes using `mystr.encode('utf-8')` or the other way around `mybytes.decode('utf-8')`.

The current TypeError happens when you try to do operations mixin `bytes` and `str`, therefore just convert the bytes objects before operating it with `str`.

In this example the issue happens when using `subprocess` which returns `bytes` by default, then a conversion is required:

### From
```python
output = Popen(args, stdout=PIPE, stderr=PIPE).communicate()[0].split('\n')
```
### To
```python
output = Popen(args, stdout=PIPE, stderr=PIPE).communicate()[0].decode('utf-8').split('\n')
```

### Documentation
- https://portingguide.readthedocs.io/en/latest/strings.html
- https://stackoverflow.com/questions/45983589/typeerror-a-bytes-like-object-is-required-not-str-in-subprocess-check-output
