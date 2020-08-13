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
