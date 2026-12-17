Ticket
======

To configure general ticket settings under *Settings > Ticket*, the permission
``admin.ticket`` is required.

Base
----

Ticket Hook
   The identifier for a ticket, e.g. Ticket#, Call#, MyTicket#.

   Default: ``Ticket#``

   If you change the ticket hook on a system with production data, you have to
   :docs:`rebuild the Elasticsearch index </install/elasticsearch.html#es-rebuild-searchindex>`.

Ticket Hook Position
   With this setting, you can decide if the ticket hook/number should be
   included in the title and on which side it is inserted.

   Right
      This setting will add the ticket reference on the right site of the
      subject.

      Example: ``Some Subject [Ticket#12345]``

   Left
      This setting will add the ticket reference on the left site of the
      subject.

      Example: ``[Ticket#12345] Some Subject``

   None
      This will completely remove ticket references from the subject.

   .. warning::

      Please ensure to take a look at your channel settings when using
      email-based channels to ensure you have at least one reference
      that helps Zammad to assign follow-ups correctly.

      Disabling this and not setting up any further follow up detection will
      lead to unexpected results!

   Default: ``right``

Ticket Last Contact Behaviour
   This setting changes the way Zammad updates the ``Last Contact`` value of a
   ticket. This is fairly important for overviews and what you expect upon
   ticket updates of a customer.

   Use the start time of the last customer thread (which may consist of multiple articles).
      If this option is chosen, Zammad will update the last updated value just
      once if a customer replies. After that, Zammad will wait for an agent to
      react.

      This comes in handy if you want to work tickets in the order of their
      first update. This will not change ticket orders if customers decide to
      "bump" the ticket affected.

   Use the time of the very last customer article.
      When setting this option, Zammad will always update the last updated
      value. This means that if ordering by ``Last Update``, ticket orders will
      change if customers "bump" the ticket.

   .. list-table::

      * - .. image:: /images/settings/Zammad_Helpdesk_-_Open.jpg
        - .. image:: /images/settings/Trigger-last-contact.jpg

      * - Last contact value used on :doc:`/manage/overviews`
        - Last contact value used on :doc:`/manage/trigger`

   Default: ``Use the start time of the last customer thread (which may consist of multiple articles).``

Ticket Organization Reassignment
   This setting changes the way Zammad updates the organization field of the
   tickets whenever the primary organization of a user is changed.

   Update the most recent tickets.
      If this option is chosen, Zammad will update the 100 most recent tickets
      where the user is the ticket customer. The ticket organization field will
      be automatically set to the new primary organization of the user.

   Do not update any tickets.
      When choosing this option, Zammad will not update any tickets when the
      user's primary organization is changed.

      .. warning:: **Use with care!**

         Using this option may lead to inconsistencies in the system as the
         ticket organization may become decoupled from the ticket customer.
         However, you may use this option if you wish to keep the
         :ref:`ticket sharing <organization-details-reference>` of the old
         organization of the customer. Which of its members actually see the
         ticket depends on the sharing mode of that organization.

   Default: ``Update the most recent tickets.``

Number
------

Ticket Number Format
   This setting defines the way Zammad's ticket number will look.
   Changing this setting in production will cause follow up detection to fail.

   Increment (SystemID.Counter)
      The increment value contains the SystemID (automatically generated during
      installation) and a increment which counts up with every new Ticket.
      The increment will automatically get another digit if needed.

      Examples: ``1010138``, ``1010139``

   Date (Year.Month.Day.SystemID.Counter)
      This version of the ticket number is fairly long. However, because it
      contains the date of ticket creation, it also allows you to see when the
      ticket has been created. You may feel familiar with this number format if
      you've worked with OTRS already.

      Examples: ``201206231010138``, ``201206231010139``

   Default: ``Increment (SystemID.Counter)``

OPTIONS
   The below options allow you to further customize your ticket number.
   The availability of options differ depending of the chosen ticket number
   format above.

   Checksum
      If set to yes, we'll built a checksum to further "unique" the ticket
      number of your system. If you're dealing with many other ticket systems
      this might help to prevent false positive follow up detection on tickets.

      This will also add another digit to the ticket number.

      Default: ``no``

   Min. size of Number
      This setting defines the minimum length of your ticket number. If your
      counter is not yet high enough, Zammad will fill the number with zeros
      to ensure the wanted length.

      Please note that the minimum length is ``3`` (SystemID + at least one
      digit if below 10). Also, if the length is no longer long enough, the
      number will automatically get one digit longer. Ticket-Numbers
      **do not overflow**, thus it's save to keep it at 5 or set it lower if
      wanted.

      This option is only available if ticket number format is set to
      ``Increment``!

      Default: ``5``

.. _auto_assignment:

Auto-Assignment
---------------

In a larger Zammad environment, it happens that several agents open the same
ticket at the same time. Although collision detection is then effective, the
efficiency of processing can be increased by means of the automatic assignment
of tickets when a ticket is opened.

The auto assignment only works if the ticket has no owner yet. By
default, the agent can always reset the ticket owner to ``-`` if needed.

If you want to use this function for only specific tickets, you can configure
the conditions accordingly to meet your requirement.
By default, the condition affects all tickets with the state ``open``.

.. include:: /misc/object-conditions/conditioning-depth-hint.include.rst

If you need to exclude users (e.g. a team leader), you can search and select
the desired agents in the **Excepted Users** list. The search function in this
area is only effective if you have too many agents to display at once to help
you with the configuration.

Notifications
-------------

Default Notifications
   This setting allows you to configure the default ticket notifications that
   will be applied to all new agent users (incl. users who were just assigned
   agent role). Simply change the notification matrix to desired state and click
   on ``Save``.

   In case an agent already exists, their ticket notification preferences will
   be preserved. Optionally, you can also ``Apply current defaults to all
   agents``.

   .. warning::

      - **Potential time-consuming action:**
        Applying default ticket notifications to all agent users may take some
        time to complete, be patient! The exact time will depend on the size of
        your system and the number of agents.
      - **Active agents only!**
        When current default ticket notifications are applied, only active agent
        users are considered. In case an agent is re-activated *after* this
        action, they will still have the old notification configuration.

   In case you want to go back to the initial state of ticket notifications,
   just use the ``Reset to default`` button.

Push notifications on the mobile devices of your agents follow the same
notification settings and can't be configured separately. Zammad does not send
push notifications to a mobile device while the agent is working in the desktop
view. Agents turn them on for each device in the mobile view, see the
:user-docs:`mobile view documentation </extras/mobile-view.html>`.

.. _duplicate_detection:

Duplicate Detection
-------------------

Detect Duplicate Ticket Creation
   This setting turns on the duplicate ticket detection mechanism during ticket
   creation. If similar tickets are found in the system, a suitable warning will
   be shown to the user trying to create a ticket.

   .. figure:: /images/settings/ticket/ticket-duplicate-detection-warning.png
      :align: center

      A Sample Duplicate Ticket Warning

   You can choose which ticket attributes will be matched by selecting them in
   **Attributes to compare** field. Only if the ticket attribute value provided
   by the user in the ticket create form is *equal* with the attribute in an
   existing ticket, the warning will be shown.

   **Warning title** and **Warning message** are configurable as well.

   You can limit the detection only to certain user roles. By default, only
   agents will see the warning.

   If you don't want to show the matched tickets as part of the warning, you can
   set **Show matching ticket(s) in the warning** setting to *no*.

   By default, **Permission level for looking up ticket** is set to *User*,
   which  means user permissions will be honored during search. The user will see
   the warning only if tickets they have access to are matched. Alternatively,
   you can set this setting to *System*, in which case the search will happen
   within *all* tickets in the system, regardless of user permissions.

   .. warning:: **🦺 Safety first!**

      Even if the permission level is set to *System*, the user will not be
      shown the tickets they don't have access to in the warning, even if they
      match.

      However, just the confirmation about the existence of the tickets in the
      system may be considered an unwanted information disclosure. Use this
      option carefully!

   Finally, you can configure between matching within **All tickets** or **Open
   tickets** only by setting **Match tickets in following states**. Depending on
   the current ticket state, a ticket may or not be matched.

.. _ticket_articles:

Articles
--------

The **Articles** tab, the last one in *Settings > Ticket*, holds the composer
settings and the article language detection. They apply to all tickets and all
users. The cogwheel button in the ticket detail view opens the same settings
and is only shown to users with the ``admin.ticket`` permission.

Note - default visibility
   This setting decides the default visibility of note articles. This affects
   only notes, the article type Zammad offers by default for a new article.
   The visibility of phone or email articles is not affected.

   Default: ``internal``

Article - visibility confirmation dialog
   This setting allows administrators to enforce a confirmation dialog for
   agents when they try to change the article visibility from internal to
   public.

   This setting affects all article types in the UI, whether the article
   already exists or is still a draft.

   Default: ``no``

Article - language detection service
   Zammad offers a built-in language detection for articles. By default, it is
   turned off. Turn it on by selecting a backend service and confirm by
   clicking ``Submit``. Currently, `Compact Language Detection
   <https://github.com/jtoy/cld>`_ is the only available backend service.
   After enabling it, Zammad tries to detect the language of each **new**
   article. The language is not detected for existing articles. The detail
   view of an article shows the detected language. Clicking the article shows
   additional details:

   .. figure:: /images/settings/ticket/article-detail-language-detection.png
      :alt: Screenshot showing detected language in article detail view
      :align: center

   The detected language is available as a condition attribute in triggers and
   schedulers, for example to send auto replies in different languages (see
   :doc:`trigger examples </manage/trigger>`) or to move tickets in a specific
   language into a specific group. The advanced search also accepts it, both
   via language code and language name: ``article.detected_language:en``,
   ``article.detected_language_name:english``.

   The language selection in conditions and the output in the article detail
   view are always in English. The language names are not translated into the
   user's current language.

Email - subject field
   When setting this option to ``yes``, Zammad also displays the subject field
   when answering via email articles. This works whether you click ``reply``
   or switch to the email article type manually. The subject can then differ
   from the ticket title.

   If set to ``no``, Zammad uses the ticket's title as subject.

   Default: ``no``

Email - full quote
   Setting this option to ``yes`` always adds the content of the answered
   article as a quotation below your signature.

   This does not affect the "mark and quote" functionality. If you mark text
   with this setting enabled, Zammad uses the marked text as a quote instead.

   Default: ``no``

Email - quote header
   If you don't want Zammad to insert a header with the date, time and name of
   the article you're quoting in front of the quoted message, set this to
   ``no``.

   Example: ``On Thursday, June 27, 2019, 3:37:11 PM, Jacob Smith wrote:``

   Default: ``yes``
