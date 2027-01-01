OIDC (OpenID Connect)
=====================

Backend class
-------------

For Django, add this class path to ``AUTHENTICATION_BACKENDS``. For other
integrations, use the same class path in the framework-specific backend
setting.

.. list-table::
   :header-rows: 1

   * - Backend name
     - Class path
   * - ``oidc``
     - ``social_core.backends.open_id_connect.OpenIdConnectAuth``

The OIDC_ backend allows authentication against a generic OIDC provider.
The backend class is `OpenIdConnectAuth` with name `oidc`.  A minimum
configuration is::

    SOCIAL_AUTH_OIDC_OIDC_ENDPOINT = 'https://.....'
    SOCIAL_AUTH_OIDC_KEY = '<client_id>'
    SOCIAL_AUTH_OIDC_SECRET = '<client_secret>'

The remaining configuration will be auto-detected, by fetching::

    <SOCIAL_AUTH_OIDC_OIDC_ENDPOINT>/.well-known/openid-configuration

This class can be used standalone, but is also the base class for some other
backends.

Client authentication
---------------------

``SOCIAL_AUTH_OIDC_TOKEN_ENDPOINT_AUTH_METHOD`` selects how the backend
authenticates to the provider's token endpoint, for logins and token refreshes:

.. list-table::
   :header-rows: 1

   * - Method
     - What is sent
   * - ``client_secret_basic``
     - The client secret, with HTTP Basic authentication
   * - ``client_secret_post``
     - The client secret, in the request body
   * - ``client_secret_jwt``
     - A JWT protected by an HMAC made with the client secret
   * - ``private_key_jwt``
     - A JWT signed with a private key
   * - ``none``
     - Only the client ID, for public clients that cannot keep a secret

When the setting is empty, the login uses ``client_secret_basic`` if the
provider advertises it or advertises no methods, and ``client_secret_post``
otherwise. The remaining methods are never selected automatically. Token
refreshes send the secret in the request body with both ``client_secret_basic``
and ``client_secret_post``.

Any other value raises ``AuthConfigurationError``. Earlier releases accepted
unknown values and sent the client secret in the request body, so check the
spelling of this setting before upgrading.

For other backends inheriting from this class, replace ``OIDC`` with the
backend's settings prefix.

Private key
^^^^^^^^^^^

Generate a key pair, register the public key with the provider, and configure
the private key::

    SOCIAL_AUTH_OIDC_TOKEN_ENDPOINT_AUTH_METHOD = 'private_key_jwt'
    SOCIAL_AUTH_OIDC_TOKEN_ENDPOINT_AUTH_PRIVATE_KEY = '<private key in PEM format>'

The private key is never sent to the provider. Load it from a secret store or
the environment instead of committing it. Password-protected keys are not
supported.

Client secret as a JWT
^^^^^^^^^^^^^^^^^^^^^^

``client_secret_jwt`` uses ``SOCIAL_AUTH_OIDC_SECRET`` without sending it::

    SOCIAL_AUTH_OIDC_TOKEN_ENDPOINT_AUTH_METHOD = 'client_secret_jwt'

Use a secret of at least 32 bytes with the default ``HS256`` algorithm.

Optional JWT settings
^^^^^^^^^^^^^^^^^^^^^

These settings apply to ``private_key_jwt`` and ``client_secret_jwt``. Change
them only when the provider requires it.

``SOCIAL_AUTH_OIDC_TOKEN_ENDPOINT_AUTH_KEY_ID``
    Identifies the key, so the provider can choose between several registered
    keys. Not sent by default.

``SOCIAL_AUTH_OIDC_TOKEN_ENDPOINT_AUTH_AUDIENCE``
    Audience of the JWT, as a single string. Defaults to the provider's issuer, which must be a valid HTTPS URL;
    some providers expect the URL of their token endpoint instead.

``SOCIAL_AUTH_OIDC_TOKEN_ENDPOINT_AUTH_SIGNING_ALG``
    Defaults to ``RS256`` for ``private_key_jwt`` and ``HS256`` for
    ``client_secret_jwt``. It must match the type of key: for example, ``ES256``
    requires an elliptic curve key.

``SOCIAL_AUTH_OIDC_CLIENT_ASSERTION_LIFETIME``
    Seconds before the JWT expires, as a positive integer. Defaults to ``300``.

A missing or unusable key raises ``AuthConfigurationError`` naming the setting
to fix.

Public clients
^^^^^^^^^^^^^^

A public client identifies itself without proving its identity, so this method
requires PKCE to protect the authorization code::

    SOCIAL_AUTH_OIDC_TOKEN_ENDPOINT_AUTH_METHOD = 'none'
    SOCIAL_AUTH_OIDC_USE_PKCE = True

Use the string ``'none'``; Python's ``None`` leaves the method unset.

The backend raises ``AuthConfigurationError`` when PKCE is disabled, or when a
client secret or private key is configured. If other backends share a global
``SOCIAL_AUTH_SECRET``, override it for this one::

    SOCIAL_AUTH_OIDC_SECRET = None

Nonce lifetime
--------------

