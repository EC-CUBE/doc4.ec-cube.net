---
layout: single
title: ECCUBE_AUTH_MAGIC の設定
keywords: install prod 本番環境 ECCUBE_AUTH_MAGIC auth_magic secret
tags: [quickstart, install, prod]
permalink: quickstart/auth_magic
folder: quickstart
description: EC-CUBE 4 の環境変数 ECCUBE_AUTH_MAGIC の役割と、本番環境で確認すべき点、値を変更するときの注意
---

## 対象バージョン

EC-CUBE 4.0 系 〜 4.3 系

## ECCUBE_AUTH_MAGIC とは

`ECCUBE_AUTH_MAGIC` は、サイトごとに固有の値を設定する秘密の文字列です。
Web インストーラーや `bin/console eccube:install` コマンドでインストールした場合は、32文字のランダムな値が自動で生成され、`.env` に書き込まれます。

EC-CUBE 本体では、主に次の用途で使われています。

| 用途 | 対象バージョン | 説明 |
|------|------------|------|
| パスワードのハッシュ化 | 4.0〜4.2<br>（4.3 は移行前のアカウントのみ） | 会員・管理者のパスワードを保存するときのハッシュ化に使われます。 |
| Symfony の秘密鍵（`framework.secret`） | 4.0〜4.3 | `/_fragment` の URL の署名や、ログイン状態の保持（Remember Me）の Cookie の署名に使われます。 |

`ECCUBE_AUTH_MAGIC` は、データベースのパスワードと同じく**第三者に知られてはいけない値**です。

## 危険な状態

次のいずれかに当てはまる場合は、第三者に値を知られているものとして扱ってください。

### 初期値のまま、または未設定

`ECCUBE_AUTH_MAGIC` を設定していない場合は、初期値の `<change.me>` が使われます。
インストーラーを使わずに環境を構築した場合（Docker イメージや `docker-compose.yml` をそのまま使った場合、データベースを手動で作成した場合など）は、初期値のまま運用されていることがあります。

### 公開されている値の使い回し

次のような値は、誰でも知ることができます。

- ドキュメントやブログ記事に設定例として載っている値
- 旧サイトや別のサイト（開発環境・ステージング環境を含む）と同じ値

### 外部に漏れている

次のような場所から、値が外部に漏れていることがあります。

- Git リポジトリ（公開リポジトリや、外部の協力会社と共有しているリポジトリ）にコミットされた `.env`
- 外部からアクセスできる場所に置かれた `.env` やバックアップファイル
- サポートや問い合わせのために送付した設定ファイル・ログ

## 確認方法

`ECCUBE_AUTH_MAGIC` が設定されている場所を確認し、値が次の条件を満たしていることを確認してください。

- `<change.me>` ではないこと
- ドキュメントの設定例の値や、他の環境の値と同じではないこと
- 十分な長さ（32文字以上）のランダムな文字列であること

`ECCUBE_AUTH_MAGIC` は、次のいずれかに設定されています。

- EC-CUBE のルートディレクトリの `.env`
- Webサーバーの設定ファイルや `.htaccess`（`SetEnv` などで設定している場合。[本番環境での .env ファイル利用](/quickstart/dotenv) を参照）

`.env` の場合は、次のコマンドで確認できます。

```bash
grep ECCUBE_AUTH_MAGIC .env
```

どこにも設定されていない場合や、行の先頭が `#` でコメントアウトされている場合は、初期値の `<change.me>` が使われています。

**Note:** 確認した値を、チャットやチケットなどにそのまま貼り付けないでください。
{: .notice--warning}

## 値を知られた場合に起きること

EC-CUBE 4.0〜4.3 では、初期設定で Symfony の fragments（ESI）機能が有効になっており、`/_fragment` エンドポイントが公開されています。
`/_fragment` へのリクエストは `ECCUBE_AUTH_MAGIC` を使った署名で保護されていますが、値を知っている第三者は正しい署名を作ることができます。
その結果、EC-CUBE 内部の処理を外部から呼び出され、管理機能の実行や任意のコードの実行につながるおそれがあります。

`/_fragment` は管理画面の URL の外にあるため、管理画面の URL の変更（`ECCUBE_ADMIN_ROUTE`）や IP アドレス制限（`ECCUBE_ADMIN_ALLOW_HOSTS`）では防げません。

対策として、fragments（ESI）機能を無効化してください。
無効化すれば、`ECCUBE_AUTH_MAGIC` の値を知られていても `/_fragment` エンドポイントは利用できなくなります。
手順は [fragments（ESI）機能の無効化](/quickstart/disable_fragments) を参照してください。

## 値を変更するときの注意

`ECCUBE_AUTH_MAGIC` はパスワードのハッシュ化に使われているため、稼働中のサイトで値を変更すると、会員・管理者がログインできなくなることがあります。

### 4.0〜4.2 の場合

値を変更すると、**すべての会員・管理者のパスワードで認証できなくなります。**

稼働中のサイトでは、値を変更するのではなく、[fragments（ESI）機能の無効化](/quickstart/disable_fragments) で対応してください。
値の変更は、新規構築やサイトのリプレイスのタイミングで行ってください。

### 4.3 の場合

4.3 では、パスワードのハッシュ化に `ECCUBE_AUTH_MAGIC` を使わない方式に変わりました。
新しく登録・変更したパスワードは、`ECCUBE_AUTH_MAGIC` の値に関係なく認証できます。

ただし、4.2 以前からバージョンアップしたサイトでは、バージョンアップ後に一度もログインしていない会員・管理者のパスワードは、`ECCUBE_AUTH_MAGIC` を使った古い方式のまま残っています。
古い方式のパスワードは、ログインしたときに新しい方式に置き換わります（仕組みは [4.2から4.3へのマイグレーション - パスワードのハッシュアルゴリズムの自動更新](/update-42-43#パスワードのハッシュアルゴリズムの自動更新) を参照）。
値を変更すると、古い方式のまま残っているアカウントはログインできなくなるため、パスワードの再設定が必要になります。

また、4.3 でも値を変更すると次の影響があります。

- ログイン状態の保持（Remember Me）が解除され、再ログインが必要になります。

### 新しい値の作り方

値は、推測できない十分な長さのランダムな文字列にしてください。
たとえば、次のコマンドで32文字のランダムな文字列を作成できます。

```bash
php -r 'echo bin2hex(random_bytes(16)), PHP_EOL;'
```

値を変更した後は、キャッシュを削除してください。

```bash
bin/console cache:clear --no-warmup
```

## 参考

- [本番環境での注意事項](/quickstart/cautions_of_prod)
- [fragments（ESI）機能の無効化](/quickstart/disable_fragments)
- [本番環境での .env ファイル利用](/quickstart/dotenv)
- [4.2から4.3へのマイグレーション](/update-42-43)
- [Symfony Documentation - secret](https://symfony.com/doc/current/reference/configuration/framework.html#secret)
