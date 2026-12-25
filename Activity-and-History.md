# Activity and History

The Activity page shows what is downloading, what has happened, and what Marrow has been told never to fetch again. It is for editors and admins, and has three tabs: **Queue**, **History** and **Blocklist**.

The number beside Activity in the side menu counts downloads: an arrow for those on their way, a clock for those waiting.

## Queue

A line at the top sums up the queue. Below it you can show only one state, or only one download client.

| State | Means |
| --- | --- |
| Downloading, Queued, Paused | What it says |
| Stalled | Nothing is arriving |
| Waiting to import, Importing | Finished, and on its way into the library |
| Needs a look | Marrow was not sure and has set it aside for you |
| Failed | It did not work, and the row says why |
| Imported | In the library. These stay in the list for a day. |

### On one download

- **Watch now**: play it before it has finished ([[Watching and the Player]]).
- Pause or resume it, or move it to the front or back of the queue. What is offered depends on the download client.
- **Try the import again**, after you have fixed what stopped it.
- **Import anyway, overruling the checks**, when Marrow set aside something you know is right.
- Remove it. Tick **Never grab this release again, and look for another** if the release was the problem.

### On several at once

**Pause all**, **Resume all** and **Clear finished** are at the top. Clearing can also clear failed downloads, if you tick that.

Or tick the downloads you want and use the bar that appears: **Pause**, **Resume**, **Try the import again**, **Block and look for others**, or **Remove**.

Removing a title from your library also cancels its unfinished downloads.

## History

Everything Marrow did, newest first. You can search by title or release name, and show one kind of event.

| Event | Means |
| --- | --- |
| Grabbed | A release was sent to a download client |
| Imported, Upgraded | A file went into the library, or replaced a lesser one |
| Failed, Set aside, Not imported | It did not get in, with the reason |
| Moved to trash | A file was replaced by a better copy, and the old one is in the trash |
| Deleted, Deleted and blocked | A file was deleted, and its release blocked if that was asked for. If it is in the trash, the row says until when. |
| Deleted for good | It has left the trash |
| Restored | It was put back from the trash |

Deletions say why, and who did it when it was a person. A title you have since removed is marked **No longer in the library**, and its history stays.

You can block a release from its row in the history, so that it is not fetched again.

A title's own history is on its page.

## Blocklist

Releases Marrow will not fetch again, with the reason for each: a stalled or failed download, a file you deleted and blocked, or one you blocked by hand. To allow some again, tick them and press the button that says **Allow** and how many. **Clear all** empties the list, and is for admins.

The list shows the latest 1,000.

## Blocking a bad file

When you delete a file from a title's page, **Never grab this release again, and look for another** is ticked for you. Marrow blocks that release and, if the title is monitored, looks for another at once. The box is shown only for files Marrow downloaded itself.

## Related

- [[Indexers and Download Clients]]: what happens when a download stalls, and the rules you can set.
- [[Library and Storage]]: the trash.
- [[Browsing and Adding Titles]]: what is still wanted.
- [[Troubleshooting]]
