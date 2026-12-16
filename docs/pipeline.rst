Pipeline
========

python-social-auth_ uses an extendible pipeline mechanism where developers can
introduce their functions during the authentication, association and
disconnection flows.

Pipeline Overview
-----------------

The pipeline is a sequence of functions that are executed in order during the
authentication process. Each function receives data from the previous steps and
can pass data to the next steps.

**Key Concepts:**

* **Pipeline functions** are called sequentially in the order they are defined
* **Each function** receives arguments from the authentication process and previous pipeline steps
* **Functions can pass data forward** by returning a dictionary
* **Functions can interrupt the flow** by returning an HTTP response (e.g., redirect)
* **All functions should accept** ``**kwargs`` to handle unexpected arguments gracefully

Understanding Return Values
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pipeline functions can return three types of values, each with different behavior:

1. **Return** ``None`` **or nothing**: The pipeline continues to the next function. This is
   equivalent to returning an empty dict ``{}``.

2. **Return a** ``dict``: The values in the dictionary are merged into the ``kwargs`` for
   all subsequent pipeline functions. This is how you pass data forward in the pipeline.

   Example::

       def my_pipeline_function(backend, user, **kwargs):
           # Calculate something
           custom_value = "some data"
           # Pass it to next functions
           return {'custom_value': custom_value}

3. **Return any other value** (HTTP response, redirect, etc.): The pipeline is interrupted
   and the value is returned directly to the client. This is useful for partial pipelines
   where you need user input.

   Example::

       def my_pipeline_function(backend, user, **kwargs):
           if some_condition:
               # Interrupt pipeline and redirect user
               return redirect('/some-form/')

.. _common-function-parameters:

Common Function Parameters
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The functions will receive a variable set of arguments related to the current
process. Common arguments include:

* ``strategy`` - The current strategy instance (provides access to storage, settings, and request)
* ``backend`` - The current backend instance (the social authentication provider)
* ``user`` - The user instance (``None`` if not yet created or retrieved)
* ``social`` - The ``UserSocialAuth`` instance (``None`` until created)
* ``uid`` - The unique user ID from the provider
* ``response`` - The raw response from the authentication provider
* ``details`` - Processed user details (username, email, etc.)
* ``groups`` - Normalized external memberships, or ``None`` when extraction is disabled; see :doc:`groups`
* ``is_new`` - Boolean indicating if a user was just created
* Any values returned as dicts by previous pipeline functions

Read effective request parameters through ``strategy.request_data()``. The native
framework request is available as ``strategy.request`` when the integration
provides one. Neither is automatically passed as a pipeline ``request`` argument.

**Important:** Always include ``**kwargs`` in your function signature to handle additional
arguments that may be passed from other pipeline functions or future versions::

    def my_custom_pipeline(strategy, backend, user, **kwargs):
        # Your code here
        pass


.. _pipeline-security:

Pipeline security
-----------------

Custom pipeline steps execute with application authority. Preserve protocol
validation, identity selection, policy checks, and association ordering. Keep
``auth_allowed`` before user creation or linking. Request and provider values
retain their provenance when saved in sessions, associations, or partials;
revalidate them before using them for a new security decision. Confirmed resume
parameters are effective request data, not independently trusted identity claims.

Provider email and profile fields do not establish local authorization or
account ownership by themselves. ``associate_by_email`` is disabled by default;
enable it only with an explicit verified-email and account-recovery policy.
Review protected local fields in :doc:`configuration/settings` and partial
ownership and confirmation requirements under :ref:`partial-pipeline`.

The optional ``social_core.pipeline.debug.debug`` step prints the provider
response, details, positional arguments, and pipeline keyword arguments to
standard output. These may include tokens, validation codes, personal data,
and other secrets. Use it only with controlled development data; do not enable
it in production. Custom diagnostics must avoid logging raw authentication data.

Authentication Pipeline
-----------------------

The authentication workflow is handled by a pipeline where custom functions can
be added or default items can be removed to provide custom behavior. The default
pipeline creates user instances and gathers basic data from providers.

Understanding the Default Pipeline
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The pipeline executes in order, with each step depending on data from previous steps.
Here's what happens at each stage:

