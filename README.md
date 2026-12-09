# WhatsApp → Spotify playlist scraper

A personal project from November 2021. A friend and I had been trading song links in a WhatsApp chat for years, and I wanted to turn that backlog into an actual playlist instead of scrolling up forever. So: export the chat as a `.txt`, pull every Spotify link out of it, and sort them into tracks, albums and playlists.

> **Status:** finished, archived as it was. Not maintained.

## What it does

1. Takes a WhatsApp chat exported as `.txt` (**Export chat → Without media**).
2. Parses it into a table of date, time, sender and message.
3. Regex-extracts the first URL out of each message.
4. Narrows that to Spotify links, then splits them into standalone tracks, tracks that were shared from inside a playlist, and everything else (albums, whole-playlist links, and so on).
5. Writes everything it found to `URLs.txt`.

Running the first cells of [`playlist_scraper_v2.ipynb`](playlist_scraper_v2.ipynb) against the included [`whatsapp_chat1.txt`](whatsapp_chat1.txt) sample gives:

```
7 links were found, of which 6 were spotify links, of those 3 where songs
```

Three songs, not two: the same track is in there twice with a different `?si=` share code, and nothing dedupes it.

The cells after that are scratch work pointing at chat exports and spreadsheets that aren't included here, so running the notebook top to bottom stops at a `FileNotFoundError`.

Nothing here talks to the Spotify API. Adding the tracks it found to a real playlist was a manual copy-paste job at the end.

## Running it

```
pip install jupyter pandas python-dateutil
jupyter notebook playlist_scraper_v2.ipynb
```

It reads `whatsapp_chat1.txt` from the same folder, and writes what it found to `URLs.txt`.

## The files

| File | What it is |
|---|---|
| [`playlist_scraper_v2.ipynb`](playlist_scraper_v2.ipynb) | The version that worked. A `scraper()` function, plus the filtering that splits Spotify links into tracks / albums / playlists. |
| [`playlist_scraper_v1.ipynb`](playlist_scraper_v1.ipynb) | The first attempt, kept as-is. Includes dead ends: a `np.loadtxt` approach that was never going to work on chat text, and a repurposed link-to-Chrome-bookmarks script. |
| [`duplicate_remover.ipynb`](duplicate_remover.ipynb) | A follow-up from December 2021 for finding tracks that got shared twice. |
| [`whatsapp_chat1.txt`](whatsapp_chat1.txt) | A small made-up sample chat in the format the code expects. It includes the awkward cases on purpose: a "added to group" system line, a message whose link sits on the next line, a track shared from inside a playlist, and the same track shared twice with a different `?si=` code. |

## Credit where it's due

The chat-parsing core, `is_date`, `convert_messages_to_list` and the URL regex in `extract_url`, was adapted from a script/tutorial I found online at the time. I no longer have the source link, and the regex itself carries a Stack Overflow credit in its docstring. The Chrome-bookmark export code in the v1 notebook came from that same source and is not mine.

What I wrote myself: the `scraper()` wrapper, combining several chat exports into one list, the Spotify track/album/playlist filtering, the `Diff()` helper, and the duplicate remover.

## Honest notes

This is published as it was written, bad code such as dead cells, commented-out attempts, a leftover `print(data[7982])` from debugging, a `Diff()` function defined twice, and a `webbrowser.open()` call that was never imported. I've deliberately not cleaned any of that up. The point of putting it up is to show what my self-taught code actually looked like in 2021. Before you could clean up your code with a prompt.

Two things were changed before publishing: names and chat filenames were replaced with placeholders, and the saved cell outputs were cleared, because they contained real links and locations from private chats.

Timeline: written November 2021, re-run on newer chat exports in April 2023 (which is why the files were last touched then), published here in 2026.

## Known limitations, as written

- Assumes the Android WhatsApp export format (`DD/MM/YYYY, HH:MM - Name: message`). An iPhone export, or a different locale's date format, won't parse.
- Splits each line on commas and joins it back without them, so every comma inside a message is silently dropped. A continuation line whose leading text happens to parse as a date (`Friday, see you there …`) gets split off as its own row, then silently dropped along with any link on it.
- Only takes the *first* URL per message — a message with two links loses the second.
- Hit `cp1252` decode errors on real exports and worked around it with `errors="ignore"`, which silently drops bytes rather than fixing the encoding.
- The duplicate check compares exact URL strings, so the same track shared with a different `?si=` tracking parameter slips through.
- `URLs.txt` is opened in append mode, so running the scraper twice writes every row a second time.
- `Diff()` is O(n²) and was doing list membership checks inside a loop over thousands of links.

## What I'd do differently now

- Use `spotipy` against the Spotify Web API to build the playlist automatically instead of pasting links by hand.
- Dedupe on the Spotify track ID parsed out of the URL, not the full URL string.
- Open the file with an explicit `encoding="utf-8"` instead of swallowing bad bytes.
- Parse the chat with a single regex per line rather than chained `str.split()` calls.
- Write the results to a new file per run instead of appending to the same one.
- Use a `set` instead of `Diff()`.
