# Bogeul Privacy Policy

Effective date: December 9, 2026
Contact: kkaettnip@gmail.com

Bogeul (Korean name 보글, which is also its Chrome Web Store name; "the extension") is an unofficial Chrome extension for viewing Naver Cafe.
This page explains what data the extension handles, where it is kept, and where it goes.
The Korean version is the original. If the two differ, the Korean version applies.

## 1. Summary

| Question | Answer |
|---|---|
| Is there a developer server? | No. The extension sends nothing to the developer. |
| Where is data stored? | The extension keeps most settings and records in this Chrome profile's extension storage (`chrome.storage.local` and `chrome.storage.session`). SOOP login copies and the SOOP quality cookie are in Chrome's cookie store, the mobile and old-screen redirect records are in the tab's session storage, and backups are in the user's Downloads folder. The extension does not use sync storage (sections 2 and 4). |
| Does it make outside requests? | Yes, only the requests a feature needs, to Naver, SOOP, Chzzk and YouTube (section 3). |
| Does it handle login cookies? | It copies SOOP login cookies only if the user turns on SOOP login relay (section 4). It never stores the Naver login cookie; it only checks whether the account changed (section 5). By default the YouTube player opens at the address that can use the YouTube sign-in (`www.youtube.com`), so the user's YouTube cookies go to YouTube if Chrome's third-party cookie settings allow it (section 3, can be turned off). The extension never reads or copies YouTube cookies. |
| Does it create cookies? | For "SOOP best quality" (on by default) it keeps one quality cookie that is used only by SOOP players inside Naver sites. It holds no personal data. Turning it off puts back the value that was there before the extension wrote it, only if the value the extension wrote is still there (sections 2 and 8). |
| Is data sold or transferred? | No. Not sold, rented or shared. Not used for ads or credit decisions. |
| What about the support log? | Stored only in this Chrome. It leaves the device only when the user exports it and sends it (section 6). |

## 2. Data stored

Everything stays inside this Chrome profile.
`local` survives a browser restart. `session` is cleared when the browser closes.
The last four rows of the table (SOOP quality cookie, mobile redirect record, old-screen redirect record, backup file) are outside extension storage.

| Data | Content | Where | Limit / retention | How to delete |
|---|---|---|---|---|
| Settings | Feature on/off, mark template, view style, dark mode, where a post title opens (this tab, new tab, background tab), "Don't show again" for the SOOP login relay hint, the custom mark and saved presets (name, emoji and color; max 5) | local | Until the extension is removed | Options: "Reset all settings". Saved presets are kept by this; delete each one under "Customize" |
| Opened posts | Cafe ID and post ID only. No title, URL or time | local | Max 3,000; oldest removed first | Options: "Clear opened-post history" |
| Bookmarks | Cafe ID, post ID, post title (max 200 chars), time saved | local | Max 1,000 | Popup (one by one) or Options: "Delete all bookmarks" |
| Recent likes | Cafe ID, post ID, liked or not, time | local | Max 50, dropped after 10 minutes, all cleared on browser restart | Automatic |
| Registered members (only if Member comments is on) | Member key, nickname, profile photo URL and check time for members the user registers; cafe name and when it was last opened | local | 20 members per cafe, 20 cafes | Options: remove under "Member comments" |
| Member comment matches | Pairs of post ID and registered member key. No comment text. Also a record used to keep requests spaced out (requests left, pause time and slow-down time, numbers only) | session | Used as is for 10 minutes after a check. Up to 30 minutes, only matches that found a registered member are shown first as temporary while they are checked again. Deleted after 30 minutes | Cleared when the feature is turned off or the browser closes (the spacing record when the browser closes) |
| Member recent comment text | Recent comments of registered members shown in the card | Extension memory only (not stored) | About 10 minutes | Automatic |
| Favorite board order | Cafe ID and board ID order | local | Max 50 cafes | Options: "Restore original favorite order" |
| Naver account marker | First 16 hex characters of the SHA-256 hash of the Naver login cookie. The cookie value is not stored | session | Until the browser closes | Automatic |
| SOOP benefit memory (only if login relay is on) | Whether this account has Quickview, reload failure count, SOOP channel IDs where the benefit was not applied (max 200) | local | Until the extension is removed | Options: "Clear log" (together with the support log). Cleared automatically when the SOOP account changes |
| Counters | SOOP player check and reload counts; how often video display was left to another extension, and when | local | Until the extension is removed | Options: "Clear notice" for the latter |
| Support log | See section 6 | local | Latest 200 entries | Options: "Clear log" (also clears the SOOP benefit memory) |
| SOOP quality cookie (when SOOP best quality is on, the default) | One quality choice, `CurrentQuality=original`. It is partitioned under the top-level site `https://naver.com` (including its subdomains), host-only for `vod.sooplive.com`, with path `/`. If the partition already holds a value, the extension remembers its value and expiry, including an empty value. It records the new expiry after a successful write. The extension never reads or changes the unpartitioned quality cookie used when watching SOOP directly. | Chrome's cookie store for the cookie, local for the restoration record | It is written while preparing a SOOP player in Cafe. It lasts one year and is renewed for one year when another player is prepared with 30 days or less remaining. | This runs when the user turns off "SOOP best quality" or "Inline players", or deselects SOOP under Video in Options. The extension restores the earlier value and expiry if the current value `original` and expiry match its record. If there was no earlier value or it has expired, the extension writes an empty value that expires after one minute. If the value or expiry differs, the extension leaves the cookie as it is. It does not use the cookie deletion API. |
| Mobile redirect record (mobile-to-PC feature) | The identity of the post just opened on PC (cafe ID or cafe address name, and post ID) and the time. No full URL, query (such as `art`) or hash. Used only to stop the same post from being redirected in a loop | That tab's session storage (sessionStorage) on `m.cafe.naver.com`, which Naver's mobile Cafe pages in the same tab can also read | Used for 10 seconds and removed at the next check or redirect; Chrome clears it when the tab closes | Automatic |
| Old-screen redirect record (open old Cafe screens in the new screen, on by default) | The identity of the post just opened at the new-screen address (cafe ID and post ID) and the time. No full URL, query (such as `art`) or hash. Used only to stop the same post from being redirected in a loop: it is not redirected again within 10 seconds, nor within 10 minutes if the page came back from that post's screen (checked on the spot against the previous-page address the browser provides, which is not stored) | That tab's session storage (sessionStorage) on `cafe.naver.com`, which Naver's Cafe pages in the same tab can also read | Used for 10 minutes and removed at the next check or redirect; Chrome clears it when the tab closes | Automatic |
| Backup file (only when the user downloads one in Options) | Bookmarked posts' cafe ID, post ID, title and time saved; settings; saved presets; favorite board order (cafe ID, board IDs); registered members (cafe ID, cafe name, member key, nickname, profile photo address). The SOOP login relay setting is never included | The user's Downloads folder (`bogeul-backup-<date>.json`) | Until the user deletes it; stays after the extension is removed | Delete the file |

