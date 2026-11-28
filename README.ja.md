# pgcheckout

[English](README.md) | 日本語

pgcheckout は、PostgreSQL 互換のサーバーの中で開発用のデータベースを複製し、git のブランチごとに 1 つずつ割り当てる CLI である。
複製を先に作っておき、要求が来たら名前を付け替えて渡すので、ブランチ用のデータベースは数十ミリ秒で手に入る。

## 動作する環境

接続文字列で届く PostgreSQL 互換のサーバーで動く。
PostgreSQL 18.7 と AlloyDB Omni 17.10 で結合テストを実行している。マネージドの AlloyDB 18.4 でも通ることを確かめた。
サーバー側に必要な権限は `CREATEDB` だけである。

複製の速さは、サーバーのバージョンとデータの置き場所で変わる。
1 GB のデータベースで計測した値を次に示す（各 1〜4 回の計測）。

| 環境 | 複製 | 名前の付け替え |
|---|---|---|
| PostgreSQL 18（macOS に直接インストール、APFS） | 43〜106 ミリ秒 | 0.12〜0.22 ミリ秒 |
| PostgreSQL 18（Docker、XFS のボリューム） | 43〜68 ミリ秒 | 0.54 ミリ秒 |
| PostgreSQL 18（Docker、既定の ext4） | 3.07 秒 | 未計測 |
| AlloyDB Omni 17（Docker、493 MB） | 0.95〜1.02 秒 | 0.8〜3.1 ミリ秒 |
| マネージドの AlloyDB 18.4（8 vCPU、1,029 MB） | 2.1〜3.4 秒 | 15 ミリ秒 |
| マネージドの AlloyDB 18.4（8 vCPU、4,706 MB） | 3.0〜4.6 秒 | 未計測 |

複製が遅い環境でも、プールに複製が残っていれば、待ち時間は名前の付け替えと接続の分だけになる。

## 使い始める

インストールする。バイナリは `$(go env GOPATH)/bin` に置かれるので、このディレクトリを `PATH` に入れておく。

```bash
go install github.com/toshi0607/pgcheckout/cmd/pgcheckout@latest
```

このリポジトリを手元に持っている場合は、代わりに `go install ./cmd/pgcheckout` でビルドできる。

管理用の接続先とベースの名前を環境変数で渡す。
管理用の接続先には、複製元でもブランチでもないデータベース（`postgres` など）を指定する。

```bash
export PGCHECKOUT_ADMIN_URL=postgres://dev@127.0.0.1:5432/postgres
```

```bash
export PGCHECKOUT_BASE=app
```

既存の開発用データベース `app_dev` を複製して、ベース `app` を作る。
ベースは接続を禁止した状態で保存され、`app_dev` はそのまま使える。

```bash
pgcheckout base create app --from app_dev
```

現在の git ブランチ用のデータベースを用意する。
何度実行しても、同じブランチには同じデータベースが返る。

```bash
pgcheckout ensure
```

```json
{"branch":"feat/login","database":"app__feat_login_d668f008","url":"postgres://dev@127.0.0.1:5432/app__feat_login_d668f008","created":true,"source":"pool","stale":false,"gen":1,"base_gen":1,"strategy":"file_copy_clone","elapsed_ms":2,"refill_requested":true}
```

`refill_requested: true` の場合、pgcheckout は結果を出力したあとにバックグラウンドでプールの補充プロセスを起動する。
起動に失敗すると標準エラーに `{"warning":{"code":"refill_failed","message":"..."}}` を出力し、終了コードは 0 のままとする。

使い捨てのサーバーで先に全体の流れを試すには、[examples/todo](examples/todo/README.ja.md) の手順を実行する。

## git のブランチ切り替えに連動させる

post-checkout フックを入れると、ブランチを切り替えるたびに接続先がファイルへ書き出される。

```bash
pgcheckout hook install --env-file .env.pgcheckout
```

`.env.pgcheckout` には `DATABASE_URL=...` の 1 行が書かれる。
フックは、リポジトリの `.git/hooks` に置く。`core.hooksPath` が指す共有のディレクトリには書き込まない。

フックが動くには、次の 2 つが要る。どちらが欠けても `git checkout` 自体は成功し、接続先のファイルは書き換わらない。

- `pgcheckout` が、git を実行する環境の `PATH` に在る。無い場合、フックは何も出力せずに終わる。
- `PGCHECKOUT_ADMIN_URL` が、git を実行する環境に設定されている。ベースの名前は `.pgcheckout.json` に書いてもよい。設定が無い場合、フックは標準エラーに失敗を出力して終わる。

書き出すファイルには、パスワードを含む接続文字列が入る。`.gitignore` に加えて、コミットしないようにする。

## ベースを更新する

マイグレーションなどでベースの内容を変えるときは、ベースを開いて変更し、閉じる。
閉じるとベースは新しい世代になり、ほかの世代から作ったプールが破棄される。

```bash
pgcheckout base open
```

```bash
pgcheckout base close
```

既存のブランチは作り直されない。ベースと世代が違うブランチには、`ensure` と `list` の出力で `stale: true` が付く。
作り直すときは `pgcheckout reset` を使う。

## コマンド