The default pipeline is composed by::

    (
        # Get the information we can about the user and return it in a simple
        # format to create the user instance later. In some cases the details are
        # already part of the auth response from the provider, but sometimes this
        # could hit a provider API.
        'social_core.pipeline.social_auth.social_details',
        'social_core.pipeline.social_auth.social_names',

        # Get the social uid from whichever service we're authing thru. The uid is
        # the unique identifier of the given user in the provider.
        'social_core.pipeline.social_auth.social_uid',

        # Verifies that the current auth process is valid within the current
        # project, this is where emails and domains whitelists are applied (if
        # defined).
        'social_core.pipeline.social_auth.auth_allowed',

        # Checks if the current social-account is already associated in the site.
        'social_core.pipeline.social_auth.social_user',

        # Make up a username for this person, appends a random string at the end if
        # there's any collision.
        'social_core.pipeline.user.get_username',

        # Send a validation email to the user to verify its email address.
        # Disabled by default.
        # 'social_core.pipeline.mail.mail_validation',

        # Associates the current social details with another user account with
        # a similar email address. Disabled by default.
        # 'social_core.pipeline.social_auth.associate_by_email',

        # Create a user account if we haven't found one yet.
        'social_core.pipeline.user.create_user',

        # Create the record that associates the social account with the user.
        'social_core.pipeline.social_auth.associate_user',

        # Populate the extra_data field in the social record with the values
        # specified by settings (and the default ones like access_token, etc).
        'social_core.pipeline.social_auth.load_extra_data',

        # Update the user record with any changed info from the auth service.
        'social_core.pipeline.user.user_details',
    )

.. _name-normalization:

Name normalization
~~~~~~~~~~~~~~~~~~

The default pipeline runs ``social_core.pipeline.social_auth.social_names``
after ``social_details``. Backends return the names supplied by the provider;
``social_names`` fills missing representations in ``details`` before user
creation, extra-data storage, and user updates.

When both ``first_name`` and ``last_name`` are empty, a nonempty ``fullname`` is
split at the first space. For example, ``Mary Jane Watson`` becomes ``Mary`` and
``Jane Watson``. A single name becomes ``first_name``; an unavailable
``last_name`` remains unavailable. If either component is nonempty, it is
preserved and the other component is not inferred.

A missing ``fullname`` is generated from either or both components. When
``first_name`` already appears as a complete name component or sequence of
components in ``last_name`` (matched case-sensitively at whitespace boundaries),
the full name uses ``last_name`` alone. For example, ``Jane`` and ``Jane Watson``
produce ``Jane Watson``, while ``Ann`` and ``Anniston`` produce ``Ann Anniston``. Otherwise, the components are joined with a
space. Surrounding whitespace is removed. Supplied nonempty names take
precedence, even when the representations differ. Omitted, ``None``, and blank
fields can be filled when a nonempty value can be derived. When derivation
produces no value, omitted fields stay omitted and ``None`` stays ``None``.
Explicitly supplied blank strings remain blank after trimming. This also
applies when a conversion direction is disabled.

The ``user_details`` step skips omitted and ``None`` fields, preserving the
existing user values. Empty strings are valid updates and can clear existing
fields. Backends therefore return ``None`` or omit names that the provider
does not supply, rather than inventing empty strings. For example, a supplied
``first_name`` with ``last_name=None`` can generate a full name without clearing
the existing surname. Explicitly blank components can still be filled from a
nonempty full name.

Set ``SOCIAL_AUTH_FIRSTLAST_FROM_FULL`` or ``SOCIAL_AUTH_FULL_FROM_FIRSTLAST``
to ``False`` to disable one direction. Both default to ``True`` and support
backend-specific overrides, such as
``SOCIAL_AUTH_SAML_FIRSTLAST_FROM_FULL = False``. These settings are read only
by ``social_names``.

.. important::

    Existing custom pipelines must add
    ``social_core.pipeline.social_auth.social_names`` after ``social_details``
    to retain automatic name conversion. Built-in backends no longer perform
    this conversion in ``get_user_details()``. Remove or replace ``social_names``
    to customize normalization, including in backend-specific pipelines.

``BaseAuth.get_user_names()`` is deprecated and emits ``DeprecationWarning``.
Third-party backends should return provider-supplied names and let the pipeline
normalize them. The compatibility helper still converts names before the
pipeline, so the pipeline settings cannot undo conversion performed by callers
of that helper.

**What Data is Available When?**

Understanding which data is available at each stage is crucial for placing your
custom functions correctly:

