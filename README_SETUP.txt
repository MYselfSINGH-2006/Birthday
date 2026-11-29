MYself_SINGH Birthday Resolver — Two-Friend Edition
===================================================

This is a SEPARATE bot project. It does not modify your original working Resolver.

WHAT THIS EDITION DOES
----------------------
- Keeps the resolver chain, ordered Telegram fallbacks, existing images, buttons,
  status messages, CAPTCHA/Terms onboarding, admin broadcast and backup features.
- Resolver access is completely free and unlimited after BOTH birthday wishes
  are verified for the same Telegram user ID.
- Night King and ITSMEOPRIME have separate groups and separate verification records.
- A user's verification is permanent after one accepted wish for each friend, even
  if the user later leaves either group.
- Everyone starts from zero in this two-friend edition.
- Forwarded messages and messages from bots do not count.
- Each wish must contain a birthday phrase AND the exact @username for the correct
  person, and must be sent in that person's configured group.

BIRTHDAY GROUPS
---------------
1. Night King: @Night_king_3011
   https://t.me/+N8jjBWtfJxc5NWQ1
2. ITSMEOPRIME: @ITSMEOPRIME
   https://t.me/Friendshhipgroup

FORCE JOIN
----------
Required channel: @comeonjoinfriends
https://t.me/comeonjoinfriends
The bot must be an administrator in this channel so Telegram can reliably report
whether a user is a member. This channel is already set in .env.example.

SETUP
-----
1. Create a NEW bot with @BotFather and copy its token.
2. Extract this ZIP into its own folder. Keep it separate from your original bot.
3. Copy .env.example to .env.
4. Edit .env and set BOT_TOKEN. Keep the supplied force-join and birthday links,
   unless you intentionally want to change them. OWNER_ID is prefilled as 6695382989.
5. Install dependencies:
      pip install -r requirements.txt
6. Make sure the bot is an administrator in @comeonjoinfriends and in BOTH birthday
   groups. It must be able to receive group messages.
7. In Night King's group, the owner account must send:
      /setnightkinggroup
8. In the Friendship group, the owner account must send:
      /setitsmeoprimegroup
   These commands store the real Telegram group IDs. Telegram invite links do not
   reveal the internal group IDs to the Bot API, so both commands are required once.
9. Start the bot:
      python resolver.py

HOW USERS UNLOCK ACCESS
-----------------------
Night King's group: a user's own message must include @Night_king_3011 and a birthday
phrase, for example:
    Happy Birthday @Night_king_3011! Wishing you lots of happiness!

Friendship group: a separate message must include @ITSMEOPRIME and a birthday phrase,
for example:
    Happy Birthday @ITSMEOPRIME! Many happy returns!

Accepted phrase examples include Happy Birthday, HBD, Many Happy Returns, and common
Hindi/Punjabi birthday greetings. The required username mention is still mandatory.
Only the actual sender's numeric Telegram ID is saved. One valid wish per person is
enough; leaving a group later does not revoke verification. Both wishes are required
before any resolver link is processed.

TELETHON FALLBACK REQUIREMENT
-----------------------------
The existing fallback sequence sends messages through a Telegram USER account to
other bots. Telegram's Bot API cannot send those messages as a user. To keep DZHQ,
Nick and Alex fallbacks working, configure API_ID and API_HASH from https://my.telegram.org
and provide a separately authorized Telethon session file named by SESSION_FILE.
The ZIP does not include credentials or a session. Without these, the direct website
resolvers can still run, but the Telegram user-account fallbacks cannot work.

DATABASES AND SECURITY
----------------------
The bot creates its own databases on first run. The birthday database is separate
from the original Resolver. Everyone starts with no birthday verification records.
Never share .env, BOT_TOKEN, API_HASH, or the Telethon session file.
