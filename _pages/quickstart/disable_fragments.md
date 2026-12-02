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

## ECCUBE_AUTH_MAGIC について

インストーラーを使わずに環境を構築した場合などは、`ECCUBE_AUTH_MAGIC` が初期値（`<change.me>`）のまま運用されていることがあります。
fragments（ESI）機能を無効化すれば、`ECCUBE_AUTH_MAGIC` が初期値のままでも `/_fragment` エンドポイントは利用できなくなります。
既存環境では、まず上記の手順で fragments（ESI）機能を無効化してください。

**Note:** 稼働中の環境で `ECCUBE_AUTH_MAGIC` を変更すると、パスワードのハッシュ化に使われている値が変わるため、すべての会員・管理者のパスワードで認証できなくなります。
`ECCUBE_AUTH_MAGIC` の変更は、新規構築やサイトのリプレイスのタイミングで行ってください。
{: .notice--warning}

新規構築時は、`ECCUBE_AUTH_MAGIC` に環境ごとに推測されにくい固有の値を設定してください。
設定方法は [本番環境での .env ファイル利用](/quickstart/dotenv) を参照してください。

## 参考

- [EC-CUBE/ec-cube#7071 fix: ESI/fragments を既定で無効化する](https://github.com/EC-CUBE/ec-cube/pull/7071)
- [Symfony Documentation - Working with Edge Side Includes](https://symfony.com/doc/current/http_cache/esi.html)