* **After** ``social_details``: ``details`` dict is populated with user info
* **After** ``social_names``: missing name representations are populated
* **After** ``social_uid``: ``uid`` contains the provider's user ID
* **After** ``social_user``: ``social`` may contain the UserSocialAuth instance (if user was previously authenticated)
* **After** ``get_username``: ``username`` is available
* **After** ``create_user``: ``user`` contains the User instance (new or existing)
* **After** ``associate_user``: ``social`` contains the UserSocialAuth instance
* **After** ``load_extra_data``: ``social.extra_data`` contains access tokens and additional provider data

Customizing the Pipeline
~~~~~~~~~~~~~~~~~~~~~~~~~

You can override the default pipeline by defining the setting ``SOCIAL_AUTH_PIPELINE``.

**Example 1: Preventing New User Creation**

A pipeline that won't create users, just accepts already registered ones would look like this::

    SOCIAL_AUTH_PIPELINE = (
        'social_core.pipeline.social_auth.social_details',
        'social_core.pipeline.social_auth.social_names',
        'social_core.pipeline.social_auth.social_uid',
        'social_core.pipeline.social_auth.auth_allowed',
        'social_core.pipeline.social_auth.social_user',
        'social_core.pipeline.social_auth.associate_user',
        'social_core.pipeline.social_auth.load_extra_data',
        'social_core.pipeline.user.user_details',
    )

.. note::

   This example removes ``get_username`` and ``create_user`` steps, so only
   users who have previously authenticated can log in.

**Example 2: Custom User Loading**

When authentication is purely external, you need a custom pipeline function that
populates the ``user`` key. This function should load or identify the user before
the ``social_user`` step::

    SOCIAL_AUTH_PIPELINE = (
        'social_core.pipeline.social_auth.social_details',
        'social_core.pipeline.social_auth.social_names',
        'social_core.pipeline.social_auth.social_uid',
        'social_core.pipeline.social_auth.auth_allowed',
        'myapp.pipeline.load_user',  # Custom function to load the user
        'social_core.pipeline.social_auth.social_user',
        'social_core.pipeline.social_auth.associate_user',
        'social_core.pipeline.social_auth.load_extra_data',
        'social_core.pipeline.user.user_details',
    )

Your ``load_user`` function might look like::

    def load_user(strategy, backend, uid, user=None, **kwargs):
        if user:
            return {'user': user}
        # Load user from your custom authentication system
        user = MyUserModel.get_by_external_id(uid)
        return {'user': user}

Per-Backend Pipelines
~~~~~~~~~~~~~~~~~~~~~

It is also possible to define pipelines on a per backend basis by defining a setting
such as ``SOCIAL_AUTH_TWITTER_PIPELINE``. Backend-specific pipelines will override
the default and ``SOCIAL_AUTH_PIPELINE`` settings.


.. _disconnection-pipeline:

Disconnection Pipeline
----------------------

Like the authentication pipeline, it's possible to define a disconnection
pipeline if needed.

For example, this can be useful on sites where a user that disconnects all the
related social account is required to fill a password to ensure the
authentication process in the future. This can be accomplished by overriding
the default disconnection pipeline and setup a function that checks if the user
has a password, in case it doesn't a redirect to a fill-your-password form can
be returned and later continue the disconnection process, take into account
that disconnection ensures the POST method by default, a simple method to
ensure this, is to make your form POST to ``/disconnect/`` and set the needed
password in your pipeline function. Check *Partial Pipeline* below.

In order to override the disconnection pipeline, just define the setting::

    SOCIAL_AUTH_DISCONNECT_PIPELINE = (
        # Verifies that the user has a usable password or another association
        # whose provider is present in AUTHENTICATION_BACKENDS and is not
        # association-only.
        'social_core.pipeline.disconnect.allowed_to_disconnect',

        # Collects the social associations to disconnect.
        'social_core.pipeline.disconnect.get_entries',

        # Revoke any access_token when possible.
        'social_core.pipeline.disconnect.revoke_tokens',

        # Removes the social associations.
        'social_core.pipeline.disconnect.disconnect',
    )

Backend specific disconnection pipelines can also be defined with a setting such as
``SOCIAL_AUTH_TWITTER_DISCONNECT_PIPELINE``.


.. _partial-pipeline:

Partial Pipeline
----------------

