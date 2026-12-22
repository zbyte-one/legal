# App Review kit (only needed if Advanced Access is required)

Permission: instagram_manage_messages (and instagram_manage_comments for private replies).

## Use-case text
zbyte answers questions and quotation requests that customers send by Instagram DM, or by commenting a keyword (COTIZA) on @zbyte posts, to the business-owned account @zbyte. The app reads the incoming message/comment with instagram_manage_messages / instagram_manage_comments and sends one reply within the 24h window (7 days for private replies to comments). It is used only for conversations the customer started. No bulk or unsolicited messaging; at most 10 outbound messages a day.

## Screencast script (1080p, English, no audio needed)
1. Show the Meta app dashboard (ZBYTE) and the @zbyte account linked.
2. From a second Instagram account, DM @zbyte "Hola, quiero una cotizacion".
3. Show the message arriving in the agent tool (igdm inbox).
4. Run igdm reply <id> "..." --send; show the reply arriving in the second account's Instagram app.
5. Comment "COTIZA" on a @zbyte post; show igdm comments, then igdm private-reply, and the DM arriving.
