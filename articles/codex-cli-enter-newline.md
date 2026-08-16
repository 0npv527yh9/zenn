---
title: "Codex CLI で Enter で改行する"
emoji: "⌨️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Codex"]
published: true
---

## 概要

Codex CLI のキーバインドを変更し、`enter` で改行、`ctrl-enter` や `alt-enter` で送信できるようにします。

## 設定方法

`config.toml` に以下を追加します。

```toml
[tui.keymap.editor]
insert_newline = ["enter"]

[tui.keymap.composer]
submit = ["ctrl-enter", "alt-enter"] # どちらかでもいい
```

設定後、Codexを再起動すれば完了です。

## 動作確認環境

- Codex CLI: 0.147.0
- OS: Windows, macOS

OS やターミナルによっては、`ctrl-enter` や `alt-enter` がうまく動作しない場合があります。

また、macOS では `cmd-enter` は指定できませんでした。

## よくあるエラー

キー名はハイフン区切り (例: `ctrl+enter` ではなく、`ctrl-enter`) であることに注意です。

指定を間違えると起動時に次のエラーが発生します。

```text
Error loading config.toml: data did not match any variant of untagged enum KeybindingsSpec
in `tui.keymap.composer.submit`
```

参考: [Codexの設定リファレンス](https://learn.chatgpt.com/docs/config-file/config-reference)
