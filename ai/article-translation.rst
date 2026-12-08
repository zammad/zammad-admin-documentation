Article Translation
===================

Zammad can translate the articles of a ticket for your agents. An agent picks
a target language out of the languages active in your instance and Zammad
translates the article with the configured translation service. Configure the
feature under *AI > Article Translation*, which requires the
``admin.ai_assistance_translation`` permission.

You can translate with your AI provider, with DeepL or with LibreTranslate.
DeepL and LibreTranslate are integrations and are configured under
*System > Integrations*. Exactly one translation service is active at a time,
and all of them share the article settings described below. Zammad stores
every translation it produced, so an unchanged article is not sent to the
translation service again for the same target language.

Activating the Service
----------------------

Turn on the switch next to the page title to activate article translation. The
switch enables the service together with the article translation, including
the settings described below. Turning it off disables article translation for
your agents, while the settings themselves stay as they are. The AI provider,
DeepL and LibreTranslate each have their own switch, and only one of them can
be on. If another service is active, Zammad asks for confirmation before it
switches: the dialog names both services and points out that the configuration
and the logs of the other one are kept, so switching back later needs no new
entries.

AI Provider
-----------

The AI service translates with the AI provider configured under
:doc:`Providers <provider>`. Without a configured provider, a warning at the
top of the page reminds you to set one up first. To send the translation
requests to a different provider connection than the default one, use the
``Provider`` button in the page header. It works like the per-feature routing
of the other AI features, see :ref:`per-feature-provider-config`, and is only
visible to admins with the ``admin.ai_provider`` permission. The
``Legal Information`` button next to it opens a note about the limits of AI
generated content, for example that the results need a human review.

.. _article-translation-settings:

Article Settings
----------------

Below the service configuration, all three pages show the same block with the
settings that apply to every translation service. Zammad keeps them once for
all services instead of per service, so DeepL and LibreTranslate show the very
values you set here, and switching the active service keeps them. Only the
credentials and the switch belong to a single service.

Whole Ticket Translation
^^^^^^^^^^^^^^^^^^^^^^^^

Turn on **Allow translation of all articles at once** to let agents translate a
whole ticket in one step. An agent who may use it turns the whole ticket
translation on in a ticket, and from then on every ticket the agent opens is
translated at once until it is turned off again.

The switch decides whether agents may use the whole ticket translation at all,
the **Available for the following roles** field restricts it on top. Roles you
move to the left may use it, roles that stay on the right may not. Without a
selection, every agent may use it.

Be careful with this setting, because it can result in a large number of
translation calls and additional costs. Individual articles can be translated
by every agent regardless of this setting and the selected roles.

Language Detection
^^^^^^^^^^^^^^^^^^

If the article language detection is turned off in
:ref:`the ticket settings <ticket_articles>`, a warning appears above these
settings. The whole ticket translation skips articles that are already in the
target language or in a language the agent excluded, which needs the detected
language. Without language detection those articles are translated as well.

DeepL and LibreTranslate
------------------------

Pick a dedicated machine translation service if you prefer one over the AI
provider. Both are configured under *System > Integrations* and use the same
article settings block, so you configure them in the same way as described
here.

- :doc:`DeepL </system/integrations/deepl>`
- :doc:`LibreTranslate </system/integrations/libre_translate>`

Feedback
--------

Agents can rate a translation with a thumbs up or a thumbs down and add a
comment to explain a negative rating. The feedback of the AI provider is part
of :doc:`Feedback & Logs <feedback-and-logs>`, together with the requests sent
to the AI provider. DeepL and LibreTranslate have their own feedback report and
recent logs on their integration pages.
