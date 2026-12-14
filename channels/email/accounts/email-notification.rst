Email Notification
==================

.. note:: The notification channel can only be configured
   on **self-hosted installations**.

   For more information, see :doc:`/misc/system-notifications`.

System notifications are automated emails
sent by Zammad for critical system events,
such as account changes or SLA violations.

Use the **Email Notification** panel to configure
how Zammad dispatches these notifications. Exactly one delivery method is
active at a time.

.. figure:: /images/channels/email/accounts-email-notification.png
   :alt: Screenshots shows email notification channel editing
   :scale: 70%
   :align: center

Send mails via
   Choose from **SMTP** and **local MTA** (e.g. Sendmail).

   A delivery through a Google or Microsoft 365 account is added on the page
   of the matching channel, see :ref:`email-notification-provider` below.

Host
   Your email server's hostname or IP address (e.g. ``smtp.gmail.com``).

User
   Your account login/username.

   .. hint:: The “From:” address on system notifications can be configured under
      :doc:`Channels > Email > Settings > Notification Sender <../settings>`.

Password
   Your account password.

Port
   Your email server's port (usually ``587`` or ``465``).

   Zammad will detect and enable SSL/STARTTLS support automatically.

.. _email-notification-provider:

Mail Provider Sign-In
---------------------

Besides SMTP and the local MTA, Zammad can deliver its system notifications
through a Google Workspace or Microsoft 365 mailbox. Such a delivery method
signs in at the provider with OAuth and is set up on the page of the matching
channel:

- :ref:`Google <google-system-notifications>`
- :ref:`Microsoft 365 IMAP <microsoft365-system-notifications>`
- :ref:`Microsoft 365 Graph <microsoft365-graph-system-notifications>`
- :doc:`High Volume Email (HVE) </channels/microsoft365/hve>`

The panel shows the delivery method that is currently active, on the Email
page as well as on the three provider pages. Only the active method is listed,
so the Email page is the way back to SMTP and the local MTA: click ``Edit``,
select the protocol and confirm. Zammad fills in the settings that are saved
for it and keeps them while a provider delivers the notifications. To use a
provider again, sign in again on the page of its channel.

Each page asks for the permission of its channel. The Email page needs
``admin.channel_email``, the three provider pages need
``admin.channel_google``, ``admin.channel_microsoft365`` or
``admin.channel_microsoft_graph``. The panel needs no further permission, so
an admin who may open a provider page also sees a delivery method that
another channel set up.

On SaaS instances, notifications always come from the system address.

Verification
------------

Before the configuration is saved, Zammad sends a test email through your
server to ``verify-external-smtp-sending@discard.zammad.org``, which discards
the test email right away. The configuration is saved only if your server
accepts this email. If the server can't be reached, the login fails or the
email is refused, you see the reply of your server and nothing is saved.

.. _email-notification-internal-only:

Internal-Only Email Servers
---------------------------

Some email servers only deliver to recipients inside your organization, for
example Microsoft 365 High Volume Email (HVE) accounts or a relay which is
restricted to your own domains. Such a server refuses the test email to the
external address, although host, port and login are correct. High Volume
Email accounts can also be connected with OAuth, see
:doc:`Notification Delivery via High Volume Email
</channels/microsoft365/hve>`.

If your server was reached and the login worked, but the test email was
refused, Zammad shows the reply of your server and asks:
**Does this email server only deliver to internal recipients?**

Answer with **Yes** to verify the server with a recipient of your choice. The
field **Custom verification email** appears, pre-filled with your own email
address. You can change it to any address your server delivers to. The test
email is sent to this address instead. The address is used for this check only
and is not stored.

The configuration is saved only if your server accepts the email to this
address. If it is refused as well, you see the reply of your server again and
nothing is saved. There is no way to save a notification channel without an
accepted test email.

A notification channel verified this way is saved as internal-only. The
**Email Notification** panel shows this as **Internal email server: yes**. A
server which passed the usual check has no such line.

.. warning:: An internal-only email server may fail to deliver password reset,
   new device and similar system emails to recipients outside your
   organization, for example to customers who log in to Zammad. Zammad neither
   sends these emails through another server nor holds them back: if your
   server refuses a recipient, the email is not delivered.

   Only use an internal-only email server if everybody who needs these emails
   has an address your server delivers to.

.. note:: 🤔 **This looks familiar... Where have I seen it before?**

   This configuration step was part of the Getting Started wizard:

   .. figure:: /images/channels/email/getting-started_notification-channel.png
      :alt: The getting started wizard asking how one wants to send out
            notifications
      :align: center

   The wizard verifies your server in the same way and asks the same question
   for an internal-only email server.
