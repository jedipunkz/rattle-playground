# rattle-playground

Anthropic が 2026-12-17 に research preview として公開した [Rattle](https://github.com/anthropics/rattle)（Rust に似た依存型言語）を試すリポジトリ。Rattle 本体は `rattle/` に submodule として置き、commit `3237c1496`（Initial release）に固定している。

| ディレクトリ | 内容 |
|---|---|
| [`hello`](./hello) | `#![dialect(Rust)]` で書いた普通のプログラム。契約も証明も無しで、未定義動作が無いことだけを証明する |
| [`bounds`](./bounds) | `requires` / `ensures` の契約と AnTT の証明の最小例（`max`, `clamp`, `add`） |
| [`sift`](./sift) | ループ不変条件と measure の例。Rattle 公式の `skills/rattle/SKILL.md` にある例をそのまま使っている |

## 必要なもの

公式 README（`rattle/rattle/README.md`）による。

- x86-64 Linux
- Bazel 9.3.1（`.bazelversion`。bazelisk を推奨）
- rustup、Bash 4.4 以上、coreutils 8.31 以上、ネットワーク接続
- コンパイラの bootstrap に 12 コアで 4〜6 時間、メモリ 32 GiB

## 使い方

1. submodule を取得する。

   ```sh
   git submodule update --init --depth 1
   ```

2. コンパイラを bootstrap する。成果物は `rattle/rattle/build/rattle`。

   ```sh
   (cd rattle/antt && rustup target add x86_64-unknown-linux-musl)
   (cd rattle/rattle && ./bootstrap.sh)
   ```

3. build する。Rattle では build が検証を兼ね、証明が通らなければ build が失敗する。

   ```sh
   bazel build //...
   bazel run //hello
   ```

4. 証明を書いている間は `.dev` を使う。変更箇所だけを再チェックし、残っている goal を表示する。

   ```sh
   bazel run //bounds:bounds.dev
   ```

## 注意

- Rattle は research preview で、セキュリティ監査を受けていない。本番利用は不可と公式に明記されている。
- このリポジトリのコードは、まだ Rattle のコンパイラで検証していない。