The partial pipeline feature allows you to pause the authentication process to
request additional information from the user, then resume where you left off.

How Partial Pipelines Work
~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. **Pause the pipeline**: Use the ``@partial`` decorator on your function
2. **Return an HTTP response**: Redirect the user to a form or page
3. **User completes the action**: User fills out a form and submits it
4. **Resume the pipeline**: User is redirected back to ``/complete/<backend>/`` from
   the same browser session and the pipeline resumes from the same function

Basic Example
~~~~~~~~~~~~~

Here's a simple example of collecting additional user information::

    from social_core.pipeline.partial import partial

    @partial
    def require_email(strategy, backend, details, user=None, **kwargs):
        if user and user.email:
            # User already has email, continue
            return

        # Check if email was submitted in this request
        email = strategy.request_data().get('email')
        if email:
            # Email was provided, pass it forward
            return {'details': {'email': email}}

        # No email yet - interrupt pipeline and show form
        return strategy.render_html('email_form.html')

In your template, the form should POST to ``/complete/<backend>/``.

In Django, a session-held partial step that submits request parameters must
use a CSRF-protected POST. A GET with step input returns to the paused step
without applying that input. Provider callbacks and confirmation links retain
their protocol-specific handling.

**Django example**::

    <form method="post" action="{% url 'social:complete' backend %}">
        {% csrf_token %}
        <input type="email" name="email" required>
        <button type="submit">Continue</button>
    </form>

How Partial Data is Stored
~~~~~~~~~~~~~~~~~~~~~~~~~~~

``@partial`` stores the pipeline state in a database table named
``social_auth_partial`` and stores the current partial token in the browser
session. By default, the stored pipeline can resume only from the browser
session that created it. This prevents a ``partial_token`` copied into another
browser from acting as a bearer login credential.

The partial token is passed via the ``partial_token`` parameter (by default).
The library automatically picks this value from the request, but it resumes the
process only when the token belongs to the current session.

Every saved partial also holds the parameters of the request that paused the
pipeline. If that request carried a password, for example a sign-up form that
pauses for email validation, the password is saved with the partial.
The library does not encrypt it; see :doc:`security`.

The resumed partial is removed when the pipeline finishes or pauses again; if it
pauses again, the pipeline saves a new partial for the next resume. If a step
raises during the resume, or the flow is abandoned, the partial stays in
storage until it is resumed again or expired partials are cleaned up; see
:ref:`authentication-storage-cleanup`.

Accessing Partial Data
~~~~~~~~~~~~~~~~~~~~~~~

Pipeline functions receive a ``current_partial`` instance containing:

* ``current_partial.token`` - The unique token for this partial process
* ``current_partial.backend`` - The backend name
* ``current_partial.pipeline_type`` - ``authentication`` or ``disconnect``;
  the saved step can resume only in the matching pipeline
* Other saved data from the pipeline

Example of using the partial token in a redirect::

    from urllib.parse import urlencode

    @partial
    def my_partial_function(strategy, backend, current_partial=None, **kwargs):
        # Check if user needs to provide additional information
        if not kwargs.get('phone_number'):
            # Include partial_token in the URL
            params = urlencode({'partial_token': current_partial.token})
            url = f'/my-form/?{params}'
            return redirect(url)

Configuration
~~~~~~~~~~~~~

To override the default parameter name::

    SOCIAL_AUTH_PARTIAL_PIPELINE_TOKEN_NAME = 'my_token_name'

External resume links
~~~~~~~~~~~~~~~~~~~~~

Some partial flows intentionally send the partial token out of band, for
example by e-mail or SMS. Use ``partial_step`` with ``allow_external_resume``
only for those flows::

    from social_core.pipeline.partial import partial_step

    @partial_step(save_to_session=True, allow_external_resume=True)
    def my_external_validation(strategy, backend, current_partial=None, **kwargs):
        ...

Externally resumed partials do not resume immediately when a request supplies
the partial token, even in the browser session that created the partial. The
first request stores pending resume state in the current browser session and
asks the Strategy to render a local confirmation response. A later confirmation
request from the same browser resumes the pipeline and replays the original
link request data through ``strategy.request_data()``.

