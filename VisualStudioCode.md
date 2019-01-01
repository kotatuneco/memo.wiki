# visual studio code メモ

***

## 参考URL

- https://qiita.com/12345/items/64f4372fbca041e949d0
- https://strtbox.hatenablog.com/entry/2018/09/25/062615 （cデバッグ）
- https://techacademy.jp/magazine/19316 (plot - シンプルなグラフ)

***

## 日本語化

- 拡張機能 - Japanese Language Pack for Visual Studio Codeをインストール
- コマンドを入力
    - command + shift + p
    - を押してコマンドパレット（入力欄）を開き、下記のように入力
        - `>configure display language`
    - `"locale":"ja"`
- 参考URL
    - https://qiita.com/ntkgcj/items/e77331932c7983dea830

***

## 連番入力(Insert Numbers)

- 拡張機能 - Insert Numbersをインストール
- 使い方
    - [CTRL] + [ALT] + n で表示
    - `%d:10:2` => 10進数表示, 初期値:10, +2ずつ
    - `%d:100:-1` => 10進数表示, 初期値:100, -1ずつ
    - `%08X:0:16` => 16進数表示, 初期値:00000000, +16ずつ

***

## Sublime keymap

- 拡張機能 - Sublime Text Keymap and Settings Importer
- 使い方
    - キーマップ

***

## アライメント(Code alignment)

- 拡張機能 - Code alignmentをインストール
- 使い方
    - `[CTRL] + [SHIFT] + ;` で表示
    - `=` => =を基準にアライメントを調整
    - `a` => aを基準にアライメントを調整

***

## [操作]行入れ替え

- 使い方
    - `[ALT] + [SHIFT] + ↑(or↓)` で入れ替え

***

## [操作]マルチカーソル

- 使い方
    - `[CTRL] + [ALT] + ↑(or↓)` でカーソル追加
    - `[CTRL] + d` で同じ言葉をカーソル追加
    - `複数行を選択している状態で、[CTRL] + [SHIFT] + l`

***

## [操作]カーソル行コピーペースト

- 使い方
    - `[CTRL] + [SHIFT] + d` でカーソル行をコピペ

***

## [操作]ファイル先頭(or末尾)へ移動

- 使い方
    - `[CTRL] + HOME` でファイル先頭へ移動
    - `[CTRL] + END` でファイル末尾へ移動

***

## [操作]カーソル行の下（上）に空行を挿入

- 使い方
    - `[CTRL] + ENTER` →カーソル行の下に空行
    - `[CTRL] + [SHIFT] + ENTER` →カーソル行の上に空行

***

## [操作]カーソル移動なしのPageUp/PageDown

- 使い方
    - `[ALT] + PageUp(orPageDown)` でカーソル移動なしの移動

***

## [操作]大文字・小文字の切り替え

- 使い方
    - `[CTRL] + k => [CTRL] + u` で大文字
    - `[CTRL] + k => [CTRL] + l` で小文字

***