Option names above are translated; the extension's screens are in Korean.

The extension reads post lists, titles, links and comments shown on the Cafe page in order to work.
The backup file is only saved to this computer. The extension never uploads or sends it anywhere, and importing reads the chosen file only inside this Chrome.
Nothing outside the table above is stored.
It does not read the Chrome browsing history.

## 3. Outside requests

These requests are sent directly by the user's Chrome when a feature is used. They never pass through a developer server.
The browser may attach the relevant login cookies to requests to Naver and SOOP, and to YouTube player requests when "Play YouTube signed in" (on by default) is on. Chrome's third-party cookie settings affect whether embedded Cafe players can use those cookies. Sections 4 and 5 describe how the extension handles SOOP and Naver login cookies. The extension never reads or copies YouTube login cookies.

| Recipient | When | What is sent |
|---|---|---|
| Naver Cafe (`apis.naver.com`) | Seen-post marks on, opening a board list | Reads the same list once more, using the list's own address (cafe ID, board ID, page number and similar), to find which posts the user liked (read only). |
| Naver reactions (`route-like.naver.com`) | Opening Cafe search results. With seen-post marks on, opening an "All posts" or album-view board list (only when that list response has no like status), or opening Popular posts (popular, comment TOP, like TOP), a member profile list or My activity lists (my posts, liked posts, my comments, posts I commented on) or the post widgets on the old-screen Cafe home, whose responses have no like status. Once per screen | Sends the cafe's address name and the post IDs on screen and reads the user's like status, to show like marks (read only). |
| Naver Cafe (`apis.naver.com`, `apis.cafe.naver.com`) | Only if Member comments is on | Reads nickname search, member profile, post comments, posts a member commented on, cafe name (read only). |
| Naver image server (`*.pstatic.net`) | Showing registered member photos | Loads the image from its URL. |
| SOOP (`openapi.sooplive.com`) | A Cafe post links a SOOP video | Sends the video number and gets the player URL. |
| SOOP player (`vod.sooplive.com`) | Showing a SOOP video as a player | The browser opens the player. Right after login relay is turned on, if the user is signed in to SOOP, Bogeul requests once more, with autoplay off, only its SOOP players that have never been played, so the relay applies at once (a player that was played even once is left as it is, to keep its position). If the relay is turned off again while the login check is pending, nothing is requested again. If login relay is on, the copied login cookies may go to SOOP (section 4). Under a Naver site, the quality cookie may also go to SOOP if it is present in that partition (section 2). |
| Chzzk (`chzzk.naver.com`) | Opening a clip or stopping an embedded Chzzk player when another player starts | The browser requests the clip player. To stop it, the browser requests the player again with autoplay off (`autoPlay=false`). |
| YouTube (`www.youtube.com`) | A post links a YouTube video or playlist and "Play YouTube signed in" is on (default) | The browser opens YouTube's embedded player. For a playlist link the player address contains the playlist ID (`list`). If the user is signed in to YouTube and Chrome allows third-party cookies, the account's sign-in and Premium benefits (such as no ads) may apply (it may appear in the YouTube watch history). The player address includes `enablejsapi=1` and `origin` (the origin of the Cafe document, e.g. `https://cafe.naver.com`), which YouTube receives (used for play/pause signals). |
| YouTube (`www.youtube-nocookie.com`) | The switch above is off | The browser opens YouTube's privacy-enhanced player (not signed in). As above, the playlist ID (`list`) for a playlist link, `enablejsapi=1` and `origin` (the Cafe document's origin) are sent. |

