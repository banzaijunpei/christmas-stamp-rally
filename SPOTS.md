# 全8スポットとスタンプ取得パラメータ

公開URLを `https://<ユーザー名>.github.io/<リポジトリ名>/index.html` とした場合の形式です。

| No. | 絵文字 | スポット名 | 取得パラメータ（URL形式QR） | 取得URLの例 | テキストコード |
|---|---|---|---|---|---|
| 1 | 🎂 | ケーキ | `?stamp=1` | `https://<ユーザー名>.github.io/<リポジトリ名>/index.html?stamp=1` | `CHRISTMAS-STAMP-1` |
| 2 | 🍗 | チキン | `?stamp=2` | `https://<ユーザー名>.github.io/<リポジトリ名>/index.html?stamp=2` | `CHRISTMAS-STAMP-2` |
| 3 | 🦌 | トナカイ | `?stamp=3` | `https://<ユーザー名>.github.io/<リポジトリ名>/index.html?stamp=3` | `CHRISTMAS-STAMP-3` |
| 4 | 🎅 | サンタ | `?stamp=4` | `https://<ユーザー名>.github.io/<リポジトリ名>/index.html?stamp=4` | `CHRISTMAS-STAMP-4` |
| 5 | 🎄 | クリスマスツリー | `?stamp=5` | `https://<ユーザー名>.github.io/<リポジトリ名>/index.html?stamp=5` | `CHRISTMAS-STAMP-5` |
| 6 | 🎁 | プレゼント | `?stamp=6` | `https://<ユーザー名>.github.io/<リポジトリ名>/index.html?stamp=6` | `CHRISTMAS-STAMP-6` |
| 7 | ⛄ | 雪だるま | `?stamp=7` | `https://<ユーザー名>.github.io/<リポジトリ名>/index.html?stamp=7` | `CHRISTMAS-STAMP-7` |
| 8 | 🧦 | くつした | `?stamp=8` | `https://<ユーザー名>.github.io/<リポジトリ名>/index.html?stamp=8` | `CHRISTMAS-STAMP-8` |

## 取得方式（3通り）

1. **URL形式QR（主方式・元の操作方法）**: スマホの標準カメラでQRを読み取る → 取得URLが開き、自動でスタンプが付き、取得後はパラメータなしの通常URLに戻ります。
2. **テキストコードQR**: ページ内のカメラで読み取る専用QRです（スマホの標準カメラでは開けません）。
3. **コード手入力**: ページ内の入力欄にテキストコードを入力すると取得できます。短い形式 `STAMP-1` や数字のみでも入力できます。

## 保存仕様

- 保存先: ブラウザの localStorage（キー: `christmas-stamp-rally-v2`、取得時刻を含む）
- 同じスタンプの重複取得は防止されます（「取得済みです」と表示され、カウントは増えません）。
- 8つ全部集めるとコンプリート画面（完成演出）が表示されます。
- リセットは確認ダイアログ付きです。
