Accounts
========

.. toctree::
   :hidden:

   accounts/register-app
   accounts/account-setup
   accounts/migrate-from-email-channel
   accounts/secondary-addresses
   accounts/managing-accounts

Use the links below to step through the process of adding an M365 IMAP channel
to Zammad.

:doc:`accounts/register-app`
   Use the **Connect Microsoft 365 App** dialog to register Zammad as an
   OAuth app on Microsoft.

   This step is **required** before adding an account to Zammad.

:doc:`accounts/account-setup`
   Use the **Add Account** dialog to connect your account.

   If you want to migrate an existing email channel, see next section.

:doc:`accounts/migrate-from-email-channel`
   Migrate your existing email channels from standard IMAP to the dedicated
   M365 IMAP channel in Zammad to quickly move your mailboxes. You can roll
   back if something goes wrong!

:doc:`accounts/secondary-addresses`
   Send and receive email at **additional email addresses**,
   all through the same mailbox/account.

:doc:`accounts/managing-accounts`
   Edit the configuration of existing accounts in the **Accounts Panel**.

.. _microsoft365-system-notifications:

System Notifications
--------------------

On self-hosted installations, a Microsoft 365 mailbox can also deliver
Zammad's system notifications, such as ticket assignments, password resets and
invitations. The sign-in uses the app that is configured for the Microsoft 365
IMAP channel and creates a delivery method of its own. Zammad neither reads
nor changes the mailboxes of the channel with it.

Authenticated SMTP has to be enabled for the mailbox in Microsoft 365. For a
shared mailbox, the account you sign in with needs the Send As permission for
it.

- Go to *Channels > Microsoft 365 IMAP Email* and find the
  **Email Notification** panel below the account list.
- Click ``Add IMAP notifications``.
- Choose **User mailbox** or **Shared mailbox**. For a shared mailbox, enter
  its address.
- Confirm with ``Sign in with Microsoft``. Microsoft asks for the account and
  the permissions. Your current delivery method stays in place until the
  sign-in has succeeded.
- After the sign-in, Zammad asks for the sender address, see below.

A mailbox has sending limits, and Microsoft can delay or reject notifications
once a busy system reaches them. Use a different mailbox than the one that
sends ticket emails to your customers. Notifications sent from a mailbox may
also be filtered more often. For application mail, Microsoft offers High
Volume Email and Azure Communication Services Email. High Volume Email
delivers to recipients inside your tenant only.

Zammad has no setup of its own for Azure Communication Services Email. Enter
it as an SMTP server in the **Email Notification** panel on the Email page,
see :doc:`email notifications </channels/email/accounts/email-notification>`.

Notification-Only Permissions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

An app that is only used for notification delivery needs these delegated
permissions instead of the full set of an email account channel:

- ``SMTP.Send``
- ``offline_access``
- ``openid``
- ``profile``

An app that also serves an email account channel keeps its full set, see the
permission list in :doc:`accounts/register-app`. A tenant that already
consented to the full set sees no additional consent request.

Notification Sender
^^^^^^^^^^^^^^^^^^^

After the sign-in, Zammad suggests the address of the connected mailbox, with
the product name as the display name. Zammad keeps the current sender as long
as the mailbox may send from it. If the mailbox refuses that sender, Zammad
switches to the mailbox address right away; the dialog still lets you change
the sender. To send from another address, give the mailbox the Send As
permission for it in Microsoft 365 first. Otherwise Microsoft rejects the
notifications.

Reauthenticating
^^^^^^^^^^^^^^^^

The panel shows the delivery method with its protocol, the user and the shared
mailbox, if one is set, and the sender address. If the connection fails, for
example because the consent expired, the mailbox was deleted or Microsoft
throttled the notifications, the panel shows the error in a red box below the
delivery method. ``Reauthenticate IMAP notifications`` repeats the sign-in.

To switch back to SMTP or the local MTA, open the **Email Notification** panel
on the Email page and click ``Edit``. Select the protocol and confirm. Zammad
fills in the settings that are saved for it and keeps them while the Microsoft
365 mailbox delivers the notifications. To return to the IMAP delivery, sign in
again with ``Add IMAP notifications`` on this page.

The panel also offers ``Add HVE notifications`` for a High Volume Email account
of your tenant, which delivers to recipients inside your organization only. It
uses the app that is registered for this channel, see the :doc:`HVE page <hve>`.