An authenticated user can confirm only a flow that was initiated for that same
local user. A flow initiated anonymously must be confirmed while anonymous;
opening or submitting its confirmation while signed in is rejected because it
cannot be distinguished from an attempt to attach somebody else's provider
identity to the signed-in account. External resume never replaces the user
stored in the partial pipeline with the user from the confirming request.
The same ownership rule applies when a partial token is already in the browser
session: signing in by another method does not turn an anonymous flow into an
account link. Start a new linking flow after signing in.
For Django sites with UUID user IDs, this ownership binding requires
``social-auth-core`` 7.1.0 or later and a compatible
``social-auth-app-django`` release.

The confirmation request must include the parameter configured by
``SOCIAL_AUTH_PARTIAL_PIPELINE_EXTERNAL_RESUME_CONFIRMATION_PARAMETER``. The
default parameter name is ``partial_pipeline_confirm``. A hidden field such as
``partial_pipeline_confirm=1`` is enough for core to select the pending external
resume; your Strategy should still verify any local confirmation state it
created, such as a nonce stored in the browser session.

If your pipeline step needs the original link parameters after confirmation,
read them like this::

    data = strategy.request_data()

Confirmation state is checked against the current framework request before
replay is activated. Effective data combines the saved link parameters with
the confirmation request's parameters, with current values taking precedence
when a key appears in both. Ordinary session-owned partial resumes use current
request parameters, so newly submitted form values remain available.

For Django, ``social-auth-app-django`` provides the default confirmation page.
Override the ``social_django/partial_pipeline_external_resume.html`` template to
customize it. The confirmation form must require an explicit user action and
must not send ``partial_token`` or validation codes again. Custom templates must
still include the confirmation parameter described above. They must also include
the nonce field from the template context, using ``confirmation_nonce_parameter``
as the field name and ``confirmation_nonce`` as the value. The default nonce
field name is ``partial_pipeline_confirm_nonce``.

Other integrations should implement both Strategy hooks:
``partial_pipeline_external_resume_confirmation()`` to render the local
confirmation response and ``partial_pipeline_external_resume_confirmed()`` to
verify the follow-up request.

Check the `example applications`_ for more detailed usage examples.


Email validation
----------------

There's a pipeline to validate email addresses, but it relies a lot on your
project.

The pipeline is at ``social_core.pipeline.mail.mail_validation`` and it's a partial
pipeline, it will return a redirect to the URL defined by the
`EMAIL_VALIDATION_URL` setting. For Django you can use a view name as the value
for this setting. You can use this redirect to tell the users that an email
validation was sent to them. If you want to mention the email address you can
get it from the session under the key ``email_validation_address``.

In order to send the validation python-social-auth_ needs a function that will
take care of it, this function is defined by the developer with the setting
``SOCIAL_AUTH_EMAIL_VALIDATION_FUNCTION``. It should be an import path. This
function should take four arguments ``strategy``, ``backend``, ``code`` and
``partial_token``.

``partial_token`` is the same token used on other partials functions
that can be used to restart a halted flow.

The built-in mail validation step is an externally resumable partial. Opening
the validation link will first show the local confirmation response provided by
the active Strategy. After confirmation, the pipeline receives the original
``verification_code`` and ``partial_token`` through ``strategy.request_data()``.
The code is accepted only while resuming that partial. A callback containing
an email address and verification code without its partial cannot validate the
address; the user must start a new flow and follow its complete link.

``code`` is a model instance used to validate the email address, it
contains four fields:

``code = '...'``
    Holds an ``uuid.uuid4()`` value and it's the code used to identify the
    validation process.

``email = '...'``
    Email address trying to be validate.

``verified = True / False``
    Flag marking if the email was verified or not.

``timestamp``
    Creation time used to enforce the code's lifetime.

Email validation codes are single-use and expire after seven days by default.
Each new code is bound to the partial pipeline that issued it. A code from
another partial, even for the same address, is rejected without consuming it.
Validation links issued before this binding was stored must be restarted.
Set their lifetime in seconds with::

    SOCIAL_AUTH_EMAIL_VALIDATION_EXPIRED_THRESHOLD = 604800

Set this to ``None`` or ``0`` to disable expiry. Codes are expired once their
creation time plus this lifetime is reached. Undated codes are rejected when
expiry is enabled, and existing codes older than the configured lifetime can no
longer be used. See :doc:`storage` for timestamp persistence requirements.

