# mkChannelNotes プライバシーポリシー

最終更新日: 2026 年 12 月 27 日

[English follows Japanese.](#mkchannelnotes-privacy-policy)

mkChannelNotes（以下「本拡張機能」）は、配信のチャンネルごとにメモを残すためのブラウザー拡張機能です。本拡張機能は、利用者の情報を開発者や第三者に送信しません。

## 扱う情報と保存する場所

| 情報 | 保存する場所 |
|---|---|
| 利用者が登録したメモ、チャンネル（表示名、ハンドル、チャンネル ID）、グループ | `chrome.storage.sync` |
| 設定（メニューの表示に関する設定、挿入ボタンの設定、保存するファイル名の形式、見た目） | `chrome.storage.sync` |
| メニューの位置、大きさ、開閉の状態、メニューを隠しているかどうか、最後に開いていたメモのページ | `chrome.storage.local`（その端末だけ） |

- `chrome.storage.sync` のデータは、ブラウザーの同期機能がオンのとき、利用者自身の Google アカウント（Microsoft Edge では Microsoft アカウント）を通じて、利用者のほかの端末と同期されます。この同期はブラウザーの機能であり、開発者はデータを受け取りません。
- 本拡張機能は、YouTube、Twitch、ツイキャスのページで、今見ているチャンネルを判定するために、ページの URL とチャンネルへのリンクを読み取ります。読み取った情報は、利用者がチャンネルを登録したとき、またはメモを書いてチャンネルが自動で登録されたときにだけ保存します。
- メモ帳の挿入ボタンを押したときだけ、そのボタンに応じて、ページのタイトル、ページの URL、動画の再生位置や配信の開始時刻（YouTube のみ）を読み取り、メモに書き込みます。
- メモの中の時間を Ctrl を押しながらクリックしたとき（設定でオンにしたときだけ。YouTube のみ）は、動画の再生位置と配信の開始時刻を読み取り、見ている動画の再生位置を移します。読み取った情報は保存しません。
- メモのコピーのボタンを押したときは、メモの本文をクリップボードに書き込みます。テキストで保存のボタンを押したときは、メモの本文をファイルとして、利用者の端末にダウンロードします。
- エクスポートの機能で書き出したファイルと、テキストで保存したファイルは、利用者が選んだ場所に保存されるだけで、どこにも送信しません。

## 送信と共有

- 本拡張機能は、外部のサーバーと通信しません。
- アクセス解析、広告、トラッキングは使いません。
- 情報を販売したり、第三者と共有したりしません。

## 情報の削除

- メモ、チャンネル、グループは、編集画面からいつでも削除できます。
- 本拡張機能を削除すると、`chrome.storage.local` のデータは消えます。`chrome.storage.sync` のデータは、ブラウザーの同期の設定から削除できます。

## 権限

| 権限 | 使う目的 |
|---|---|
| `storage` | メモと設定を保存するため |
| `www.youtube.com`、`www.twitch.tv`、`twitcasting.tv` へのアクセス | 配信のページにメニューを表示し、今見ているチャンネルを判定するため |

## 変更

このポリシーを変更したときは、このページを更新し、最終更新日を改めます。

## サポート

本拡張機能は現状のまま無保証で提供し、個別のサポートは行いません。

---

# mkChannelNotes Privacy Policy

Last updated: December 27, 2026

mkChannelNotes ("the extension") is a browser extension for keeping notes for each streaming channel. The extension does not send any user information to the developer or to third parties.

## Information handled and where it is stored

| Information | Storage |
|---|---|
| Notes, channels (display name, handle, channel ID) and groups registered by the user | `chrome.storage.sync` |
| Settings (menu behavior, insert button settings, file name format for saved notes, and appearance) | `chrome.storage.sync` |
| Menu position, size, open/closed state, whether the menu is hidden, and the last opened note page | `chrome.storage.local` (this device only) |

- When browser sync is turned on, data in `chrome.storage.sync` is synced to the user's other devices through the user's own Google account (or Microsoft account in Microsoft Edge). This sync is a browser feature; the developer does not receive the data.
- On YouTube, Twitch and TwitCasting pages, the extension reads the page URL and channel links to identify the channel being viewed. This information is stored only when the user registers the channel, or when the channel is registered automatically because the user wrote a note.
- Only when the user presses an insert button in the notepad, the extension reads the page title, the page URL, or the video playback position or stream start time (YouTube only), depending on the button, and writes it into the note.
- When the user Ctrl+clicks a time in a note (only when turned on in the settings; YouTube only), the extension reads the video playback position and the stream start time and moves the playback position of the video being watched. This information is not stored.
- When the user presses the copy button, the note text is written to the clipboard. When the user presses the save-as-text button, the note text is downloaded as a file to the user's device.
- Files created with the export feature or the save-as-text button are saved only to a location the user chooses and are not sent anywhere.

## Transmission and sharing

- The extension does not communicate with any external server.
- The extension does not use analytics, advertising, or tracking.
- The extension does not sell information or share it with third parties.

## Deleting information

- Notes, channels and groups can be deleted at any time in the editor.
- Removing the extension deletes the data in `chrome.storage.local`. Data in `chrome.storage.sync` can be deleted from the browser's sync settings.

## Permissions

| Permission | Purpose |
|---|---|
| `storage` | To save notes and settings |
| Access to `www.youtube.com`, `www.twitch.tv` and `twitcasting.tv` | To show the menu on stream pages and identify the channel being viewed |

## Changes

If this policy changes, this page will be updated along with the "Last updated" date.

## Support

The extension is provided "as is", without warranty of any kind, and no individual support is provided.
