DeepL
=====

DeepL is a machine translation service that Zammad can use to translate the
articles of a ticket. The integration is configured under
*System > Integrations > DeepL* and requires the ``admin.integration``
permission. Activate it with the switch next to the page title. Only one
translation service is active at a time, and the switch asks for confirmation
while another one is on.

Provider Settings
-----------------

API plan
   The plan of your DeepL account. **Developer API (api-free.deepl.com)**
   belongs to the free plan, **Growth/Enterprise API (api.deepl.com)** to a
   paid one. The plan decides which DeepL host Zammad sends your key to.

API key
   The authentication key of your DeepL account.

Press ``Save`` to store the configuration. Zammad tests the credentials with a
short translation request right away. A key DeepL refuses or a host it cannot
reach is reported, and the configuration is not stored. Zammad offers only the
target languages DeepL supports, so articles cannot be translated into every
language that is active in your instance. Below the credentials, the tab holds
the article settings that all translation services share, see
:ref:`Article Settings <article-translation-settings>`.

Recent Logs
-----------

The **Recent Logs** tab lists the latest requests to DeepL. Click a row to see
the URL, the method, the status and the request and response payload. This
helps when a translation fails or DeepL rejects a request.

Feedback
--------

Agents can rate translations of this service as well. The **Feedback** tab
downloads the feedback agents left on translations of this service and is only
visible to admins who additionally hold the ``admin.ai_feedback_logs``
permission.