Expiry is checked when the code is validated, independently of scheduled
database cleanup. Every partial pipeline also expires when resumed, through
the shared strategy. Its default lifetime is seven days, independent of the
email validation lifetime. Set
``SOCIAL_AUTH_PARTIAL_PIPELINE_EXPIRED_THRESHOLD`` to a number of seconds to
choose a different limit. Setting it to ``None`` or ``0`` explicitly disables
partial expiry and leaves old provider assertions resumable indefinitely.
This limit applies to every suspended pipeline step, including custom steps.
Backend-prefixed settings use the backend saved with the partial, including
when the strategy resumes it without a request.
With expiry enabled, existing partials older than the limit or without a
trustworthy creation timestamp cannot resume after upgrading. Users must
restart those authentication flows. Partials saved before initiator binding was added must
also restart, even if their Django creation timestamp is valid. Django's
``clearsocial`` command removes partials using this expiry policy. Disabling
partial expiry also disables this cleanup; ``--age`` applies only to verification
codes and authentication nonces.
When an older Django partial halts again after resuming, its original database
creation time remains the basis for the expiry limit.

The shared strategy resolves expiry settings using the backend name saved in
the partial. Custom storage must persist the original creation timestamp and
provide ``is_expired()``; a partial without that method is refused when expiry
is enabled. Storage must also preserve the initiating user binding; partials
saved without it must restart even when their timestamp is valid. See
:doc:`storage` for this storage contract.

You should use the code in this instance to build the link for email
validation which should go to
``/complete/email?verification_code=<code here>&partial_token=<token here>``.
If you are using Django, you can do it with::

    from django.core.urlresolvers import reverse
    url = strategy.build_absolute_uri(
        reverse('social:complete', args=(strategy.backend_name,))
    ) + '?verification_code=' + code.code + '&partial_token=' + partial_token


On Flask::

    from flask import url_for
    url = url_for('social.complete', backend=strategy.backend_name,
                  _external=True) + '?verification_code=' + code.code + '&partial_token=' + partial_token

For Django, resume email validation through ``social:complete`` so the normal
pipeline completion selects the login backend. If you implement a separate
account activation view that calls ``django.contrib.auth.login()`` directly,
follow :ref:`django-custom-login` when multiple backends are configured.

This pipeline can be used globally with any backend if this setting is defined::

    SOCIAL_AUTH_FORCE_EMAIL_VALIDATION = True

Or individually by defining the setting per backend basis like
``SOCIAL_AUTH_TWITTER_FORCE_EMAIL_VALIDATION = True``.


Extending the Pipeline
======================

The pipeline system is designed for extensibility. You can add custom functions to:

* Modify authentication data
* Create or update related model instances
* Request additional user information
* Implement custom authorization logic
* Integrate with external systems

Steps to Add a Custom Pipeline Function
----------------------------------------

1. **Write your function** with the appropriate signature
2. **Place it in an importable location** in your project
3. **Add it to the pipeline** in your settings at the appropriate position

.. important::

   Function placement matters! The order determines what data is available.
   For example, placing your function after ``create_user`` ensures you receive a ``user``
   instance rather than ``None``.

Writing Custom Pipeline Functions
----------------------------------

Function Signature
~~~~~~~~~~~~~~~~~~

Your function should accept the common parameters and ``**kwargs``::

    def my_pipeline_function(strategy, backend, user=None, **kwargs):
        # Your code here
        pass

.. tip::

   Always include ``**kwargs`` to handle additional parameters from other
   pipeline functions or future versions.

See :ref:`common-function-parameters` for details on the parameters available to pipeline functions.

.. _django-profile-pipeline:

Practical Example: Saving User Profile Data
--------------------------------------------

This Django example creates a ``Profile`` instance to store additional user
information from Facebook. See :ref:`django-user-models` for when to use a
profile instead of changing your authentication user model.

Define the relationship and fields in ``accounts/models.py``, then create and
apply migrations for your app::

    from django.conf import settings
    from django.db import models

    class Profile(models.Model):
        user = models.OneToOneField(
            settings.AUTH_USER_MODEL,
            on_delete=models.CASCADE,
            related_name='profile',
        )
        gender = models.CharField(max_length=100, blank=True)
        link = models.URLField(blank=True)
        timezone = models.FloatField(null=True, blank=True)

**Understanding the Facebook Response**

