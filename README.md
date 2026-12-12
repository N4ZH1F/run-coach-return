# Caladan Run Bot return page

One small web page. It finishes a Strava sign-in for a private Telegram bot:
after Strava's "Authorize" page, Strava sends the runner here, and this page
sends them straight back into the bot's Telegram chat.

- It holds no secrets and stores nothing (no cookies, no tracking, no server).
- The one-time code Strava puts in the address is useless by itself, works once,
  and is removed from the address bar as soon as the page opens.
- Opened directly, the page does nothing.
