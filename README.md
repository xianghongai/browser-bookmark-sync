# Bookmark Sync (Gist)

English | [简体中文](README.zh-CN.md)

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/ailkkplmkhijocbbjoockdepkkmcahjl?label=Chrome%20Web%20Store)](https://chromewebstore.google.com/detail/bookmark-sync-gist/ailkkplmkhijocbbjoockdepkkmcahjl)
[![Microsoft Edge Add-ons](https://img.shields.io/badge/dynamic/json?label=Edge%20Add-ons&prefix=v&query=$.version&url=https%3A%2F%2Fmicrosoftedge.microsoft.com%2Faddons%2Fgetproductdetailsbycrxid%2Fepmleklbdaaflggadibckfhjbhaelfob)](https://microsoftedge.microsoft.com/addons/detail/epmleklbdaaflggadibckfhjbhaelfob)
[![Firefox Add-ons](https://img.shields.io/amo/v/bookmark-sync-gist?label=Firefox%20Add-ons)](https://addons.mozilla.org/en-US/firefox/addon/bookmark-sync-gist/)

A minimal browser extension for syncing bookmarks through a private GitHub Gist.

## Install

- [Chrome Web Store](https://chromewebstore.google.com/detail/bookmark-sync-gist/ailkkplmkhijocbbjoockdepkkmcahjl)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/epmleklbdaaflggadibckfhjbhaelfob)
- [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/bookmark-sync-gist/)

## Usage

1. Create a GitHub Token with Gists write permission.
2. Create a private Gist.
3. Enter the Token and Gist ID in the extension settings.
4. Upload or download bookmarks from the popup.

Bookmarks are stored in `bookmarkhub.json`. Downloading replaces local bookmarks, so keep a backup.

Forked from [dudor/BookmarkHub](https://github.com/dudor/BookmarkHub) — thanks dudor!

See [LICENSE](LICENSE).
