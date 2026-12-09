SUSE
====

Backend classes
---------------

For Django, choose from these class paths for ``AUTHENTICATION_BACKENDS``.
For other integrations, use the same class paths in the framework-specific
backend setting.

.. list-table::
   :header-rows: 1

   * - Backend name
     - Class path
   * - ``opensuse-oidc``
     - ``social_core.backends.suse.OpenSUSEOpenIdConnect``
   * - ``opensuse``
     - ``social_core.backends.suse.OpenSUSEOpenId``

openSUSE OpenID Connect
-----------------------

Use this backend if you have a confidential OIDC client registered with
SUSEID. The backend expects ID tokens signed with ``ES256`` by default.
Register the exact HTTPS callback URL for your installation.
For a Django installation with the social auth URLs mounted at the root,
the callback is ``https://example.com/complete/opensuse-oidc/``, with your
own domain in place of ``example.com``.

Configure the client credentials and the HTTPS discovery endpoint base in
your application settings::

    SOCIAL_AUTH_OPENSUSE_OIDC_KEY = '<client_id>'
    SOCIAL_AUTH_OPENSUSE_OIDC_SECRET = '<client_secret>'
    SOCIAL_AUTH_OPENSUSE_OIDC_OIDC_ENDPOINT = 'https://id.suse.com/application/o/<application_slug>'

Use your application's discovery URL with
``/.well-known/openid-configuration`` removed. For example, the endpoint
base for openSUSE's Weblate instance is
``https://id.suse.com/application/o/weblate_o_o``. Use the endpoint and
credentials issued for your own application. The discovery document should
advertise the expected HTTPS ``issuer`` for the application. The ID token's
``iss`` claim must match that value exactly, including any trailing slash.

The backend requests ``openid``, ``profile``, and ``email`` by default. See
:doc:`oidc` for shared OpenID Connect settings.

Migrating existing accounts
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The OIDC backend associates accounts using the validated OIDC subject
(``sub``). Existing ``opensuse`` associations use a separate backend
namespace and do not transfer automatically. To keep their existing local
accounts, users should sign in using a method the site already supports.
While still signed in, they can start the SUSEID linking flow from their
account settings. For Django, see :ref:`django-link-social-accounts`.

Legacy openSUSE OpenID
----------------------

The ``opensuse`` backend uses the verified OpenID 2.0 identity URL for
account association. The openSUSE project announced the retirement of
the public OpenID 2.0 service in its `SUSEID migration announcement`_.

Associations created by older social-core releases used ``nickname``
and migrate to the verified identity URL on successful legacy authentication.

.. _SUSEID migration announcement: https://news.opensuse.org/2026/11/30/os-to-get-new-login/