The following response is illustrative. Fields available from Facebook depend
on the API version, permissions, and information returned for the user; do not
assume every field below is available::

    {
        'username': 'foobar',
        'access_token': 'CAAD...',
        'first_name': 'Foo',
        'last_name': 'Bar',
        'verified': True,
        'name': 'Foo Bar',
        'locale': 'en_US',
        'gender': 'male',
        'expires': '5183999',
        'email': 'foo@bar.com',
        'updated_time': '2014-01-14T15:58:35+0000',
        'link': 'https://www.facebook.com/foobar',
        'timezone': -3,
        'id': '100000126636010',
    }

Let's say we are interested in storing the user profile link, the gender and
the timezone in our ``Profile`` model::

    from accounts.models import Profile

    def save_profile(backend, user, response, *args, **kwargs):
        if backend.name == 'facebook':
            profile, created = Profile.objects.get_or_create(user=user)
            profile.gender = response.get('gender') or ''
            profile.link = response.get('link') or ''
            profile.timezone = response.get('timezone')
            profile.save()

Now all that's needed is to tell ``python-social-auth`` to use our function in
the pipeline. Since the function uses user instance, we need to put it after
``social_core.pipeline.user.create_user``::

    SOCIAL_AUTH_PIPELINE = (
        'social_core.pipeline.social_auth.social_details',
        'social_core.pipeline.social_auth.social_names',
        'social_core.pipeline.social_auth.social_uid',
        'social_core.pipeline.social_auth.auth_allowed',
        'social_core.pipeline.social_auth.social_user',
        'social_core.pipeline.user.get_username',
        'social_core.pipeline.user.create_user',
        'path.to.save_profile',  # <--- set the path to the function
        'social_core.pipeline.social_auth.associate_user',
        'social_core.pipeline.social_auth.load_extra_data',
        'social_core.pipeline.user.user_details',
    )

**Passing Data Forward**

The function above returns ``None``, which is fine if subsequent functions don't need
the profile. To make the ``profile`` available to later pipeline functions, return a dict::

    from accounts.models import Profile

    def save_profile(backend, user, response, *args, **kwargs):
        if backend.name == 'facebook':
            profile, created = Profile.objects.get_or_create(user=user)
            profile.gender = response.get('gender') or ''
            profile.link = response.get('link') or ''
            profile.timezone = response.get('timezone')
            profile.save()
            return {'profile': profile}  # Make profile available to next functions

Common Patterns and Tips
------------------------

**Conditional Execution**

Check the backend name to run logic for specific providers::

    def my_function(backend, **kwargs):
        if backend.name == 'google-oauth2':
            # Google-specific logic
            pass
        elif backend.name == 'facebook':
            # Facebook-specific logic
            pass

**Accessing Settings**

Use the strategy to access settings::

    def my_function(strategy, **kwargs):
        custom_setting = strategy.setting('MY_CUSTOM_SETTING')

**Making API Calls**

Use the access token from ``response`` to call provider APIs::

    def fetch_additional_data(backend, response, **kwargs):
        access_token = response.get('access_token')
        # Make API call using the token
        import requests
        api_response = requests.get(
            'https://provider-api.com/endpoint',
            headers={'Authorization': f'Bearer {access_token}'}
        )
        return {'additional_data': api_response.json()}

**Debugging**

Log pipeline execution to understand the flow::

    import logging
    logger = logging.getLogger(__name__)

    def my_function(user, **kwargs):
        logger.debug(f'Pipeline function called for user: {user}')
        logger.debug(f'Available kwargs: {kwargs.keys()}')
        # Your logic here

.. _python-social-auth: https://github.com/python-social-auth
.. _example applications: https://github.com/python-social-auth/social-examples


Identifier migration parameters
-------------------------------

``social_uid`` supplies the current ``uid`` and ``id_key``, plus
``legacy_identifiers`` containing previous ``(id_key, uid)`` pairs.
``legacy_uids`` remains available as an unkeyed compatibility parameter; new
custom pipelines should pass keyed pairs. Persisted partial pipelines may
restore pairs as lists, which are accepted.

``social_user`` performs indexed candidate lookup and applies the evidence
policy before account creation. Missing or conflicting proof raises
``AuthAssociationError`` with code ``identifier_migration_conflict`` unless
missing proof is explicitly permitted for that transition. The association
retry path passes the same identifiers and applies the same checks.
See :doc:`configuration/identifier-migration`.