Each login attempt stores a one-use nonce with its creation time and lifetime.
The nonce is also bound to the initiating browser session and OAuth2 state.
An ID token from another login attempt is rejected even if its nonce is still
valid. Logins started before this binding was deployed must be restarted.
The nonce expires after 30 minutes by default. Configure a different positive
integer duration in seconds with::

    SOCIAL_AUTH_OIDC_NONCE_LIFETIME = 1800

For other backends inheriting from this class, replace ``OIDC`` with the backend's
settings prefix. This duration bounds the time from starting authentication to
validating the ID token; it is independent of ``ID_TOKEN_MAX_AGE``, which limits
the age of the ID token itself. An expired nonce rejects the login, so the user
must start again. Successful validation consumes the nonce. Refresh requests
and resumed partial pipelines do not reuse it.

LinkedIn OpenID Connect does not create or send nonces because its backend does
not validate them. Custom subclasses can set the class attribute ``USE_NONCE``
to ``False`` when their protocol-specific validation does not use server-created
nonces; this is not a deployment setting.

Failed and abandoned attempts can leave nonce records behind. Django deployments
should regularly run ``manage.py clearsocial``; see
:doc:`/configuration/django` for cleanup and upgrade guidance.

Requested authentication strength
---------------------------------

``SOCIAL_AUTH_OIDC_ACR_VALUES`` requests one or more space-separated
authentication context values. The validated ID token must contain one of
those values in ``acr``. ``SOCIAL_AUTH_OIDC_MAX_AGE`` requests a maximum age
in seconds, including ``0`` to require a fresh login. The validated ID token
must contain a finite numeric ``auth_time`` no older than the requested limit
at the start of the browser flow. Missing or non-matching response claims
reject login. ``SOCIAL_AUTH_OIDC_JWT_LEEWAY`` defaults to one second and allows
that much clock skew for timestamp checks. Set it to another number of seconds
when the provider clock requires it. Replace ``OIDC`` with the selected
backend's settings prefix where applicable. Values sent through
``AUTH_EXTRA_ARGUMENTS`` for ``max_age`` or ``acr_values`` are subject to the
same signed-claim checks as the settings above.

IdP Setup
---------

To configure your OIDC Identity Provider for use with this backend:

1. Create a new application/client in your IdP with type "Web Application"
2. Set the **Redirect URI** (also called Callback URL) to::

    https://your-domain.com/complete/oidc/

   Replace ``your-domain.com`` with your actual application domain.

3. Configure scopes to include at minimum: ``openid``, ``profile``, ``email``
4. Note the generated **Client ID** and **Client Secret** for use in your Django settings
5. Ensure your IdP exposes the OpenID Connect discovery endpoint at: ``https://your-idp-domain/.well-known/openid-configuration``

.. note::
   For development, you can use ``http://localhost:8000/complete/oidc/`` as the redirect URI.

Authentication Request Parameters
---------------------------------

All this parameters are optional and they might not be supported by the OIDC provider.

Prompt
^^^^^^

This informs the OIDC provider whether the OIDC provider prompts the user for reauthentication and consent. ::

    SOCIAL_AUTH_OIDC_PROMPT = '<prompt> ...'

Defined values are

- ``none``
- ``login``
- ``consent``
- ``select_account``

Username
--------

The OIDC_ backend will check for a ``preferred_username`` key in the values
returned by the server.  If the username is under a different key, this can
be overridden::

    SOCIAL_AUTH_OIDC_USERNAME_KEY = 'nickname'

This setting indicates that the username should be populated by the
``nickname`` claim instead.

First Name
----------

The OIDC_ backend will check for a ``given_name`` key in the values
returned by the server.  If the first name is under a different key, this can
be overridden::

    SOCIAL_AUTH_OIDC_FIRST_NAME_KEY = 'first_name'

This setting indicates that the first name should be populated by the
``first_name`` claim instead.

Last Name
---------

The OIDC_ backend will check for a ``family_name`` key in the values
returned by the server.  If the last name is under a different key, this can
be overridden::

    SOCIAL_AUTH_OIDC_LAST_NAME_KEY = 'last_name'

This setting indicates that the last name should be populated by the
``last_name`` claim instead.

Full Name
---------

The OIDC_ backend will check for a ``name`` key in the values
returned by the server.  If the full name is under a different key, this can
be overridden::

    SOCIAL_AUTH_OIDC_FULLNAME_KEY = 'full_name'

This setting indicates that the full name should be populated by the
``full_name`` claim instead.

Email
-----

The OIDC_ backend will check for a ``email`` key in the values
returned by the server.  If the email is under a different key, this can
be overridden::

    SOCIAL_AUTH_OIDC_EMAIL_KEY = 'mail'

This setting indicates that the email should be populated by the
``mail`` claim instead.

Scopes
------

The default set of scopes requested are "openid", "profile" and "email".
You can request additional claims, for example::

    SOCIAL_AUTH_OIDC_SCOPE = ['groups']

and you can prevent the inclusion of the default scopes using::

    SOCIAL_AUTH_OIDC_IGNORE_DEFAULT_SCOPE = True

.. _OIDC: https://openid.net/connect/

External memberships
--------------------

See :doc:`/groups` for opt-in extraction, group-based login restrictions, and
local group synchronization. No separate extraction pipeline step is needed.
