# Atom使い方

## Markdown
* リンク　`[ラベル](URL)`

## ショートカット
* cmdはctrlに読みかえれば良い

### チートシート
[Atom キーバインド チィトシィト - Qiita](http://qiita.com/clngn/items/c04d827537cb51f72044)

### 基本
* ctrl-shift-p　コマンドリスト
* 行コメント・コメントアウト Cmd+/
* インデント Cmd+] デインデント Cmd+[
* タブ移動 Cmd+Shift+[ Cmd+Shift+]
* オートコンプリート Ctrl+Space

* [AtomエディタGettingStartメモ](http://iinoizymemo.blogspot.jp/2014/09/atomgettingstart.html)

### お気に入り
* ctrl + r　シンボルに移動(日本語は化ける)
* ctrl + p　ファイルに移動？
* shift + alt + p　プロジェクトを開く
* 言語モード変更 Ctrl+Shift+l

* 検索
    * プロジェクト全体からファイル内検索　cmd-shift-f
    * プロジェクト全体からファイル名検索　cmd-t
    * 開いているファイルからファイル名検索　cmd-b

* Git
    * 変更がリポジトリに反映されていないファイルを検索　cmd-shift-B

* パネルの分割
    * 分割　cmd-k の後に 上下キー
    * 移動　cmd-k の後に cmd-上下キー
    * 閉じる　meta-w (cmd-w)

* ショートカットキー
    * ショートカットキーソルバー　cmd+.
    * ショートカットキー変更　https://github.com/k2works/atom_introduction

## タグジャンプ
* http://pikurusux.hatenablog.com/entry/2015/03/19/022051
* プロジェクトを横断的に検索する　**cmd-shift-r**
    * ただし事前にプロジェクト用のtags(もしくTAGS)ファイルを作成しておく必要があります。
    * これはcatgsをインストールして該当プロジェクトのルートディレクトリでコマンドラインから例えば`ctags -R src`と実行すれば作成されます。
    * ホームディレクトリ(~/.ctags)に.ctagsファイルを作成することでカスタマイズすることができます。
* cmd-alt-上キー　呼び出し元にジャンプ
* cmd-alt-下キー　宣言にジャンプ
* 上手く行ってない
    * `ctags -R --tag-relative=no src flash`
    * ``--totals=yes`
    * ``--verbose=yes`

------------------------------------

# 後で入れたいモノリスト


* linter-*

* regex-railroad-diagram

* editor-settings

* Sort Lines Package

## 色・見た目
* filetype-color

## その他
* term2
    * ctrl + alt + t　ターミナルを開く

------------------------------------

# 入れたものと簡易な使い方
## メソッド
* Symbols View　(デフォルト？)
    * ctrl-r　メソッド選択

* Symbols Tree View
    * ctrl-alt-o　表示/非表示

## 色・見た目
* highlight-column

* atom-color-highlight

* file-icons

## ミニマップ系
* minimap
* Minimap Find And Replace
* minimap-color-highlight


## プロジェクト(ディレクトリ)
* project-manager

## コーディング
* Docblockr
* incr
* string-looper

* autoclose-html　自動で閉じタグを入力してくれる。
* highlight-selected　ワードを選択すると同じワードをハイライト表示してくれる SublimeText のアレ。
* trailing-spaces　行末の空白をハイライトする。

## ctag関連
ずリスト
* atom-ctags　自動タグ追加、補完機能などの設定可  
　→　エラーが出てインストールできない；；
    * autocomplete-plus　依存パッケージ
* ctags-status　ステータスバーにファイル内パンく
* symbol-gen　手動タグ追加
    * alt-cmd-g　手動タグ追加

## その他
* save-session
