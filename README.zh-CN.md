# Bookmark Sync (Gist)

[English](README.md) | 简体中文

[![Chrome 应用商店](https://img.shields.io/chrome-web-store/v/ailkkplmkhijocbbjoockdepkkmcahjl?label=Chrome%20Web%20Store)](https://chromewebstore.google.com/detail/bookmark-sync-gist/ailkkplmkhijocbbjoockdepkkmcahjl)
[![Microsoft Edge 加载项](https://img.shields.io/badge/dynamic/json?label=Edge%20Add-ons&prefix=v&query=$.version&url=https%3A%2F%2Fmicrosoftedge.microsoft.com%2Faddons%2Fgetproductdetailsbycrxid%2Fepmleklbdaaflggadibckfhjbhaelfob)](https://microsoftedge.microsoft.com/addons/detail/epmleklbdaaflggadibckfhjbhaelfob)
[![Firefox 附加组件](https://img.shields.io/amo/v/bookmark-sync-gist?label=Firefox%20Add-ons)](https://addons.mozilla.org/en-US/firefox/addon/bookmark-sync-gist/)

一个通过私有 GitHub Gist 同步书签的极简浏览器扩展。

## 安装

- [Chrome 应用商店](https://chromewebstore.google.com/detail/bookmark-sync-gist/ailkkplmkhijocbbjoockdepkkmcahjl)
- [Microsoft Edge 加载项](https://microsoftedge.microsoft.com/addons/detail/epmleklbdaaflggadibckfhjbhaelfob)
- [Firefox 附加组件](https://addons.mozilla.org/en-US/firefox/addon/bookmark-sync-gist/)

## 使用

1. 创建拥有 Gists 写权限的 GitHub Token。
2. 创建私有 Gist。
3. 在扩展设置中填写 Token 和 Gist ID。
4. 在扩展弹窗中上传或下载书签。

书签固定存储在 `bookmarkhub.json`。下载会替换本地书签，请提前备份。

Fork 自 [dudor/BookmarkHub](https://github.com/dudor/BookmarkHub)，感谢 dudor！

详见 [LICENSE](LICENSE)。
