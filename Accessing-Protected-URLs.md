Our special ``protected-url`` REST API URI is set to only accept authenticated requests via the ``REST_FRAMEWORK`` global defined in ``auth.settings``:

    REST_FRAMEWORK = {
        # Use Django's standard `django.contrib.auth` permissions,
        # or allow read-only access for unauthenticated users.
        'DEFAULT_PERMISSION_CLASSES': (
            'rest_framework.permissions.IsAuthenticated',
            ...
        ),
    ...
    ),