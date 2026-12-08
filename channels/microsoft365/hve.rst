Notification Delivery via High Volume Email
===========================================

Zammad can send its system notifications, such as ticket assignments,
password resets and invitations, through a High Volume Email (HVE) account
of your Microsoft 365 tenant. HVE is the Microsoft 365 service for automated
email to recipients inside the tenant. An HVE account is a mail user without
a mailbox and without a licence. Zammad delivers to it over SMTP with OAuth.

Unlike the IMAP and Graph accounts, nobody signs in. The Microsoft 365 app
that is configured for the channel requests the access token with its
client secret. Zammad renews the token on its own. No browser window
opens and no password is needed.

HVE delivers to recipients inside your tenant only. Password reset, new
device and similar system emails to recipients outside your organization
are therefore not delivered. Read the warning under
:ref:`internal-only email servers <email-notification-internal-only>`
before you switch.

Prerequisites in Microsoft 365
------------------------------

The Microsoft 365 app of the channel needs the application permission
``Mail.Send`` of the API **Office 365 Exchange Online**, with admin consent.
Only an application permission works, because Zammad requests the token with
the client secret of the app. The delegated permission of the same name and
the ``Mail.Send`` permission of Microsoft Graph do not grant access to the
HVE account. The app is registered in Zammad with the
**Connect Microsoft 365 App** dialog, see
:doc:`/channels/microsoft365/accounts/register-app`. Microsoft describes the
permission under
`Use OAuth authentication for high volume emails for Microsoft 365
<https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/oauth-high-volume-mails-m365>`_.

The HVE account needs a billing policy. High Volume Email is billed per
delivered recipient. An HVE account without a billing policy cannot send
email. The policy is assigned in the Exchange admin center or with
Exchange Online PowerShell, see
`Manage High Volume Email for Microsoft 365
<https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/high-volume-mails-m365>`_.

If the HVE account allows only certain applications, add the app of Zammad
in Exchange Online PowerShell with
``Add-HVEAppAccess -Identity <HVE account> -AppIds <object ID>``. Use the
object ID of the enterprise application, not the one of the app
registration. Without a list of allowed applications, the HVE account
accepts every application with the required permission, so nothing has to be
added there.

Connect Zammad to the HVE Account
---------------------------------

Go to *Channels > Microsoft 365 IMAP Email*. In the **Email Notification**
panel, select ``Add HVE notifications``. Zammad opens the
**Add HVE notifications** dialog.

HVE account
   The address of the HVE account. Zammad uses it as the user name for
   the SMTP login.

Custom verification email
   The recipient of the test email. HVE delivers to recipients inside the
   tenant only, so use an address of your organization. The field is
   pre-filled with your own email address.

Select ``Connect``. Zammad requests an access token and sends a test email
through the HVE account to the verification address. The connection is saved
only if the HVE server accepts the test email. Your current notification
delivery stays in place until the connection has succeeded.

Zammad then asks for the **Notification Sender** address and suggests the
address of the HVE account. Keep it, because Microsoft may reject
notifications from another address than the address of the HVE account. The
**Email Notification** panel afterwards lists the HVE account under
**Outbound**, with **Authentication** set to OAuth and **Internal email
server** set to **yes**.

When HVE notifications are already connected, the button reads
``Reauthenticate HVE notifications`` and opens the same dialog with the
stored address.

Token and Client Secret
-----------------------

Zammad renews the access token on its own. When the client secret of the
Microsoft 365 app expires, the token request fails and delivery stops. Enter
the new secret in the **Client Secret** field of the
``Connect Microsoft 365 App`` dialog on the channel page. Zammad reads the
secret on every request, so the HVE connection does not have to be
established again.

Troubleshooting
---------------

If the channel has no Microsoft 365 app yet, the dialog reports
**No Microsoft 365 app configured!** Connect the app first, see
:doc:`/channels/microsoft365/accounts/register-app`.

Otherwise the dialog only reports ``Authentication failed.`` without a
reason. The reply of the HVE server is in the log file of Zammad when the
log level is set to debug. Microsoft documents these replies:

.. list-table::
   :widths: 20 35 45
   :header-rows: 1

   - - Reply
     - Meaning
     - Resolution
   - - ``535 5.7.127``
     - Authentication unsuccessful.
     - Check the prerequisites above.
   - - ``535 5.7.144``
     - Invalid API permissions.
     - Add the application permission ``Mail.Send``.
   - - ``550 5.7.240``
     - App not allowed for this HVE account.
     - Add the app with ``Add-HVEAppAccess``.

If the permissions are correct and ``535 5.7.127`` stays, check that
the app has ``Mail.Send`` as an application permission, not as a
delegated one.

Alternative: HVE with a Password
--------------------------------

Zammad can also use the HVE account with its password as a regular SMTP
notification server, as described under
:ref:`internal-only email servers <email-notification-internal-only>`. This
does not work in tenants with security defaults enabled, because they block
the password sign-in. Microsoft supports basic authentication for HVE only
until September 2028, see
`High Volume Email: Continued support for Basic Authentication
<https://techcommunity.microsoft.com/blog/exchange/high-volume-email-continued-support-for-basic-authentication--other-important-up/4411197>`_.
