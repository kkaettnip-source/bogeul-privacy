# Bogeul Privacy Policy

Effective date: December 8, 2026
Contact: kkaettnip@gmail.com

Bogeul (Korean name 보글, which is also its Chrome Web Store name; "the extension") is an unofficial Chrome extension for viewing Naver Cafe.
This page explains what data the extension handles, where it is kept, and where it goes.
The Korean version is the original. If the two differ, the Korean version applies.

## 1. Summary

| Question | Answer |
|---|---|
| Is there a developer server? | No. The extension sends nothing to the developer. |
| Where is data stored? | Only inside this Chrome profile (`chrome.storage.local`, `chrome.storage.session`). `chrome.storage.sync` is not used. Two exceptions: a short record kept while opening a mobile post on PC (that tab's session storage, 10 seconds) and a backup file the user downloads (Downloads folder) (section 2). |
| Does it make outside requests? | Yes, only the requests a feature needs, to Naver, SOOP, Chzzk and YouTube (section 3). |
| Does it handle login cookies? | It copies SOOP login cookies only if the user turns on SOOP login relay (section 4). It never stores the Naver login cookie; it only checks whether the account changed (section 5). |
| Is data sold or transferred? | No. Not sold, rented or shared. Not used for ads or credit decisions. |
| What about the support log? | Stored only in this Chrome. It leaves the device only when the user exports it and sends it (section 6). |

## 2. Data stored

Everything stays inside this Chrome profile.
`local` survives a browser restart. `session` is cleared when the browser closes.
The last two rows of the table (mobile redirect record, backup file) are outside extension storage.

| Data | Content | Where | Limit / retention | How to delete |
|---|---|---|---|---|
| Settings | Feature on/off, mark template, view style, dark mode, the custom mark and saved presets (name, emoji and color; max 5) | local | Until the extension is removed | Options: "Reset all settings". Saved presets are kept by this; delete each one under "Customize" |
| Opened posts | Cafe ID and post ID only. No title, URL or time | local | Max 3,000; oldest removed first | Options: "Clear opened-post history" |
| Bookmarks | Cafe ID, post ID, post title (max 200 chars), time saved | local | Max 1,000 | Popup (one by one) or Options: "Delete all bookmarks" |
| Recent likes | Cafe ID, post ID, liked or not, time | local | Max 50, dropped after 10 minutes, all cleared on browser restart | Automatic |
| Registered members (only if Member comments is on) | Member key, nickname, profile photo URL and check time for members the user registers; cafe name and when it was last opened | local | 20 members per cafe, 20 cafes | Options: remove under "Member comments" |
| Member comment matches | Pairs of post ID and registered member key. No comment text | session | 10 minutes | Cleared when the feature is turned off or the browser closes |
| Member recent comment text | Recent comments of registered members shown in the card | Extension memory only (not stored) | About 10 minutes | Automatic |
| Favorite board order | Cafe ID and board ID order | local | Max 50 cafes | Options: "Restore original favorite order" |
| Naver account marker | First 16 hex characters of the SHA-256 hash of the Naver login cookie. The cookie value is not stored | session | Until the browser closes | Automatic |
| SOOP benefit memory (only if login relay is on) | Whether this account has Quickview, reload failure count, SOOP channel IDs where the benefit was not applied (max 200) | local | Until the extension is removed | Options: "Clear log" (together with the support log). Cleared automatically when the SOOP account changes |
| Counters | SOOP player check and reload counts; how often video display was left to another extension, and when | local | Until the extension is removed | Options: "Clear notice" for the latter |
| Support log | See section 6 | local | Latest 200 entries | Options: "Clear log" (also clears the SOOP benefit memory) |
| Mobile redirect record (mobile-to-PC feature) | The identity of the post just opened on PC (cafe ID or cafe address name, and post ID) and the time. No full URL, query (such as `art`) or hash. Used only to stop the same post from being redirected in a loop | That tab's session storage (sessionStorage) on `m.cafe.naver.com`, which Naver's mobile Cafe pages in the same tab can also read | Used for 10 seconds and removed at the next check or redirect; Chrome clears it when the tab closes | Automatic |
| Backup file (only when the user downloads one in Options) | Bookmarked posts' cafe ID, post ID, title and time saved; settings; saved presets. The SOOP login relay setting is never included | The user's Downloads folder (`bogeul-backup-<date>.json`) | Until the user deletes it; stays after the extension is removed | Delete the file |

Option names above are translated; the extension's screens are in Korean.

The extension reads post lists, titles, links and comments shown on the Cafe page in order to work.
The backup file is only saved to this computer. The extension never uploads or sends it anywhere, and importing reads the chosen file only inside this Chrome.
Nothing outside the table above is stored.
It does not read the Chrome browsing history.

## 3. Outside requests

These requests are sent directly by the user's Chrome when a feature is used. They never pass through a developer server.
Requests to Naver and SOOP may carry that site's login cookies, just as when the user visits the site directly.

| Recipient | When | What is sent |
|---|---|---|
| Naver Cafe (`apis.naver.com`) | Seen-post marks on, opening a board list | Reads the same list once more, using the list's own address (cafe ID, board ID, page number and similar), to find which posts the user liked (read only). |
| Naver reactions (`route-like.naver.com`) | Opening Cafe search results. With seen-post marks on, opening an "All posts" or album-view board list (only when that list response has no like status) | Sends the cafe's address name and the post IDs on screen and reads the user's like status, to show like marks (read only). |
| Naver Cafe (`apis.naver.com`, `apis.cafe.naver.com`) | Only if Member comments is on | Reads nickname search, member profile, post comments, posts a member commented on, cafe name (read only). |
| Naver image server (`*.pstatic.net`) | Showing registered member photos | Loads the image from its URL. |
| SOOP (`openapi.sooplive.com`) | A Cafe post links a SOOP video | Sends the video number and gets the player URL. |
| SOOP player (`vod.sooplive.com`) | Showing a SOOP video as a player | The browser opens the player. If login relay is on, the copied login cookies go to SOOP (section 4). |
| Chzzk (`chzzk.naver.com`) | A post links a Chzzk clip | The browser opens the clip player. |
| YouTube (`www.youtube-nocookie.com`) | A post links a YouTube video | The browser opens YouTube's privacy-enhanced player. |

The answers to like lookups are used only inside this Chrome to show marks. Nothing is sent to the developer.
Each recipient handles its requests under its own privacy policy.
The mobile-to-PC feature only navigates to the PC address, passing the post ID and the `art` and `commentFocus` values. The short record that stops it from redirecting the same post again is listed in section 2.
The extension never writes posts or comments and never clicks Like.

## 4. SOOP login relay (optional, off by default)

**What:** It reads the two SOOP login cookies (`AuthTicket`, `UserTicket`) and makes copies.
The copies are partitioned cookies, usable only by a SOOP player opened inside a Naver site.

**Why:** By default Chrome does not send the SOOP login to a SOOP player embedded in a Cafe page, so the player appears logged out.
With the copies, SOOP subscription and Quickview benefits the user already has also apply inside the Cafe.
No new rights are created and nothing is shared with other people.

**Where it goes:** Chrome attaches the copies only to the SOOP player's HTTPS requests to SOOP servers.
They never go to Naver or to the developer.

**Check:** To see whether the benefit applied, it reads only the subscription status, Quickview status, ad flags and channel ID from the response the embedded SOOP player receives.
If the benefit did not apply, it reloads the player up to 2 times ("Reload automatically", can be turned off).

**When it is on:** Only when the user turns it on in the first-run page or the options page. Default is off (since 0.7.4).
Nothing is copied before that.

**Turning it off:** Options → "SOOP login relay" switch off. "Reset all settings" also turns it off.
The extension immediately overwrites the copies with a value that is not a login. The original SOOP login is not touched.
When the user logs out of SOOP, the copies are invalidated the same way.

**Retention:** The copies expire together with the original cookies.
Turning the extension off (disabling it) or removing it does not delete the copies. Only the switch-off invalidates them.
So we recommend turning the switch off before disabling or removing the extension, especially on a shared PC. If the extension is removed first, the copies may remain until they expire.
The copies expire at the same time as the original SOOP login cookies and cannot be used after that. To invalidate them right away, reinstall the extension, turn the switch on once and then off. If the extension was only disabled, turn it back on and switch relay off.

## 5. Naver login cookie

The extension reads the Naver login cookie (`NID_AUT`) and keeps only the first 16 hex characters of its SHA-256 hash.
It uses this to notice a logout or a switch to another account, and then clears the previous account's like marks and member comment matches.
The cookie value is not stored, and the hash is cleared when the browser closes.
The extension never changes or copies Naver cookies.

## 6. Support log

A short log used to find the cause of a problem. On by default; can be turned off in Options.

| Item | Detail |
|---|---|
| Recorded | Time, entry type, reason code, HTTP status number, SOOP benefit check result (subscribed, Quickview, ad flags), video platform name (SOOP, Chzzk, YouTube) |
| Not recorded | Post titles, URLs, post IDs, comments, member names, login cookie values |
| Where | This Chrome profile (local), latest 200 entries |
| Internal-only values | SOOP check entries may also hold the video's SOOP channel ID, and error entries a short error message (max 200 chars). These are removed from "View log" and from the exported file. |
| Leaves the device | Only when the user clicks "Export log" and sends the file. The extension never sends it. |
| Delete | Options: "Clear log" |

Exported files received for support are used only to fix the problem and deleted within 30 days after it is resolved.

## 7. No sale or transfer; Limited Use

- User data is not sold or transferred.
- It is not used for advertising, personalized ads, creditworthiness or lending.
- No human reads user data, except a support log the user chooses to send.
- The use of information received by this extension adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.
  User data is used only for the Cafe viewing features described here and for support.

## 8. Retention and deletion

- Removing the extension makes Chrome delete its storage (local and session in section 2).
- Disabling the extension keeps its storage as it is.
- SOOP cookie copies live in Chrome's cookie store, not extension storage, so they stay after the extension is disabled or removed. See "Retention" in section 4.
- A backup file lives in the Downloads folder, so it stays after the extension is removed. Delete the file when it is no longer needed.
- The mobile redirect record lives in that tab's session storage, so it can stay until the tab closes even after the extension is removed. Records older than 10 seconds are not used.
- Each item can be deleted any time as listed in section 2.

## 9. Security

- Only code inside the extension package runs. No remote code is downloaded or executed.
- All outside requests use HTTPS.
- Storage is Chrome's extension-only storage area. The extension adds no encryption of its own.

## 10. No affiliation

This extension is an independent tool. It is not affiliated with Naver, SOOP, Chzzk or YouTube.

## 11. Changes

When this policy changes, the effective date on this page is updated and the change is noted here.
If the extension starts handling new kinds of data, it will tell users inside the extension first.

## 12. Contact

kkaettnip@gmail.com
