# 木曽路 日比谷別邸 LP（確認用・パスワード保護）

- 公開: https://lein-inc.github.io/kisoji-hibiya-lp/ （pw: kisoji-lp-2026）
- 生成元: `~/Desktop/claude_data/kisoji_hibiya_lp/site/`（`python3 build.py --preview` → `preview/index.html` を `src/index.html` にコピー）
- 暗号化: `STATICRYPT_PASSWORD="kisoji-lp-2026" npx -y staticrypt src/index.html -d . --short --remember 30 -t docs_src/password_template_mono_dark.html --template-title "木曽路 日比谷別邸 — LP 確認用" --template-instructions "パスワードを入力してください" --template-button "閲覧する" --template-placeholder "パスワード" --template-error "パスワードが違います" --template-toggle-show "パスワード表示" --template-toggle-hide "パスワード非表示" --template-remember "このブラウザで30日間記憶する"`
- 画像はすべて暗号化HTML内に base64 埋め込み（平文の写真は置かない）。言語切替は `?lang=ja|en|ko|zh-cn|zh-tw`

## v2（2026-12-07〜 修正依頼反映版）
- 公開: https://lein-inc.github.io/kisoji-hibiya-lp/v2/ （pw 同じ）
- 生成元: `~/Desktop/claude_data/kisoji_hibiya_lp/site_v2/`（`python3 build.py --preview` → `preview/index.html` を `src_v2/index.html` にコピー）
- 暗号化: 上のコマンドの `src/index.html -d .` を `src_v2/index.html -d v2` に、`--template-title` を "木曽路 日比谷別邸 — LP 確認用 v2" に変えて実行（v2/fonts/ は fonts/ のコピー）

## v3（2026-12-16〜 ドリンクメニュー30品・本撮影写真・地図差替え版）
- 公開: https://lein-inc.github.io/kisoji-hibiya-lp/v3/ （pw 同じ）
- 生成元: `~/Desktop/claude_data/kisoji_hibiya_lp/site_v3/`（`python3 build.py --preview` → `preview/index.html` を `src_v3/index.html` にコピー）
- 暗号化: v1 のコマンドの `src/index.html -d .` を `src_v3/index.html -d v3` に、`--template-title` を "木曽路 日比谷別邸 — LP 確認用 v3" に変えて実行（v3/fonts/ は fonts/ のコピー）

## v4（2026-12-17〜 修正依頼1 反映版：予約導線ページ内・年末年始注記・写真トリミング／差替え・ドリンク表記・定休日）
- 公開: https://lein-inc.github.io/kisoji-hibiya-lp/v4/ （pw 同じ）
- 生成元: `~/Desktop/claude_data/kisoji_hibiya_lp/site_v4/`（`python3 build.py --preview` → `preview/index.html` を `src_v4/index.html` にコピー）
- 暗号化: v1 のコマンドの `src/index.html -d .` を `src_v4/index.html -d v4` に、`--template-title` を "木曽路 日比谷別邸 — LP 確認用 v4" に変えて実行（v4/fonts/ は fonts/ のコピー）
