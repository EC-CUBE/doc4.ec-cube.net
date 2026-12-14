---
layout: single
title: fragments（ESI）機能の無効化
keywords: install prod 本番環境 fragments esi framework.yaml
tags: [quickstart, install, prod]
permalink: quickstart/disable_fragments
folder: quickstart
description: EC-CUBE 4.0〜4.3 の本番環境で、Symfony の fragments（ESI）機能を無効化する手順
---

## 対象バージョン

EC-CUBE 4.0 系 〜 4.3 系

## 概要

EC-CUBE 4.0〜4.3 では、`app/config/eccube/packages/framework.yaml` の初期設定で、Symfony の fragments（ESI）機能が有効になっています。

```yaml
framework:
    # ...
    esi: { enabled: true }
    fragments: { enabled: true }
```

fragments 機能を有効にすると、Symfony の `/_fragment` エンドポイントが公開されます。
EC-CUBE 本体の標準機能では fragments（ESI）機能を使用していません。ブロックの描画には `{% raw %}{{ render(path(...)) }}{% endraw %}` によるインライン描画を使用しており、`/_fragment` エンドポイントは不要です。

`/_fragment` エンドポイントは、`ECCUBE_AUTH_MAGIC` の値が第三者に推測・取得された場合に悪用されるおそれがあります。
不要な公開エンドポイントを減らすため、本番環境では fragments（ESI）機能を無効化することを推奨します。

## 設定方法

`app/config/eccube/packages/framework.yaml` の `esi` と `fragments` を `false` に変更します。

```diff
 framework:
     # ...
-    esi: { enabled: true }
-    fragments: { enabled: true }
+    esi: { enabled: false }
+    fragments: { enabled: false }
```

変更後、キャッシュを削除してください。

```bash
bin/console cache:clear --no-warmup
```

管理画面の「コンテンツ管理 > キャッシュ管理」からキャッシュを削除することもできます。

無効化した後も、ブロックの表示などは今までどおり動作します。

## 無効化してはいけないケース

独自のカスタマイズやプラグインで `render_esi()` / `render_hinclude()` を使用している場合、または HTTP キャッシュ（ESI）ゲートウェイと組み合わせて利用している場合は、`enabled: true` のままにしてください。
この場合は、次の「Webサーバー・WAF での遮断」で外部からの `/_fragment` へのアクセスを遮断してください。

## Webサーバー・WAF での遮断

fragments（ESI）機能をすぐに無効化できない場合の暫定対応や、無効化とあわせた多層防御として、Webサーバーや WAF で `/_fragment` へのアクセスを遮断できます。

### 遮断の対象とするパス

次のようなパスも EC-CUBE に届くため、`/_fragment` と完全一致させるのではなく、パスに `/_fragment` を**含む**リクエストを遮断してください。

- `/index.php/_fragment`（`index.php` を経由するパス）
- `/shop/_fragment` など（サブディレクトリに設置している場合）

### URLエンコードへの注意

Symfony は、パスを URL デコードしてから `/_fragment` かどうかを判定します。
そのため、`/%5Ffragment`（`_` をエンコード）や `/_%66ragment`（`f` をエンコード）のように、**一部の文字を URL エンコードしたパスでも `/_fragment` として処理されます。**

- **Apache / Nginx**：URL デコードした後のパスでルールを判定するため、以下の設定例でエンコードされたパスも遮断できます。
- **WAF・CDN・ロードバランサーなど**：受け取った URL の文字列のまま照合する製品では、エンコードされたパスがルールをすり抜けます。URL の正規化（デコード）を行ってから照合する設定になっているか確認してください。
  - 例：Cloudflare は、既定で有効な「URL 正規化（Normalize incoming URLs）」によりデコードしてから照合します。

### Apache（.htaccess）の設定例

EC-CUBE に同梱されている `.htaccess` の `RewriteEngine On` の直後に、次の2行を追加します。

```apache
    RewriteEngine On

    # /_fragment へのアクセスを遮断する
    RewriteCond %{REQUEST_URI} /_fragment
    RewriteRule ^ - [F]
```

### Nginx の設定例

`server` ブロックに次の `location` を追加します。
Nginx の正規表現 `location` は記述順に評価されるため、PHP を処理する `location ~ \.php` などより**前**に記述してください。後ろに記述すると、`/index.php/_fragment` が PHP の `location` で処理されてしまいます。

```nginx
location ~ /_fragment {
    return 403;
}
```

### 遮断の確認

設定後、次のいずれのパスにアクセスしても 403 Forbidden などのエラーになり、EC-CUBE の画面が表示されないことを確認してください。

```
https://<ショップのドメイン>/_fragment
https://<ショップのドメイン>/index.php/_fragment
https://<ショップのドメイン>/%5Ffragment
https://<ショップのドメイン>/index.php/%5Ffragment
```

あわせて、トップページや商品一覧など通常の画面が今までどおり表示されることも確認してください。

## ECCUBE_AUTH_MAGIC について

インストーラーを使わずに環境を構築した場合などは、`ECCUBE_AUTH_MAGIC` が初期値（`<change.me>`）のまま運用されていることがあります。
fragments（ESI）機能を無効化すれば、`ECCUBE_AUTH_MAGIC` が初期値のままでも `/_fragment` エンドポイントは利用できなくなります。
既存環境では、まず上記の手順で fragments（ESI）機能を無効化してください。

**Note:** 稼働中の環境で `ECCUBE_AUTH_MAGIC` を変更すると、パスワードのハッシュ化に使われている値が変わるため、会員・管理者がログインできなくなることがあります（4.0〜4.2 ではすべての会員・管理者）。
`ECCUBE_AUTH_MAGIC` の変更は、新規構築やサイトのリプレイスのタイミングで行ってください。
{: .notice--warning}

新規構築時は、`ECCUBE_AUTH_MAGIC` に環境ごとに推測されにくい固有の値を設定してください。
詳しくは [ECCUBE_AUTH_MAGIC の設定](/quickstart/auth_magic) を参照してください。

## 参考

- [EC-CUBE/ec-cube#7071 fix: ESI/fragments を既定で無効化する](https://github.com/EC-CUBE/ec-cube/pull/7071)
- [Symfony Documentation - Working with Edge Side Includes](https://symfony.com/doc/current/http_cache/esi.html)
- [Cloudflare Docs - URL normalization](https://developers.cloudflare.com/rules/normalization/)
