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
url( r'^login/$', django.contrib.auth.views.LoginView, { 'template_name': 'login.html' } ),
url( r'^logout/$', django.contrib.auth.views.LogoutView, { 'template_name': 'logout.html' } ),
url( r'^password_reset/$', django.contrib.auth.views.PasswordResetView, { 'email_template_name': 'registration/password_reset_email.txt' }, name='password_reset' ),
url( r'^password_reset/done/$', django.contrib.auth.views.PasswordResetDoneView, name='password_reset_done' ),
url( r'^reset/(?P<uidb36>[0-9A-Za-z]+)-(?P<token>.+)/$', django.contrib.auth.views.PasswordResetConfirmView, name='django.contrib.auth.views.password_reset_confirm' ),
url( r'^reset/done/$', django.contrib.auth.views.PasswordResetCompleteView, name='password_reset_complete' ),
```

### Documentation
- https://stackoverflow.com/questions/47065438/attributeerror-module-django-contrib-auth-views-has-no-attribute/52234165
- https://docs.djangoproject.com/en/3.1/internals/deprecation/#deprecation-removed-in-2-1
- https://docs.djangoproject.com/en/3.1/releases/1.11/#django-contrib-auth