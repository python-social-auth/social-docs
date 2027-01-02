AnyOAuth
========

Backend class
-------------

For Django, add this class path to ``AUTHENTICATION_BACKENDS``. For other
integrations, use the same class path in the framework-specific backend
setting.

.. list-table::
   :header-rows: 1

   * - Backend name
     - Class path
   * - ``anyoauth``
     - ``social_core.backends.anyoauth.AnyOAuth``

AnyOAuth_ is an OAuth 2.0 broker for Google, GitHub and passwordless email
sign-in. The application receives an AnyOAuth project-scoped profile and keeps
its own session; upstream provider tokens never reach the application.

Setup
-----

Create an AnyOAuth project and register your application's exact callback URL,
typically ``https://your-domain.com/complete/anyoauth/``. Then add the backend
to ``AUTHENTICATION_BACKENDS`` and configure your project credentials::

    AUTHENTICATION_BACKENDS = (
        ...
        'social_core.backends.anyoauth.AnyOAuth',
        ...
    )

    SOCIAL_AUTH_ANYOAUTH_KEY = '<client_id>'
    SOCIAL_AUTH_ANYOAUTH_SECRET = '<client_secret>'

The backend uses the AnyOAuth API at ``https://api.anyoauth.com`` by default.
For a custom deployment, set ``SOCIAL_AUTH_ANYOAUTH_BASE_URL`` to an ``https``
origin without a query string or fragment. This URL carries the OAuth client
secret and bearer tokens, so plain ``http`` is accepted only for explicit local
development on ``localhost``, ``127.0.0.1`` or ``::1``. Trailing slashes are
normalized::

    SOCIAL_AUTH_ANYOAUTH_BASE_URL = 'https://auth.example.com'

See the `AnyOAuth documentation`_ and the `Django integration guide`_ for
project setup and framework-specific guidance.

Provider selection
------------------

AnyOAuth defaults to Google. Select GitHub or passwordless email with::

    SOCIAL_AUTH_ANYOAUTH_PROVIDER = 'github'

The accepted values are ``google``, ``github`` and ``email``. Values are matched
case-insensitively, and an unsupported value raises
``AuthConfigurationError`` before the user is redirected. Settings follow the
usual per-backend and global precedence described in
:doc:`../configuration/settings`.

PKCE and state
--------------

The backend inherits the authorization code flow from ``BaseOAuth2PKCE`` and
requires a session-bound ``state`` value and PKCE with the ``S256`` challenge
method. Keep sessions available between the sign-in start and complete requests
so the backend can validate ``state`` and retrieve its code verifier. PKCE
cannot be disabled and no other challenge method is accepted; setting
``SOCIAL_AUTH_ANYOAUTH_USE_PKCE = False`` or another
``SOCIAL_AUTH_ANYOAUTH_PKCE_CODE_CHALLENGE_METHOD`` raises
``AuthConfigurationError``. See :doc:`../exceptions` for the structured error
details.

No OAuth scopes are requested by default: the profile is scoped to your
AnyOAuth project. AnyOAuth is OAuth 2.0 rather than OpenID Connect and does not
issue an ID token; the backend reads the profile from the API instead.

User details
------------

After exchanging the authorization code, the backend calls ``GET /v1/profile``
with the access token and binds the account to the stable ``subject`` claim.
A missing or non-string ``subject`` fails with ``AuthResponseError``
(``code="missing_claim"``) instead of creating an association. Subjects are
scoped to the AnyOAuth project and identities are not merged across upstream
providers, so do not merge accounts by email address.

The profile response maps as follows:

.. list-table::
   :header-rows: 1

   * - Profile field
     - User details
   * - ``subject``
     - ``uid`` (stable account identifier)
   * - ``username``
     - ``username``
   * - ``email``
     - ``email``
   * - ``name``
     - ``fullname``
   * - ``emailVerified``
     - Exposed through ``get_email_verified()``

``first_name`` and ``last_name`` are returned empty; use ``fullname`` for the
display name. The backend stores ``subject``, ``provider``, ``username``,
``name``, ``email``, ``emailVerified``, ``avatarUrl``, ``expires_in`` and
``scope`` in ``extra_data``.

.. _AnyOAuth: https://anyoauth.com/
.. _AnyOAuth documentation: https://anyoauth.com/docs/integrations/
.. _Django integration guide: https://anyoauth.com/docs/integrations/django/
