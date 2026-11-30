# 木曽路 日比谷別邸 LP（確認用・パスワード保護）

- 公開: https://lein-inc.github.io/kisoji-hibiya-lp/ （pw: kisoji-lp-2026）
- 生成元: `~/Desktop/claude_data/kisoji_hibiya_lp/site/`（`python3 build.py --preview` → `preview/index.html` を `src/index.html` にコピー）
- 暗号化: `STATICRYPT_PASSWORD="kisoji-lp-2026" npx -y staticrypt src/index.html -d . --short --remember 30 -t docs_src/password_template_mono_dark.html --template-title "木曽路 日比谷別邸 — LP 確認用" --template-instructions "パスワードを入力してください" --template-button "閲覧する" --template-placeholder "パスワード" --template-error "パスワードが違います" --template-toggle-show "パスワード表示" --template-toggle-hide "パスワード非表示" --template-remember "このブラウザで30日間記憶する"`
- 画像はすべて暗号化HTML内に base64 埋め込み（平文の写真は置かない）。言語切替は `?lang=ja|en|ko|zh-cn|zh-tw`
