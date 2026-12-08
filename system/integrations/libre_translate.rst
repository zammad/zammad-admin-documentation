LibreTranslate
==============

LibreTranslate is a machine translation service that you can run yourself or
use as a hosted service. Zammad uses it to translate the articles of a ticket.
The integration is configured under
*System > Integrations > LibreTranslate* and requires the
``admin.integration`` permission. Activate it with the switch next to the page
title. Only one translation service is active at a time, and the switch asks
for confirmation while another one is on.

Provider Settings
-----------------

URL
   The address of your LibreTranslate instance, for example
   ``https://libretranslate.com``.

API key
   The key your instance asks for. Leave the field empty for an instance that
   requires no authentication.

Press ``Save`` to store the configuration. Zammad fetches the language list of
the instance and translates a short text to test the settings. An instance that
cannot be reached or a key it refuses is reported, and the configuration is not
stored. Zammad offers only the target languages the instance serves, so
articles cannot be translated into every language that is active in your
instance. Below the credentials, the tab holds the article settings that all
translation services share, see
:ref:`Article Settings <article-translation-settings>`.

Recent Logs
-----------

The **Recent Logs** tab lists the latest requests to LibreTranslate. Click a
row to see the URL, the method, the status and the request and response
payload. This helps when a translation fails or the instance rejects a request.

Feedback
--------

Agents can rate translations of this service as well. The **Feedback** tab
downloads the feedback agents left on translations of this service and is only
visible to admins who additionally hold the ``admin.ai_feedback_logs``
permission.
