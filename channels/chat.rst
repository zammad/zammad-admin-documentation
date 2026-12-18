Chat
====

The chat feature in Zammad allows visitors of your website to initiate chats
with agents. To configure it under *Channels > Chat*, the permission
``admin.channel_chat`` is required.

Key aspects:

- The chat widget will only be shown to customers, if at least one agent is
  available and has capacity.
- Agents can define how many simultaneous chat sessions they want to accept.
- An agent is set to inactive, if the agent doesn't accept new chat
  requests or is offline. Because of this, your agents can take breaks without
  having your customers to wait.
- You can define different topics for chats and agents can select for which
  topic they want to accept chat sessions.
- No automatic answer is send to the customer.
- Zammad sends an auto response as soon as the agents accepts the chat request.
  This message is configurable by each agent individually.
- Zammad will try to adapt your main website colors to the chat. You can also
  adjust the colors to customize it to your corporate design.

Configuration
-------------

You can set up chats for different websites and edit them independently.
Use the **Topics** function if you need a separation or you have specialized
agents for different topics. Your agents can choose then for which topic they
want to accept chats.

.. image:: /images/channels/chat/channel-chat-1.png
   :alt: Screenshot shows chat channel configuration

The integrated designer helps the chat widget to adapt to the website color.
Zammad tries to fetch your website based on your FQDN. If this fails or you want
to override the preview, you can enter a URL manually and click on load.
You can get a preview for different devices by selecting the different preview
modes.

If you don't like the proposed design, you can manually adjust it. Adjust the
color and apply a flat design if needed.

.. image:: /images/channels/chat/channel-chat-2.png
   :alt: Screenshot shows chat channel configuration with a preview using the zammad.com website.

Chat Restrictions
-----------------

You offer a chat for your target group, but you don't want to activate chat for
certain IP addresses or countries? Then you have the possibility to block the
wished IP addresses and countries fast and easily. The configuration is done
on topic level. Configure it by creating a new topic or click on an existing one
to adjust it.

.. image:: /images/channels/chat/channel-chat-3.png
   :alt: Screenshot shows chat topic configuration dialog

Website Implementation
----------------------

You have two options to implement the chat on your website:

- Automatically show the chat (default)
- Manually open the chat by clicking a button

Insert the widget code into the source code of every page on which you want the
chat to be visible on. It should be placed at the end of the page's source code
before the ``</body>`` closing tag.

*Channels > Chat* shows the code for both options, with the address of your
Zammad and the settings of the designer. It loads the chat from your Zammad and
needs no further library like jQuery:

.. code-block:: html

   <script src="https://zammad.example.com/chat/widget.js"></script>
   <script>
   (function() {
     new ZammadChat({
       chatId: 1
     });
   })();
   </script>

Options
^^^^^^^

*Channels > Chat* lists the options of the chat in a table below the code
snippets. ``host`` and ``target`` work differently than in the code snippets of
earlier Zammad versions, ``cssUrl`` and ``background`` work as before:

``host``
   The address of your Zammad, like ``https://zammad.example.com``. If you
   leave it empty, the chat takes it from the address of its script.

   Earlier code snippets named the websocket address here, like
   ``wss://zammad.example.com/ws``. The chat no longer connects to ``/ws``.
   Such an address still works if it has the host name of your Zammad: the
   chat then connects to ``/cable`` of your Zammad instead. A websocket
   address with another host name, like ``wss://chat.example.com:6042``, does
   not work: remove ``host`` or set it to the address of your Zammad.

``target``
   The element of your page the chat is added to, ``document.body`` by default.
   A jQuery object still works.

``cssUrl``
   The address of your own ``chat.css`` file. If you leave it empty, the chat
   loads the ``chat.css`` file of your Zammad. ``cssAutoload`` works as before.

``background``
   The color of the chat header, the buttons and the visitor's messages, which
   you choose in the designer.

Websites With an Earlier Code Snippet
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Websites that embed the code snippet of an earlier Zammad version (with
``chat-no-jquery.min.js`` or ``chat.min.js``) keep working without any change.
To switch to the current chat, replace the code snippet with the one from
*Channels > Chat*. The options of your code snippet can stay as they are. Only
a ``host`` with another host name than your Zammad has to be removed or
changed, as described under ``host`` above.

Content Security Policy
^^^^^^^^^^^^^^^^^^^^^^^

If your website sends a Content Security Policy, it has to allow the chat:

- ``script-src``: the address of your Zammad, for the script of the chat and
  its translations.
- ``connect-src``: the websocket address of your Zammad, like
  ``wss://zammad.example.com``. The chat connects to ``/cable`` instead of
  ``/ws`` as earlier code snippets did.
- ``style-src``: the address of your Zammad, for the stylesheet of the chat.
  Earlier code snippets loaded it through a ``data:`` address, which the chat
  no longer needs.
- ``img-src``: the address of your Zammad, for the avatars of your agents,
  and ``data:``, for the images sent in a chat.

The ``new ZammadChat`` call of the code snippet is an inline script. It only
runs if ``script-src`` allows it with a nonce or a hash. Otherwise, move the
call into a script file of your website.

The ``background`` and ``fontSize`` options only take effect if ``style-src``
allows inline styles.

Reverse Proxy
^^^^^^^^^^^^^

The nginx and Apache configurations that come with Zammad need no change. If
a proxy of your own stands in front of Zammad, or one that lets only chosen
addresses through to the internet, the visitors of your website have to reach:

- ``/chat/widget.js``, which Zammad answers with a redirect to the current
  script. A cache must not keep this redirect longer than its
  ``Cache-Control`` header allows.
- ``/assets/chat/widget/``, the script, stylesheet and translations of the
  chat. Their names change with their content, so they can be cached without
  limit.
- ``/cable`` as a websocket connection.
- ``/api/v1/users/image/``, the avatars of your agents.

Websites with an earlier code snippet keep connecting to ``/ws``.
