This is a list of manually Upgraded Lines in the process of adding Django 2 Support

## django.core.exceptions.ImproperlyConfigured: Passing a 3-tuple to include() is not supported. Pass a 2-tuple containing the list of patterns and app_name, and provide the namespace argument to include() instead.

Since Django 2 passing the urls of a custom admin site doesn't required include as it have remove on of its definitions:

### From
```python
url( r'^admin/system/', include(adminlogs_site.urls), { 'extra_context': { 'ADMINLOGS_SITE': True }  } ),
url( r'^admin/', include(admin_site.urls), { 'extra_context': { 'ADMIN_SITE': True }  } ),
```
### To
```python
url( r'^admin/system/', adminlogs_site.urls, { 'extra_context': { 'ADMINLOGS_SITE': True }  } ),
url( r'^admin/', admin_site.urls, { 'extra_context': { 'ADMIN_SITE': True }  } ),
```

### Documentation
- https://stackoverflow.com/questions/44130643/django-admin-urls
- https://docs.djangoproject.com/en/2.2/ref/urls/#include