| コマンド | 動作 |
|---|---|
| `ensure [ブランチ]` | ブランチ用のデータベースを用意して接続先を返す |
| `dsn [ブランチ]` | 接続先を返す |
| `list` | ベース、ブランチ、プールの一覧 |
| `drop [ブランチ]` | ブランチを削除する。接続が残っていれば `--force` が要る |
| `reset [ブランチ]` | ブランチをベースの新しい複製に入れ替える。新しい複製が入るまで、古いデータベースは残る |
| `pool fill` / `pool status` / `pool drain` | プールの補充、状態、破棄 |
| `gc` | 期限切れのブランチと、ベースと世代が違うプールを削除する |
| `doctor` | サーバー、権限、ベースの状態を報告する |
| `base create` / `base adopt` / `base open` / `base close` | ベースの作成と更新 |
| `hook install` / `hook uninstall` | post-checkout フック |
| `mcp` | 標準入出力で MCP のサーバーとして動く |
| `help` | コマンド、フラグ、環境変数の一覧を JSON で返す |

ブランチ名を省くと、git の現在のブランチ名を使う。

## MCP サーバーとして使う

`pgcheckout mcp` は、標準入出力で MCP のサーバーとして動く。
MCP のクライアントには、コマンドを `pgcheckout`、引数を `mcp` として登録する。接続先とベースの名前は、環境変数で渡す。

```json
{
  "mcpServers": {
    "pgcheckout": {
      "command": "pgcheckout",
      "args": ["mcp"],
      "env": {
        "PGCHECKOUT_ADMIN_URL": "postgres://dev@127.0.0.1:5432/postgres",
        "PGCHECKOUT_BASE": "app"
      }
    }
  }
}
```

ツールは `doctor`、`list`、`pool_status`、`dsn`、`ensure`、`reset`、`drop`、`gc` の 8 つである。
ベースの操作、`pool fill`、`pool drain`、フックの操作は、ツールにしていない。

コマンドとして実行する場合との違いは、次の 3 つである。

- 結果の `url` にはパスワードを含めない。ツールの結果は会話の記録に残るためである。パスワードを含む接続先は、`ensure` と `reset` の `env_file` でファイルへ書き出す。
- `reset` と `drop` には、ブランチ名を必ず渡す。`ensure` と `dsn` はブランチ名を省略でき、その場合はサーバーの作業ディレクトリの現在のブランチを使う。
- 失敗は、`isError` を立てたツールの結果として返す。本文はコマンドの場合と同じ `{"error":{"code","message","hint"}}` である。

`initialize` で始める従来の手順と、2026-07-28 版の `server/discover` の手順の両方に応える。

## 設定

| 環境変数 | フラグ | 意味 |
|---|---|---|
| `PGCHECKOUT_ADMIN_URL` | `--admin-url` | 管理用データベースへの接続文字列 |
| `PGCHECKOUT_BASE` | `--base` | ベースの名前 |
| `PGCHECKOUT_POOL_SIZE` | `--pool-size` | プールの目標数（既定 2、0 で無効） |
| `PGCHECKOUT_STRATEGY` | `--strategy` | 複製の方式（既定 `auto`） |

秘密でない値は、リポジトリの `.pgcheckout.json` にも書ける。

```json
{"base": "app", "pool_size": 2}
```

`DATABASE_URL` は読まない。アプリケーション用の接続先に管理の SQL を実行する事故を避けるためである。

## 出力

標準出力には JSON のオブジェクトを 1 つだけ書く。
エラーは標準エラーに `{"error":{"code":"...","message":"...","hint":"..."}}` の形で書き、終了コードを 1（使い方の誤りは 2）にする。
入力を促す対話はしない。

## 削除の範囲

pgcheckout が削除するのは、データベースのコメントに pgcheckout の目印があり、指定したベースに属するブランチ、プール、複製途中のデータベースだけである。
ベースと管理用データベースは削除しない。
名前が規則に合っていても目印の無いデータベースは、`list` と `doctor` が `unmanaged` として報告するだけにする。

## 制限

- ブランチは同じサーバーの中の別のデータベースであり、CPU、メモリ、ロール、サーバーのバージョンを共有する。
- ブランチ同士のマージと差分は扱わない。
- AlloyDB Omni の Docker イメージは PostgreSQL 17 までなので、複製は容量に比例した時間がかかる。
- マネージドの AlloyDB 18.4 では、`file_copy_method` に指定できる値が `copy` だけなので、pgcheckout は通常の `FILE_COPY` で複製し、`doctor` は `file_copy` と報告する。複製には、約 2 秒に加えて、容量とともに増える時間がかかる。
- マネージドの AlloyDB 18.4 では、既定の方式のまま使う。`--strategy wal_log` を指定すると、複製元が共有バッファに読み込まれていない場合（`FILE_COPY` で作ったベースなど）に、1 GB の複製に 29〜40 秒かかった。読み込まれたあとは約 2 秒だった。`FILE_COPY` は、どちらの場合も約 2.5 秒だった。
- 同じベースを使う全員が、同じ管理用データベースを指定する必要がある。排他のロックが管理用データベースごとに独立しているためである。
- ベースの名前には `__` を含められず、末尾を `_` にもできない。
- 接続先の文字列にはパスワードが含まれる。出力やファイルの扱いに注意する。

## テスト

```bash
go test ./...
```

結合テストは、`CREATEDB` を持つロールの接続先を渡して実行する。

```bash
PGCHECKOUT_TEST_ADMIN_URL=postgres://dev@127.0.0.1:5432/postgres go test -tags integration ./...
```

設計は [DESIGN.ja.md](DESIGN.ja.md) にある。
