This is a list of manually Upgraded Lines in the process of adding Django 2 Support

## 'functools.partial' object has no attribute '__name__'

A partial function, which is a copy of another function with hardcoded attributes doesn't copy the __name__, __doc__ and other attributes from the original function automatically, therefore we must manually update it.

### From
```python
from functools import partial

f = partial(my_func, a=1, b=2)
```

### To
```python
from functools import partial, update_wrapper

f = partial(my_func, a=1, b=2)
update_wrapper(f, my_func)
```

### Documentation
- https://docs.python.org/3/library/functools.html#functools.partial
- http://louistiao.me/posts/adding-__name__-and-__doc__-attributes-to-functoolspartial-objects/

## ModuleNotFoundError: No module named 'django.core.urlresolvers'

Django 2.0 removes the django.core.urlresolvers module, which was moved to django.urls in version 1.10. You should change any import to use [django.urls](https://docs.djangoproject.com/en/2.0/ref/urlresolvers/#django.urls.reverse) instead, like this:

### From
```python
from django.core.urlresolvers import reverse
```

### To
```python
from django.urls import reverse
```

## 'django.utils.encoding' object has no attribute 'python_2_unicode_compatible'

This alias was removed on Django 3, install the package "six" from pypi and use the same function from it.

### From
```python
from django.utils.encoding import python_2_unicode_compatible
```
### To
```python
from six import python_2_unicode_compatible
```

## django.core.exceptions.ImproperlyConfigured: Passing a 3-tuple to include() is not supported. Pass a 2-tuple containing the list of patterns and app_name, and provide the namespace argument to include() instead.

Since Django 2 passing the urls of a custom admin site doesn't required include as it has removed one of its definitions:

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

Another posible situation is having the need to specify the `app_name`, for these situations, we can proceed as follows:

### From
```
url( r'^admin/cache/', include( 'djangoplicity.cache.urls', namespace="admincache_site", app_name="cache" ) ),
```
### To
```
url( r'^admin/cache/', include( ('djangoplicity.cache.urls', "cache"), namespace="admincache_site" ) ),
```

### Documentation
- https://stackoverflow.com/questions/44130643/django-admin-urls
- https://docs.djangoproject.com/en/2.2/ref/urls/#include


## AttributeError: module 'django.contrib.auth.views' has no attribute 'login'

Since Django 2.2 `contrib.auth.views.login(), logout(), password_change(), password_change_done(), password_reset(), password_reset_done(), password_reset_confirm(), and password_reset_complete()` are removed.

From Django 1.11 The `PasswordChangeView, PasswordChangeDoneView, PasswordResetView, PasswordResetDoneView, PasswordResetConfirmView, and PasswordResetCompleteView` class-based views supersede the deprecated `password_change(), password_change_done(), password_reset(), password_reset_done(), password_reset_confirm(), and password_reset_complete()` function-based views.

### From
```python
url( r'^login/$', django.contrib.auth.views.login, { 'template_name': 'login.html' } ),
url( r'^logout/$', django.contrib.auth.views.logout, { 'template_name': 'logout.html' } ),
url( r'^password_reset/$', django.contrib.auth.views.password_reset, { 'email_template_name': 'registration/password_reset_email.txt' }, name='password_reset' ),
url( r'^password_reset/done/$', django.contrib.auth.views.password_reset_done, name='password_reset_done' ),
url( r'^reset/(?P<uidb36>[0-9A-Za-z]+)-(?P<token>.+)/$', django.contrib.auth.views.password_reset_confirm, name='django.contrib.auth.views.password_reset_confirm' ),
url( r'^reset/done/$', django.contrib.auth.views.password_reset_complete, name='password_reset_complete' ),
```
### To
```python
# User authentication
url( r'^login/$', django.contrib.auth.views.LoginView.as_view(template_name='login.html') ),
url( r'^logout/$', django.contrib.auth.views.LogoutView.as_view(template_name='logout.html') ),
url( r'^password_reset/$', django.contrib.auth.views.PasswordResetView.as_view(email_template_name='registration/password_reset_email.txt'), name='password_reset' ),
url( r'^password_reset/done/$', django.contrib.auth.views.PasswordResetDoneView.as_view(), name='password_reset_done' ),
url( r'^reset/(?P<uidb36>[0-9A-Za-z]+)-(?P<token>.+)/$', django.contrib.auth.views.PasswordResetConfirmView.as_view(), name='django.contrib.auth.views.password_reset_confirm' ),
url( r'^reset/done/$', django.contrib.auth.views.PasswordResetCompleteView.as_view(), name='password_reset_complete' ),
```

### Documentation
- https://stackoverflow.com/questions/47065438/attributeerror-module-django-contrib-auth-views-has-no-attribute/52234165
- https://docs.djangoproject.com/en/3.1/internals/deprecation/#deprecation-removed-in-2-1
- https://docs.djangoproject.com/en/3.1/releases/1.11/#django-contrib-auth


## 'TranslationForwardManyToOneDescriptor' object has no attribute 'cache_name'

`TranslationForwardManyToOneDescriptor` is a class with inheritance of `ForwardManyToOneDescriptor` (A class in `django.db.models.fields`), it relied on the presence of the `cache_name` attribute, but it was removed from Django since version 2, therefore the method `__set__` of `TranslationForwardManyToOneDescriptor` had to be updated considering the latest changes of `ForwardManyToOneDescriptor`.

### From
```python
def __set__(self, instance, value):
        '''
        Copied and updated from ForwardManyToOneDescriptor (two ADDED sections)
        '''
        # An object must be an instance of the related class.
        if value is not None and not isinstance(value, self.field.remote_field.model._meta.concrete_model):
            raise ValueError(
                'Cannot assign "%r": "%s.%s" must be a "%s" instance.' % (
                    value,
                    instance._meta.object_name,
                    self.field.name,
                    self.field.remote_field.model._meta.object_name,
                )
            )
        elif value is not None:
            if instance._state.db is None:
                instance._state.db = router.db_for_write(instance.__class__, instance=value)
            elif value._state.db is None:
                value._state.db = router.db_for_write(value.__class__, instance=instance)
            elif value._state.db is not None and instance._state.db is not None:
                if not router.allow_relation(value, instance):
                    raise ValueError('Cannot assign "%r": the current database router prevents this relation.' % value)

        # If we're setting the value of a OneToOneField to None, we need to clear
        # out the cache on any old related object. Otherwise, deleting the
        # previously-related object will also cause this object to be deleted,
        # which is wrong.
        if value is None:
            # Look up the previously-related object, which may still be available
            # since we've not yet cleared out the related field.
            # Use the cache directly, instead of the accessor; if we haven't
            # populated the cache, then we don't care - we're only accessing
            # the object to invalidate the accessor cache, so there's no
            # need to populate the cache just to expire it again.
            related = getattr(instance, self.cache_name, None)

            # If we've got an old related object, we need to clear out its
            # cache. This cache also might not exist if the related object
            # hasn't been accessed yet.
            if related is not None:
                setattr(related, self.field.remote_field.get_cache_name(), None)

            for lh_field, rh_field in self.field.related_fields:
                setattr(instance, lh_field.attname, None)

        # Set the values of the related field.
        else:
            for lh_field, rh_field in self.field.related_fields:
                setattr(instance, lh_field.attname, getattr(value, rh_field.attname))

        # ADDED: If value is translation object, then use the source
        if self.only_sources and self.is_multilingual_object(value) and value.is_translation():
            value = value.source
        # ADDED (end)

        # Set the related instance cache used by __get__ to avoid an SQL query
        # when accessing the attribute we just set.
        setattr(instance, self.cache_name, value)

        # If this is a one-to-one relation, set the reverse accessor cache on
        # the related object to the current instance to avoid an extra SQL
        # query if it's accessed later on.
        if value is not None and not self.field.remote_field.multiple:
            setattr(value, self.field.remote_field.get_cache_name(), instance)
```
### To
```python
# User authentication
def __set__(self, instance, value):
        '''
        Copied and updated from ForwardManyToOneDescriptor (two ADDED sections)
        '''
        # An object must be an instance of the related class.
        if value is not None and not isinstance(value, self.field.remote_field.model._meta.concrete_model):
            raise ValueError(
                'Cannot assign "%r": "%s.%s" must be a "%s" instance.' % (
                    value,
                    instance._meta.object_name,
                    self.field.name,
                    self.field.remote_field.model._meta.object_name,
                )
            )
        elif value is not None:
            if instance._state.db is None:
                instance._state.db = router.db_for_write(instance.__class__, instance=value)
            if value._state.db is None:
                value._state.db = router.db_for_write(value.__class__, instance=instance)
            if not router.allow_relation(value, instance):
                raise ValueError('Cannot assign "%r": the current database router prevents this relation.' % value)
        
        remote_field = self.field.remote_field
        # If we're setting the value of a OneToOneField to None, we need to clear
        # out the cache on any old related object. Otherwise, deleting the
        # previously-related object will also cause this object to be deleted,
        # which is wrong.
        if value is None:
            # Look up the previously-related object, which may still be available
            # since we've not yet cleared out the related field.
            # Use the cache directly, instead of the accessor; if we haven't
            # populated the cache, then we don't care - we're only accessing
            # the object to invalidate the accessor cache, so there's no
            # need to populate the cache just to expire it again.
            related = self.field.get_cached_value(instance, default=None)

            # If we've got an old related object, we need to clear out its
            # cache. This cache also might not exist if the related object
            # hasn't been accessed yet.
            if related is not None:
                remote_field.set_cached_value(related, None)

            for lh_field, rh_field in self.field.related_fields:
                setattr(instance, lh_field.attname, None)

        # Set the values of the related field.
        else:
            for lh_field, rh_field in self.field.related_fields:
                setattr(instance, lh_field.attname, getattr(value, rh_field.attname))

        # ADDED: If value is translation object, then use the source
        if self.only_sources and self.is_multilingual_object(value) and value.is_translation():
            value = value.source
        # ADDED (end)

        # Set the related instance cache used by __get__ to avoid an SQL query
        # when accessing the attribute we just set.
        self.field.set_cached_value(instance, value)

        # If this is a one-to-one relation, set the reverse accessor cache on
        # the related object to the current instance to avoid an extra SQL
        # query if it's accessed later on.
        if value is not None and not remote_field.multiple:
            remote_field.set_cached_value(value, instance)
```

### Documentation
- https://github.com/django/django/blob/stable/2.2.x/django/db/models/fields/related_descriptors.py
- https://github.com/django/django/blob/stable/1.11.x/django/db/models/fields/related_descriptors.py

### Commit
- https://github.com/djangoplicity/djangoplicity/pull/60/filesbject has no attribute 'cache_name'


## 'ManyToManyRel' object has no attribute 'to'

`ForeignObjectRel.to` was removed in Django 2 in favor of `ForeignObjectRel.model`

### From
```python
self.get_manager_base_class(related_model=self.field.remote_field.to),
```
### To
```python
self.get_manager_base_class(related_model=self.field.remote_field.model),
```

### Documentation
- https://github.com/django/django/blob/stable/2.0.x/django/db/models/fields/reverse_related.py
- https://github.com/django/django/blob/stable/1.11.x/django/db/models/fields/reverse_related.py

### Commit
- https://github.com/djangoplicity/djangoplicity/pull/63

## render() got an unexpected keyword argument 'renderer'
backward-incompatible change in Django 2.1:

You may have subclassed `django.forms.widgets.Widget` in your code, or in the code of one of your dependencies. The code may look like this:

```python
class StaticTextWidget (forms.widgets.TextInput):
    """ display text from a field, and use a hidden form to carry its data """
    def render(self, name, value, attrs=None):
        if attrs is None:
            attrs = {}
        final_attrs = self.build_attrs(attrs, {'type': 'hidden', 'name': name})

        final_attrs['value'] = value

        return mark_safe(u'<div style="font-weight:bold">%s<input%s /></div>' % (value, flatatt(final_attrs)))
```
You need to fix the method signature of `render`, so that it looks like this:

```python
def render(self, name, value, attrs=None, renderer=None):
````

### Documentation
- https://stackoverflow.com/a/52039655/14622780
- https://docs.djangoproject.com/en/2.1/releases/2.1/#features-removed-in-2-1

## 'GenerateNewsletterForm' object has no attribute '_css_lists'
This method is used like helper function for rendering an admin view, is called media of NewsletterAdmin class and add it the form that was send by context, in django 2.2 did change the way of add media, generating error, the way correct would to add the object media of the form as follows `media += context['adminform'].media`, but this shows three times the same widget.
````python
def _render_admin_view( self, request, template, context ):

        opts = self.model._meta

        media = self.media
        
        if 'adminform' in context:
            media += context['adminform']

        defaults = {
            'app_label': opts.app_label,
            'opts': opts,
            'media': media,
        }
        defaults.update( context )

        return render(request, template, defaults)
````
### Documentation
- https://docs.djangoproject.com/en/1.11/_modules/django/forms/widgets/
- https://docs.djangoproject.com/fr/2.2/_modules/django/forms/widgets/
- https://docs.djangoproject.com/en/2.2/topics/forms/media/
- https://docs.djangoproject.com/en/2.2/topics/forms/media/#assets-as-a-static-definition
- https://docs.djangoproject.com/en/2.2/releases/2.2/