The answers to like lookups are used only inside this Chrome to show marks. Nothing is sent to the developer.
Changing the "Play YouTube signed in" switch applies to players added after the change. Players already open stay as they are until the post is opened again.
When one player that Bogeul added starts playing in a post, the extension tries to stop the other players it added to that post. The Cafe page and players exchange playback state and control messages inside the browser. Bogeul does not store those messages or send them to the developer. Stopping Chzzk makes the browser request the player again as described in the table above.
Each recipient handles its requests under its own privacy policy.
The mobile-to-PC feature only navigates to the PC address, passing the post ID and the `art` and `commentFocus` values. The short record that stops it from redirecting the same post again is listed in section 2.
The feature that opens an old Cafe screen post address (`cafe.naver.com/cafe-name/post-ID`, `ArticleRead.nhn`) at the new Cafe screen address of the same post (on by default, can be turned off in Advanced settings) also only navigates. It reads the cafe ID from the post frame address that page has already drawn, without asking Naver, and passes only the `art`, `commentFocus` and `menuid` values. The Cafe home is not redirected. Its short record is listed in section 2.
If "When a post title is clicked" is set to a new tab or a background tab (default: this tab), the clicked post address from a list, search results or popular posts opens in a new tab. A background tab is opened next to the current tab with Chrome's tab API (`tabs.create`). This opens Cafe post addresses only. If the background tab cannot be opened, the post opens in a new tab, and if the browser blocks that too, in the current tab. No new permission is needed and the address is not stored.
When a player Bogeul added starts playing, or a video watched in full screen ends (both on by default, can be turned off), Bogeul scrolls the Cafe page or leaves full screen. This happens only inside the browser and sends no request.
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
While it is off, a one-line hint under an embedded SOOP video explains how to turn it on. Its "켜기" (Turn on) button only opens the options; the options page shows again what is copied, and the relay turns on only after the user presses "켜기" there once more. "다시 보지 않기" (Don't show again) stores just one setting that hides the hint.
Nothing is copied before that.

**To turn off**, go to Options → Video → SOOP login relay and switch off "내 로그인 전달" (Relay my sign-in). "Reset all settings" also turns it off.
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
- The SOOP quality cookie written by Bogeul may remain in Chrome's cookie store for up to one year from the last write after the extension is disabled or removed. Before removing the extension, turn off "SOOP best quality" under Options → Video → Inline players. The extension restores the earlier value and expiry if the current value `original` and expiry match its record. If there was no earlier value or it has expired, the extension writes an empty value that expires after one minute. If either the current value or expiry differs, the extension leaves the cookie as it is. Removing the extension also deletes the saved prior value and expiry record.
- A backup file lives in the Downloads folder, so it stays after the extension is removed. Delete the file when it is no longer needed.
- The mobile redirect record and the old-screen redirect record live in that tab's session storage, so it can stay until the tab closes even after the extension is removed. Mobile records older than 10 seconds and old-screen records older than 10 minutes are not used.
- Each item can be deleted any time as listed in section 2.

## 9. Security

- Only code inside the extension package runs. No remote code is downloaded or executed.
- All outside requests use HTTPS.
- Storage is Chrome's extension-only storage area. The extension adds no encryption of its own.

## 10. No affiliation

This extension is an independent tool. It is not affiliated with Naver, SOOP, Chzzk or YouTube.

## 11. Changes

When this policy changes, the effective date on this page is updated and the change is noted here.

- 2026-12-09: The YouTube player opens by default at the address that can use the YouTube sign-in (`www.youtube.com`) (may apply depending on third-party cookie settings; can be turned off; the Cafe document's origin is sent as the `origin` of `enablejsapi`; section 3). Added the quality cookie for SOOP best quality, its scope and how it is put back (sections 1, 2 and 8). Added the signals used to pause other players in the same post, and the request made when a Chzzk player is reopened to stop it (section 3). Stated that the quality cookie is put back only if the cookie the extension wrote is still there (sections 2 and 8).
- 2026-12-09 (0.7.6): Added the feature that opens old Cafe screen posts at the new-screen address and its short redirect record (sections 2, 3 and 8). Stated that Popular posts, member profile and My activity lists, and the old-screen Cafe home widgets, also read the like status once, using the post IDs on screen (section 3). After the pre-release review, stated why the old-screen redirect record is used for up to 10 minutes (to stop a loop when a page comes back late), that turning on login relay re-requests only SOOP players never played, that background tabs open Cafe post addresses only, and that the privacy-enhanced YouTube player also receives the playlist ID (sections 2, 3 and 8).
If the extension starts handling new kinds of data, it will tell users inside the extension first.

## 12. Contact

kkaettnip@gmail.com
