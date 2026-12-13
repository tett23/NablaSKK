# NablaSKK 仕様

利用者・組み込み側から見える NablaSKK の仕様。main で常に最新に保つ
([ADR 0001](adr/0001-adopt-global-working-rules.md))。判断の経緯は `docs/adr/`(ADR 導入前は `docs/decisions.md`)を
参照する。ここに書いた内容と実装が食い違う場合は、どちらかを直す。

## 1. 位置づけ

- [AquaSKK](https://github.com/codefirst/aquaskk) の入力エンジンの Rust 移植と、
  それを使う macOS 入力メソッド(InputMethodKit)・設定アプリ・skkserv・skk-cli。
- エンジンの挙動は本家に合わせる。本家の受け入れテスト(400 ケース)と全一致する。
  本家と意図的に変えた点は `docs/decisions.md` と以後の ADR に記録する。
- 外部クレート依存なし。ライセンスは GPL-2.0-or-later。

## 2. 対応環境

- macOS 12 以降(入力メソッド・設定アプリ)。arm64 / x86_64 のユニバーサル版を配布。
- skkserv・skk-cli は macOS と Linux(x86_64)。

## 3. 入力

- 入力モード: ひらがな / カタカナ / 半角カナ / 英数(ASCII)/ 全角英数。
- macOS 版の入力ソースは 1 つだけ(本家の「AquaSKK 統合」に当たる)で、入力モードは IME の中で
  切り替える。本家の入力モードごとの入力ソース(「ひらかな」「カタカナ」「半角カナ」
  「全角英数」「ASCII」、互換入力メニュー)はサポートしない。エンジンの入力モードの扱いと、
  外からモードを読み書きする API(`skk_session_set_input_mode` など)は、ほかのホストのために
  残す([ADR 0014](adr/0014-app-and-input-menu-icons.md))。
- 入力メニューのアイコンは ∇ の単色(テンプレート画像、`MenuIcon.tiff`)で、メニューバーの
  明暗に合わせて macOS が色を付ける([ADR 0014](adr/0014-app-and-input-menu-icons.md))。
- キー操作は本家の `keymap.conf`(`data/keymap.conf`)に従う。主なもの:
  Ctrl-J でかなモード、`l` で英数、`L` で全角英数、`q` でひらがな⇔カタカナ、
  Ctrl-Q で半角カナ、`/` で abbrev、大文字で▽変換開始、スペース / `x` で候補送り・戻し、
  Enter / Ctrl-J で確定、Ctrl-G / Esc で取り消し、`X` で候補の削除、Ctrl-/ で確定の取り消し。
- ローマ字かな変換は本家の `kana-rule.conf`(`data/kana-rule.utf8.conf`)に従う。
- 本家の補助ルールを選べる([ADR 0003](adr/0003-select-azik-or-act-input-style.md))。入力方式は標準 / AZIK(JIS 配列)/
  AZIK(US 配列)/ ACT から一つ。これと独立に、記号入力(yakumono-ippai、
  `z1` → ○ など)と旧かな(old-kana、`wi` → ゐ など)を足せる。ルールとキーマップ差分は
  本家の `data/` のファイル(EUC-JP)をアプリに同梱して使う。
  - ローマ字ルールの積み順: 組み込み → 入力方式 → 記号入力 → 旧かな → 句読点の設定 →
    ユーザー定義(`kana-rule.conf`)。後のものが勝つ。
  - キーマップの積み順: 組み込み → 入力方式の差分(AZIK は `azik.conf`、ACT は `act.conf`。
    既存の割り当てに重ねる)→ ユーザーの上書き(`keymap.conf`)。
  - AZIK ではひらがな⇔カタカナが keycode 0x21(JIS の `@`、US の `[`)、ACT では `\` に移る。
- 候補は最初の 4 件(`settings.conf` の `max_count_of_inline_candidates`)をインラインで ▼ 表示し、以降はマークテキスト内に
  `【a:候補 s:候補 …】(ページ/総ページ)` の形で 7 件ずつ並べる。a/s/d/f/j/k/l で選ぶ。
- 単語登録は再帰的に行える。登録中は Ctrl-Y と Cmd-V で貼り付けられる
  (改行は除く)。Cmd-V はアプリがメニューのショートカットとして先に処理すると
  IME に届かない(Chrome など)。
- 別のアプリ(bundle id 単位)に切り替えると入力中の文字は確定され、モードは
  ひらがなに戻る。ただし、そのアプリで最後に英数モードだった場合は英数に戻す。
- IME が文字を出さずに処理したキーを、アプリが自分でも処理してしまう問題への
  対策がある(Ghostty はすべてのキー、Chromium 系は Ctrl 付きのキー)。
  VSCode(Insiders、VSCodium を含む)は、IME が 1 キーで確定した文字(`a` → `あ`)
  もキーのまま受け取るので、確定する文字をいったんマークテキストにしてから確定する。
  文字を出さずに処理したキーは、ゼロ幅スペースをマークテキストにして隠し(キャレットは
  ゼロ幅スペースの後ろ)、後で空の文字列で置き換える([ADR 0010](adr/0010-vscode-key-handling.md)、
  [ADR 0011](adr/0011-correct-adr-0010-unverified-causes.md))。VSCode がなぜキーのまま
  受け取るのかは、実機で確かめていない([ADR 0010](adr/0010-vscode-key-handling.md) の仮説は推測のまま)。

## 4. 辞書

### 4.1 dictionaries.conf

`~/Library/Application Support/NablaSKK/dictionaries.conf`。初回起動時に生成し、
AquaSKK の `SKK-JISYO.L` があればそれを使う。1 行に「タイプ 場所」、上から順に検索する。
行頭の `-` は無効、`#` はコメント。

| タイプ | 内容 | 場所 |
|---|---|---|
| 0 | SKK 辞書(EUC-JP / UTF-8 自動判別) | ファイルのパス |
| 1 | 自動ダウンロード | `host url 保存先パス` |
| 2 | skkserv(EUC-JP) | `host:port` |
| 4 | プログラム実行変換(today, now, `=式`, `jdate:` など) | 不要 |
| 5 | SKK 辞書(UTF-8 固定) | ファイルのパス |
| 6 | skkserv(UTF-8、NablaSKK 独自) | `host:port` |

- 自動判別は先頭行の `coding:` クッキー、なければ内容が UTF-8 として正しいかで決める。
- 設定アプリから追加した辞書は `dictionaries/` にコピーし、そのパスを書く。
  同名のファイルは上書きし、同じパスのエントリがあれば有効化するだけにする。
- 変更は即保存され、IME は次にアクティブになったとき(mtime の変化)に読み直す。
- 候補が `(concat "...")` の形で、引数が文字列だけのときは、連結した文字列を表示して
  確定する(`ao /(concat "and\057or")/` → `and/or`)。8 進(`\057`)、`\n`、`\t`、
  `\uXXXX`、`\UXXXXXXXX` のエスケープを解釈し、ほかの式はそのまま表示する。
  ユーザー辞書には式の形のまま学習する([ADR 0012](adr/0012-evaluate-concat-candidates.md))。

### 4.2 skkserv

`settings.conf` の `skkserv*` で設定したサーバーは、`dictionaries.conf` の
すべての辞書のあとに問い合わせる(ローカル辞書が優先)。

### 4.3 ユーザー辞書

`~/Library/Application Support/NablaSKK/skk-jisyo`(UTF-8、既存ファイルは
エンコーディングを保つ)。変換の確定で学習する。設定アプリで見出し語の検索・
追加・削除、候補の追加・並べ替え・注釈の編集ができる。IME 側に未保存の学習が
ある場合はそちらを優先する。

## 5. 設定ファイル

すべて `~/Library/Application Support/NablaSKK/` にあり、IME は mtime を見て
次にアクティブになったときに読み直す。

設定ファイルとユーザー辞書(`skk-jisyo`)、自動更新辞書の置き場所はシンボリックリンクに
してよい(home-manager などで dotfiles から置く使い方)。保存するときは、リンクを
すべてたどった先のファイルを atomic に置き換え、リンクはそのまま残す。リンク先が
書けないときは保存を失敗させ(設定アプリはページにエラーを出す)、リンクを通常の
ファイルで置き換えない。変更の検知(mtime)もリンク先のファイルで行う
([ADR 0021](adr/0021-keep-symlinked-config-files.md))。本家はリンクを置き換える。

### 5.1 settings.conf(`key=value`)

| キー | 値 | 既定 | 内容 |
|---|---|---|---|
| `input_style` | `standard` / `azik` / `azik_us` / `act` | `standard` | 入力方式(補助ルール)。未知の値は `standard` |
| `yakumono_ippai` | `on` / `off` | `off` | 記号入力(SKK日本語入力FEP/Egg 互換) |
| `old_kana` | `on` / `off` | `off` | 旧かな(ゐ・ゑ・くゎ・ぐゎ) |
| `comma` | `japanese` / `fullwidth` | `japanese` | `,` を `、` / `，` にする。`fullwidth` ではユーザー定義のルールの出力の `、` も `，` にする |
| `period` | `japanese` / `fullwidth` | `japanese` | `.` を `。` / `．` にする。`fullwidth` ではユーザー定義のルールの出力の `。` も `．` にする |
| `suggest` | `on` / `off` | `off` | ▽入力中に、読みで始まる見出し語を一覧する(TAB で補完) |
| `suggest_count` | 1〜20 | 5 | 一覧する件数 |
| `completion_extended` | `on` / `off` | `on` | 補完・サジェストにシステム辞書も使う(off はユーザー辞書のみ) |
| `annotation` | `on` / `off` | `off` | 候補選択中に、辞書の注釈(`語;注釈` の注釈)をカーソルの下に出す |
| `suppress_newline_on_commit` | `on` / `off` | `on` | Enter で確定したとき、Enter をアプリに渡さない([ADR 0027](adr/0027-engine-options-in-preferences.md)) |
| `inline_backspace_implies_commit` | `on` / `off` | `off` | ▼ でインラインの候補を選んでいるときの BS で確定する(off は前の候補に戻る) |
| `delete_okuri_when_quit` | `on` / `off` | `on` | 送りありの ▼ を取り消したとき、送り仮名を消して ▽ に戻る(off は送り仮名を読みに残す) |
| `handle_recursive_entry_as_okuri` | `on` / `off` | `off` | ▽ の読みの入力中に `Q` を押すと送り仮名を始める(off は読みを確定する) |
| `display_shortest_match` | `on` / `off` | `off` | ローマ字の入力の途中で最短の一致を表示する(`n` を `ん`) |
| `use_numeric_conversion` | `on` / `off` | `on` | 数値変換(`#0`〜`#9` を使う見出し語) |
| `max_count_of_inline_candidates` | 0〜100 | 4 | ▼ でインラインに表示する候補の数。範囲の外は範囲に収める |
| `minimum_completion_length` | 0〜15 | 0 | 読みがこの文字数より短いとき、この文字数以下の見出し語を補完(TAB とサジェスト)から外す |
| `skkserv` | `on` / `off` | `off` | skkserv を使う |
| `skkserv_host` | ホスト名 | `localhost` | |
| `skkserv_port` | 1〜65535 | 1178 | |
| `skkserv_encoding` | `euc-jp` / `utf-8` | `euc-jp` | |

### 5.2 keymap.conf

組み込みの keymap.conf に対する差分。1 行に「シンボル キー」(keymap.conf の書式)。
各行は、そのシンボルに割り当てられたキーをすべて外してから登録する。
設定アプリの「キー」ページで編集する。`SKK_PASTE` と内部属性は対象外。

本家に無い操作として `SwitchToAsciiIfIdle`(「英数モードへ (入力中は何もしない)」)がある。
既定のキーは無い(組み込みの keymap.conf に行が無い)。入力中(単語登録中、または入力中の
文字がある)なら何もせず、状態も入力中の文字も変えずに、キーを処理したことにする。入力中で
なければ英数モードにする。英数モードではキーを処理しない(アプリに届く)。`SwitchToAscii`
(`l`)が ▽ の読みを確定して英数モードにする本家の動きは変えない。Esc に続けて送るキー
(Karabiner の F19 など)に割り当て、▼ で Esc を押して ▽ に戻ったときに読みが確定しないように
するためのもの([ADR 0022](adr/0022-switch-to-ascii-if-idle.md))。

sticky shift(`StickyKey`、本家の属性)も「キー」ページで割り当てられる。既定のキーは無い
(本家と同じく、組み込みの keymap.conf に行が無い)。割り当てたキーは、かなモードで ▽ を始め、
▽ の読みの入力中に送り仮名を始める。▽ の読みが空のときにもう一度押すと、そのキーの文字を
ローマ字かなルールで入れる。ローマ字かなルールより先に効く([ADR 0025](adr/0025-sticky-shift-in-preferences.md))。

### 5.3 kana-rule.conf

ユーザー定義のローマ字かなルール(例: `fj` → `、`)。1 行に
「入力,ひらがな,カタカナ,半角カナ」(UTF-8、`,` は `&comma;`、空白は `&space;`、
行頭の `#` は `&sharp;`)。組み込みルール → 句読点の設定 → このファイルの順に
重ねる。設定アプリの「ローマ字」ページで編集し、次のルールは保存しない
(比較は、組み込みに選んでいる補助ルールを重ねた表に対して行う)。

- 入力キーが空、空白・全角・大文字を含む、9 文字以上、`q` `l` `/` で始まる
- 出力に `&abbrev;` と文字が混ざっている
- 組み込みや先に追加したルールと同一、または入力キーが衝突する
- 最後のキーで確定している既存ルールを延長する(`ka.` で `ka` が待つようになる)

出力の `、` `。` は句読点の設定に従う。読点・句点が全角(`comma=fullwidth`、
`period=fullwidth`)のとき、エンジンに渡す前に、ひらがな・カタカナの出力の `、` `。` を
`，` `．` に、半角カナの出力の `､` `｡` を `,` `.` にする(`,` `.` を全角にするルールと同じ対応)。
出力のどこにあっても置き換える。ファイルと設定アプリの表示は書いたとおりのまま。組み込みや
補助ルールの出力は置き換えない([ADR 0019](adr/0019-user-rules-follow-punctuation-settings.md))。

出力の欄の全体が `&abbrev;` のルールは、文字を入れずに abbrev モードに入る(本家に無い
NablaSKK 独自の書き方。例: `jl,&abbrev;,&abbrev;,&abbrev;`)。かなモード(ひらがな・カタカナ・
半角カナ)で入力中でないとき(単語登録の入力欄を含む)に、`EnterAbbrev`(`/`)を押したのと
同じ状態になる。▽ の読みや送り仮名の入力中に打ったときは何もしない(何も入らず、状態も
変えない)。`&abbrev;` が文字と混ざった出力(`あ&abbrev;` など)は文字列のまま読み、設定アプリでは
「&abbrev; は出力にそれだけを書いてください」として保存しない。エンジンは読み込むときに
私用領域の文字 U+F8FE に置き換えて運ぶ([ADR 0026](adr/0026-enter-abbrev-from-kana-rule.md))。

## 6. 設定アプリ

入力メニューの「NablaSKK の設定...」で開く。アイコンは紺の地に金色の ∇(`AppIcon.icns`、
[ADR 0014](adr/0014-app-and-input-menu-icons.md)。元の絵は `macos/icons/` の SVG で、`macos/make-icons.sh` が `sips` で
画像にする。[ADR 0015](adr/0015-render-icons-with-sips.md))。左のサイドバーでページを選ぶ
(最後に開いたページを覚える)。ページを選ぶとサイドバーにキーボードのフォーカスが移り、
↑↓ キーで前後のページへ移れる(端では止まる。[ADR 0007](adr/0007-preferences-accessibility-followups.md))。
サイドバーの一番下に、設定アプリのバージョンとビルドしたコミットを
`NablaSKK 1.2.0 (8128940)` の形で表示する(コミットは `macos/build-app.sh` が両方の
`Info.plist` の `NablaSKKCommit` に書く。未コミットの変更があれば末尾に `+`)。選択して
コピーでき、VoiceOver では「バージョン 1.2.0、コミット 8128940」と読む
([ADR 0013](adr/0013-show-version-in-preferences.md))。

アクセシビリティ([ADR 0006](adr/0006-preferences-accessibility-fixes.md)): アイコンだけのボタンや名前のない部品には日本語の
読み上げラベルを付ける。注意・エラー・補足の文字は、ライト・ダークの両方で背景との
コントラスト比 4.5:1 以上の色にする。誤りは色とツールチップだけでなく文でも示す。
一覧の中の入力欄は 1 回のクリックで入力できる。一覧の行は、行の空いたところか名前の
クリック、または「{名前}を選択」ボタン(フルキーボードアクセス・VoiceOver)で選ぶ。
無効にした辞書は名前の後ろに「(無効)」と書き、補足の色で表示する。「キー」ページで
上書きしたキーは、欄の下に既定のキーを表示する([ADR 0007](adr/0007-preferences-accessibility-followups.md))。

| ページ | 内容 |
|---|---|
| 辞書 | `dictionaries.conf` の編集(ファイルのドラッグ&ドロップで追加、有効 / 無効、行の先頭のつまみのドラッグか ↑↓ ボタンで並べ替え、名前・種類・場所。見つからないファイルは欄の下に文で示す) |
| ユーザー辞書 | ユーザー辞書の編集(候補はつまみのドラッグか ↑↓ ボタンで並べ替え) |
| skkserv | 有効 / ホスト / ポート / 文字コード |
| 入力 | 句読点、サジェスト(補完から外す見出し語の長さを含む)、注釈 |
| 変換 | 本家の設定画面の変換の設定: 確定と取り消し、送り仮名、数値変換とインラインの候補の数、ローマ字の最短一致の表示([ADR 0027](adr/0027-engine-options-in-preferences.md)) |
| ローマ字 | 入力方式(標準 / AZIK / ACT)・記号入力・旧かなの選択、ユーザー定義ルールの編集、組み込みと補助ルールの記号ルール(読み取り専用) |
| キー | キーバインドの変更 |

## 7. FFI(nablaskk-ffi)

C ABI。正は `crates/nablaskk-ffi/include/nablaskk.h`、Swift ラッパーは
`swift/SKKSession.swift`。

- 文字列は NUL 終端 UTF-8。Rust が返した `char*` は `skk_string_free` で解放する。
- セッションはスレッド非対応。同じスレッド(macOS では main thread)から呼ぶ。
- 機能: セッションの作成・破棄、辞書の追加・全消去、キー入力、確定文字列・
  マークテキスト・カーソル位置・入力モードの取得と設定、確定・取り消し・保存、
  ユーザー辞書の再読み込み、候補ウィンドウ・注釈・サジェストの取得、
  かなルールとキーマップの差し替え、エンジンオプション(`SKK_OPTION_*`)。

## 8. skkserv / skk-cli

- skkserv: skkserv プロトコル(既定ポート 1178、EUC-JP)の辞書サーバー。
  辞書のエンコーディングは自動判別(`-e` / `-u` で強制)。補完(コマンド `4`)に対応。
- skk-cli: ターミナルで SKK 入力を試すデモ。

## 9. 診断ログ

`debug-enabled` ファイルがあるときだけ `debug.log` に記録する。記録するのは
クライアントの bundle id・キーコード・修飾キー・処理結果と、アクティブ化の切り替え。
修飾なしの文字キーは内容を記録しない。

## 10. 開発とリリース

- 設計判断は実装の前に `docs/adr/` に ADR として書き、レビューを受けてから
  コミットする。コミット済みの ADR はステータスの行と ADR の参照へのリンク以外を
  変えない。`docs/audit/` の監査記録はコミット後に変えない(adr-guard が
  git の pre-commit hook と CI で検査する。Claude Code の hook は利用者の全体の設定
  `~/.claude/settings.json` で入れる)。文書の中の ADR の参照にはリンクを付ける
  (CI の adr-guard が検査する)。CI の adr-guard は v0.14.0（[ADR 0030](adr/0030-update-adr-guard-to-v0.14.0.md)）で、ADR の番号の重複も検査する。
  CI が検査する範囲は、pull request では base から、push では push 前の ref から。タグや新しい
  ブランチの push(push 前の ref が無い)では、main との分岐点から検査する
  ([ADR 0028](adr/0028-adr-check-base-for-new-refs.md))。
- ADR のステータスの行は新形式の `Status: <値>` とする。値は `proposed`、`accepted-pending`、`accepted`、
  `superseded [...]`、`superseded-pending [...]`、`rejected`、`discarded` である。`superseded` には、
  変わった部分と変えた ADR のパスを `[{"part":"…","by":["docs/adr/…"]}]` の形で書く。新しい ADR は
  `Status: proposed` で一度コミットし、続くコミットで `accepted-pending` か `accepted` にする。
  pre-commit の hook と CI は、ステータスの状態遷移を検査し、許されない遷移は `--allow-status` でも
  拒否する([ADR 0029](adr/0029-update-adr-guard-to-v0-13-1.md))。
- 作業はブランチで行い、main へは `--no-ff` でマージする。main を rebase しない。
- `v` で始まるタグを push すると CI がリリースの下書きを作る。タグ名に `-` を
  含む場合(`v1.1.0-rc` など)はプレリリースになる。リリースノートには追加・削除した
  ものを書く。
- 2026-11-05 に、ADR の番号の重複を直した。別々のブランチで同じ番号を使ったため、0016 と 0017 が
  2 つずつあった。先に main に入った方(0016 の UI テストのクリック、0017 の run loop)の番号を残し、
  後から入った方を振り直した: 0016 の方向キーを入力に置く ADR を
  [ADR 0020](adr/0020-arrow-keys-in-kana-rule-input.md)、0017 のシンボリックリンクの ADR を
  [ADR 0021](adr/0021-keep-symlinked-config-files.md) にした。コミット済みの ADR の改名なので、
  作業者の指示で adr-guard の検査を外してコミットした(コミットのメッセージと、
  それより前のコミットの中の番号は元のまま)。

## 11. 破棄した ADR

- [ADR 0020](adr/0020-arrow-keys-in-kana-rule-input.md)(ローマ字かなルールの入力キーの最後に方向キーを置く):
  ブランチで実装して作業者が実機で試したところ、作業者が求めていたのは、方向キーを
  ルールの入力にすることではなく、ルールの出力で方向キーを押したのと同じ動きをさせる
  ことだった(要望の確認の質問が分かりにくく、取り違えた)。求める動きと違うので、
  実装は main に入れずに破棄した。ルールの出力でカーソルを動かすことは別の ADR で扱う。
- [ADR 0018](adr/0018-arrow-keys-as-kana-rule-output.md)(ローマ字かなルールの出力で方向キーを押す):
  ブランチで実装し、作業者が実機で試したが、うまく動かせず、作業者が破棄すると決めた。
  試したときに分かったことは、保存されたルールの出力が `&left;` ではなく `&leftl;`
  (書き間違い。設定アプリは注意しない)で、方向キーとして働いていなかったこと、そのため
  許可を求めるダイアログが出ず、システム設定の「デバイスの制御とデータへのアクセス」
  (このバージョンの macOS でのアクセシビリティの許可の画面)に NablaSKK が出なかったこと。
  キーイベントを送るには、この許可を与える手順(ad-hoc 署名のため差し替えのたびに
  与え直す見込み)が要る。実装は main に入れていない。
- [ADR 0024](adr/0024-ascii-input-source.md)(英数の入力ソースを足して、ほかの IME を外せるようにする):
  ブランチで実装し(`Info.plist` の `ComponentInputModeDict` に、統合の
  `com.apple.inputmethod.Japanese` と英数の `com.apple.inputmethod.Roman` の 2 つの入力モードを
  登録)、作業者が実機で試した。TIS は 2 つのモードを「有効」「選択可能」と返し、英数は ASCII を
  入力できる入力ソースとして扱われていた。システム設定の入力ソースの一覧にも NablaSKK は出た。
  しかし、メニューバーの入力メニューには統合も英数も出ず、NablaSKK を使えなくなった。入力ソースを
  外して足し直しても直らなかった。`Info.plist` を本家 AquaSKK に合わせても(最上位の
  `TISInputSourceID` を外す、`tsInputMethodCharacterRepertoireKey` を `Hira` `Kana` `Latn` に
  する、統合の `tsInputModeDefaultStateKey` を false にする、`InputMethodServerDelegateClass` を
  足す)直らなかった。原因は分かっていない。作業者が破棄すると決めた。実装は main に入れていない。

## 12. wasm(nablaskk-wasm)

ブラウザ(Safari・Chrome)と Deno でエンジンを動かすための wasm([ADR 0023](adr/0023-wasm-engine-for-web-demo.md))。
`wasm32-unknown-unknown` でビルドし、リリースに `nablaskk.wasm` として添付する。同梱する辞書は
`data/SKK-JISYO.S`(skk-dev/dict のコミット f415e667775957326de57a26ae891b155b567d6c のもの、
EUC-JP、55,683 バイト、GPL v2 以降)で、リリースに `SKK-JISYO.S` として添付する。添付するファイルの名前は版を
またいで変えない。

- import は無い(`WebAssembly.instantiate(bytes, {})` で読みこめる)。線形メモリは `memory` としてエクスポートされる。
- wasm-bindgen は使わない C ABI。バイト列は線形メモリ上の (ポインタ, バイト長) で受け渡し、NUL 終端にしない。
  JavaScript ではポインタが i32 になるので `>>> 0` で符号なしにする。
- この wasm が返すバッファは、先頭 4 バイトが本体のバイト長(リトルエンディアンの u32)、続いて UTF-8 の本体。
  読んだら `nablaskk_free(ptr, 4 + 本体の長さ)` で解放する。引数のバッファは `nablaskk_alloc` で確保し、呼んだ後に
  `nablaskk_free` で解放する(wasm はバッファを持ちつづけない)。
- セッションはスレッド非対応。
- 時計・ファイル・ネットワークを使わない。ユーザー辞書はメモリの上だけに置き(`LocalUserDictionary::in_memory`)、
  セッションを破棄すると消える。skkserv・自動更新の辞書・日時の辞書は使えない。

| 関数 | 引数 | 戻り値 |
| --- | --- | --- |
| `nablaskk_alloc` | `len` | `len` バイトのバッファ |
| `nablaskk_free` | `ptr, len` | なし |
| `nablaskk_session_new` | `keymap_ptr, keymap_len, rules_ptr, rules_len, dict_ptr, dict_len` | セッション |
| `nablaskk_session_free` | `session` | なし |
| `nablaskk_handle` | `session, charcode, keycode, mods` | `1`(IME が処理した)/ `0` |
| `nablaskk_take_state` | `session` | 表示の状態(JSON)のバッファ |
| `nablaskk_set_user_rules` | `session, ptr, len` | 各行の結果(JSON)のバッファ |

- `nablaskk_session_new`: キーマップ(keymap.conf の形式)とローマ字かなルール(kana-rule.conf の形式)は UTF-8 で、
  長さ 0 なら埋めこんだ `data/keymap.conf` と `data/kana-rule.utf8.conf` を使う。辞書は SKK-JISYO の形式のバイト列で、
  EUC-JP か UTF-8 かを wasm の中で判別する。長さ 0 なら辞書を足さない。設定は本家の既定値で、注釈だけを有効にする。
- `nablaskk_handle` の値は `macos/Sources/KeyTranslator.swift` と同じ。`mods` は shift=2、ctrl=4、alt=8、meta=16 の和。
  ブラウザの `KeyboardEvent` からの変換はページ側で行う。

  | `key` | `charcode` | `keycode` |
  | --- | --- | --- |
  | `Enter` | `0x0d` | `0x24` |
  | `Tab` | `0x09` | `0x30` |
  | ` `(Space) | `0x20` | `0x31` |
  | `Backspace` | `0x08` | `0x33` |
  | `Escape` | `0x1b` | `0x35` |
  | `Delete` | `0x7f` | `0x75` |
  | `ArrowLeft` / `ArrowRight` / `ArrowDown` / `ArrowUp` | `0` | `0x7b` / `0x7c` / `0x7d` / `0x7e` |

  そのほかのキーの `charcode` は、`key` が ASCII の印字可能な 1 文字ならその文字(Shift つきなら Shift の付いた文字)。
  Option を押して `key` が ASCII でないときは、`code` の物理キーの US 配列の文字。どちらでもなければ `0`。
  Ctrl を押したときも文字のまま(`ctrl::j` なら `j`)。`keycode` は `code` の物理キーの macOS の仮想キーコード
  (`HIToolbox/Events.h` の `kVK_*`、テンキーは `kVK_ANSI_Keypad*`)で、対応の無いキーは `0xff`。
- `nablaskk_take_state` の JSON。`fixed`(確定した文字列)は取り出すと空になる。

  ```json
  {"fixed":"","composing":"▼漢字","cursor":0,"mode":"hirakana","candidates":{"visible":false,"items":[],"cursor":0,"page":0,"pageCount":0},"annotation":null}
  ```

  - `composing` は ▽▼ の付いた入力中の文字列、`cursor` はその中のカーソル(末尾からの文字数、0 は末尾、-1 は最後の文字の前)。
  - `mode` は `hirakana`・`katakana`・`jisx0201kana`・`ascii`・`jisx0208latin`。
  - `candidates` は候補のウィンドウ。▼ で 4 つの候補を見せた後の Space(5 回目)で `visible` が真になり、`items` に
    そのページの候補が入る。ウィンドウが閉じているときは、ほかの欄も空と 0 になる。
  - `annotation` は選んでいる候補の注釈。無ければ `null`。
- `nablaskk_set_user_rules`: ユーザーのローマ字かなルール(kana-rule.conf の形式の行、UTF-8)を丸ごと入れかえる。
  セッションを作ったときのルールに戻してから、問題もぶつかりも無い行だけを上から順に足す。判定と理由の文言は設定アプリと
  同じ(組み込みのルールの名前は「組み込み」)。`入力,ひらがな,カタカナ,半角カナ` の 4 つの欄がそろわない行は反映しない。
  空の行と `#` で始まる行を除く行ごとに、結果を返す。

  ```json
  [{"line":1,"input":"fj","applied":true,"reason":null},{"line":2,"input":"ka.","applied":false,"reason":"「ka → か」がすぐに確定しなくなるため使えません"}]
  ```
- テスト: `crates/nablaskk-wasm/testdata/scenarios.txt` の同じシナリオを、ネイティブ(`cargo test`)と wasm
  (`crates/nablaskk-wasm/deno/wasm_test.ts`、CI の `build-wasm` のジョブ)の両方で回す。本家の受け入れテストは wasm では回さない。
