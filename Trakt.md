# Trakt

Marrow can keep what you have watched in step with your account on [Trakt](https://trakt.tv), in both directions. Each person connects their own account, and nobody else sees it, admins included.

Marrow uses Trakt but is not endorsed or certified by Trakt.

> The Trakt sync has been tested against a stand-in, not against Trakt itself. Choose **From Trakt only** if you want to try it without Marrow changing anything on Trakt.

## Connecting

1. Open Settings, Account and find **Trakt**.
2. Press **Connect**. Marrow shows a code.
3. Press **Open Trakt**, sign in there and enter the code.
4. Go back to Marrow. It notices by itself, and looks at your Trakt history. Nothing is changed or sent yet.
5. Marrow says how many marks it would send and how many it would bring in. Choose a direction and press **Start syncing**.

| Direction | What it means |
| --- | --- |
| **Both ways** | Changes on either side reach the other. |
| **From Trakt only** | Marrow never changes anything on Trakt. |
| **To Trakt only** | Trakt never changes a mark in Marrow. |

**Change direction** and **Disconnect** are in the same place. Disconnecting stops the syncing and leaves every mark as it is, in Marrow and on Trakt.

If Trakt turns you down even though you approved it, Marrow's Trakt app may not be open to your account. Trakt can limit how many people may use an app.

## What is synced

Films and episodes you have watched, with the date, and marks you take off again.

- Changes in Marrow go to Trakt a few seconds later. If Trakt cannot be reached, they go with a later sync.
- Changes on Trakt arrive within about an hour, or at once with **Sync now**.
- Titles you add to Marrow later pick up what Trakt already knows about them.

**Not synced:** ratings, watchlists, collections, what you are playing right now, and how far you have got in something. Titles that are not in your library are left alone.

To have films and series added to Marrow from a Trakt list, use an import list instead. That is a separate feature, set up by an admin, and needs a Trakt client ID of your own: see [[Library and Storage]].

## The first sync only adds

Whatever either side has watched, both end up with when you sync both ways. Nothing is unmarked on either side. After you change direction, the next sync counts as a first one again.

## When many marks would go at once

If a sync would take off more than 20 marks, and that is more than a tenth of what is there, Marrow holds those back and asks you first. Everything else carries on.

| What happened | Your choices |
| --- | --- |
| Trakt no longer lists them | **Unmark them** does so in Marrow. **Keep them** leaves them marked and, when syncing both ways, puts them back on Trakt. |
| You unmarked them in Marrow | **Remove from Trakt** does that, and cannot be undone. **Leave them on Trakt** changes nothing on either side. |

## Good to know

- Taking a mark off removes every viewing of that film or episode from Trakt, not just the last.
- If you unmark something and mark it again within five minutes, it gets its old date back.
- Episodes are matched by season and number. One that Trakt numbers differently may be skipped, or matched to the wrong number.
- A large change can take a few hours to settle, because Marrow checks a limited number of series in each sync.

What happens in every case where the two sides disagree is in [docs/trakt.md](https://github.com/usersaynoso/Marrow/blob/main/docs/trakt.md).

## If it stops working

The Trakt section under Settings, Account says what is wrong. **Needs reconnecting** means Trakt no longer accepts the connection, for example because you removed Marrow under Connected apps on Trakt. Press **Connect again**.

## Where Trakt is available

Trakt works in Marrow's official downloads: the Docker image, the installers, the packages and the archives. There is nothing to set up. A copy built from the source code has no Trakt, and says so under Settings, Trakt.

An admin can switch it off for the whole server with **Offer Trakt**, under Settings, Trakt. Connections are kept, but nothing is synced until it is switched on again.

## Related

- [[Privacy]]: exactly what Trakt is sent.
- [[Watching and the Player]]: how something comes to be marked as watched.
- [[Known Limits]]
