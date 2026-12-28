# FocusRoute Studio — 実ブラウザ検証済み

[検証済みZIPを入手](FocusRouteStudio-v0.1.0-dev.zip) · [SHA-256](FocusRouteStudio-v0.1.0-dev.zip.sha256)

[English](README.en.md) · [MIT](LICENSE)

**画面切替のキーボード経路を、フォーカスの行き先まで設計・検査する。** 独立ゲーム/制作チームの合成UI設計台。モーダルが重なり、起点ボタンが操作で非表示になると、開閉だけの確認では復帰先の不明な状態が生じます。FocusRouteは宣言した有限のスコープ、表示フラグ、ボタン操作を全到達探索し、問題の最短キー経路、必須操作への経路、修正差分、レビュー・再検証用JSONを提供します。別実装のnative dialog試作で実キーボードを確認する仕組みも含みます。実サイトの検査、一般WCAG適合や支援技術の使いやすさの保証ではありません。

**正式検証済み成果物。** [GitHub Actions 実Chromium合格](https://github.com/Masanori-Spec/focus-route-studio/actions/runs/52306142141)（[合格job](https://github.com/Masanori-Spec/focus-route-studio/actions/runs/52306142141/job/161764860317)、commit a9945a9f6b4372ba5f43287736ae560cbbc08909）。Chromium 151.0.7922.34で11受入ブロック、native HTML dialogの全104辺/28状態・768実focus/状態比較、56画面幅/言語/経路と14 accessible name、実IndexedDB復元/競合、独立検証、外部通信試行0/送信0・page error 0。これはモデル内の合成ケース。撮影画像の手動目視、物理スマホ、他ブラウザ、実スクリーンリーダーと一般WCAG適合は未検証です。

配布物は合格した同一ZIP（ファイル名と同梱版表記は v0.1.0-dev のまま）を変更せず案内します。92,786 bytes、SHA-256 7c32980ab1599955730eab3ca064d6dffa84112861cc1821f4572e8f92a49dd7、manifest 51件。内部の開発時点のREADME/証跡は歴史的記録として保持し、実CI合格は本リポジトリREADMEと上記runで確認できます。ZIP/workflowの改名や再ビルドによる別成果物はありません。

## 起動

Python 3.10+、ブラウザ（テスト時Node 20+）。外部素材/実サービス/API/アカウント/実行時依存なし。

    python3 tools/serve.py

http://127.0.0.1:8770/ を開く（file://非対応）。日本語既定、右上で英語。保存はブラウザプロファイルとorigin単位。

## 合成タイル制作UIの一連の流れ

1. 概要から問題デモを読み込む（現在モデルの置換を明示確認）。main → editor → details-dialogの3スコープ、2表示フラグ、9操作の合成モデル。editorとdetails-dialogの起点がそれぞれ非表示になる動作を宣言。
2. 検査では BLOCKED：16状態・62検査遷移・10拒否・4問題（戻り先なしの2種、必須操作未到達2件）。最短反例の一つは Enter → Shift+Tab → Enter → Escape。editor起点が非表示のため、戻り先がないと判定。もう一つは詳細ダイアログの起点。手動キー試行で具体的な状態・focus・経路を確認。診断JSONは閉塞でも保存可能。
3. 基準版比較で初期モデルを保存。画面・復帰先 → editorのfallbackに summary、details-dialogのfallbackに close-editor を設定して各保存。起点がまだ表示中なら起点に戻り、消えた場合だけ明示fallbackへ。修復後MODEL_SAFE、28状態・104遷移・全9目的到達。基準版差分に2スコープ変更。操作画面で recover の操作後focus edit を外すと、自分自身が非表示になり観測モデルは再び保留。値を元に戻せます。
4. スコープ初期focusや表示フラグ、Tab循環、Escape、可視条件とボタン動作 noop/open/close/set を構造化編集。新しいscope/control/flagや目的の変更は設定の全宣言JSONを使用し、重複key・範囲超過・参照不一致を保留。必須操作への最短キー経路を閲覧。状態番号で有効辺を個別表示。
5. レビュー・配布で対象範囲、モデルの全到達検査、試作引渡しの3項目を理由付き確認。完全なMODEL_SAFEかつ現hashが一致したときだけ試作シナリオJSONとレビュー済証拠が出力可能。診断・レビュー・シナリオは別実装Pythonで検証可能。実アプリテスト済みと認定する機構ではありません。
6. 同梱 **prototype.html**（制作用画面の「実DOM試作」リンク）。ダウンロードしたscenario.json を選び Validate→Start。合成ラベル・ボタンを独立native HTML dialog実装として表示、実Tab/Shift+Tab/Enter/Space/Escape、現在focusとスコープ/フラグの観測を表示。F2でテスト初期化、ルートEscapeで終了。実受入脚本は修復済みモデルの104辺・28状態すべてを実キーと実focus/状態で照合（768比較合格）。
7. 設定でバックアップ、検証済の直前版/別contextへの復元、2タブ競合時の未保存退避。モデル変更でレビューをstale、厳密に元世界へ戻すと同じレビューhashが再結合。

## 技術と保証範囲

- 1ルートmainと親子関係が明示された最大3段のmodal子、各ボタンはASCII ID、表示条件は1つのbool flagまたは常時。階層は循環不可。スコープ内の並びは宣言順、動的な場合は可視ボタンをその順に走査。rootは独立試作のための循環ハーネス、root Escapeはモデル外の試作終了。
- 状態＝スコープstack（各実際に開いた論理control ID付き）・全bool flag・現在focus ID。状態からTab/Shift+Tab/Enter/Escape（root以外）で遷移。openで可視初期focusへ、close/Escapeで可視起点優先、起点が消えたら設定した親fallbackのみ。setで表示変化後に同一focusを維持するか明示post-focusへ移す。これらが不可能ならエラー。
- モデルにおける問題：不可視focus/初期focus/操作後focus/復帰先、Tab境界離脱、Escape不可、可視closeなし、必須操作未到達。APGの推奨に沿って可視closeを厳密条件としていますが、ごく限定の設計契約です。BFSの同等状態統合で決定的な代表最短反例（code/scope/control別、最大80件）、全有効辺と全必須目的経路、拒否遷移数保存。部分探索はcomplete=false、具体的問題がなければINCONCLUSIVE。完了後にのみ未到達を確定。
- 独立Pythonはtuple状態/queue/辞書で全状態、辺、最短経路、目的・問題・レビュー/基準差分を再構築。JSモデルとは別実装。ハッシュを整合させた報告の改変も再計算で拒否。有限モデルの品質は宣言の完全性に依存し、世界の実在するUIの正しさまでは示さない。
- 試作runnerは出力scenarioの同一グラフを再計算して完全MODEL_SAFEのみDOM構築。モデルの遷移関数をDOM操作に流用しない。native showModal/close、実DOMの可視・非可視button列、実focus()/activeElement、keydown/pressed Enter/Space/cancelを使い観測。受入で各辺の実focus・stack・flags・アクセシブル名称をモデルと照合する。汎用UIコンポーネントやアクセシビリティ認証ツールとしては使えない。
- 現在/直前snapshot、SHA、一つのIndexedDB readwrite tx、optimistic prior-hash衝突保護。保存競合は未保存版のバックアップ→再読込。保存障害ではメモリモードの表示。全歴史の宣言本文は保存しない（基準1件と監査の前後hash）。SHAは署名・本人認証・暗号化ではない。

## 検証

- Node17テスト（最短反例/復帰/Tab/Escape/可視close/初期・post-focus欠落、検索上限、厳格参照、stale、改変、保存競合、日英7画面の仮想DOM）。
- 独立Python 52合成packet（21 MODEL_SAFE/31 BLOCKED，診断43/レビュー済9）、1,707状態・6,072検査遷移・5,845有効辺・138代表問題、全出力一致。整合SHAで改変した辺も拒否。例の固定時刻出力は2回生成一致。
- 6独立flagの合成性能：64割当て×（root 7 controls + child2）=576状態、64×(7×3+2×4)=1,856キー辺、全14必須操作到達。独立Pythonと一致。観測Node 23ms探索/86ms packet、224,702B（機器/入力に依存）。
- HTTP19ファイル exact bytes + CSP/Referrer/DNS/Content-Type。上記実Chromiumで11ブロック全合格：閉塞・最短経路、両fallback修復、動的初期focusと消えるcontrolの問題・修復、厳密JSON拒否とdraft保持、3レビュー・実出力・独立Python・整合済hash改変拒否、独立native DOM全104辺/28状態・768比較・実アクセシブルラベル、Space・root終了・改変シナリオ拒否、stale、実IndexedDB復元/競合、320/390/768/1440×7画面×2言語の56検証（ルートoverflow非隠蔽、内容幅一致）と14 accessible name、キーボードで表到達。576状態/1856辺/14目的の実browser proofを独立照合、解析10ms・packet28ms、224,702B（特定合成例、速度保証なし）。外部試行/送信/page errorすべて0。

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/blocked-packet.json examples/safe-unreviewed.json examples/reviewed-packet.json
    python3 tools/check_http.py

実Chromium（導入済みの公式実行ファイルで）：

    FOCUSROUTE_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/focusroute-browser

[公式無料標準CI](.github/workflows/browser-ci.yml)は公開repoのみUbuntu24.04、contents:read、20分timeout、cache/artifact/有料runnerなし、開発ZIP名とSHA・全manifest・root/同梱workflow一致を検証して実行。上記runにて全実ブラウザ受入合格。

## 制約

合成・非機密・非個人のUIモデルのみ。UIボタン、flag、明示scope最大6、深さ3、flag最大6、全control30、goal30、4,000状態/20,000辺上限、代表問題80・監査2000、全宣言JSON128KiB、backup4MiB、packet12MiB。任意HTML/CSS/JS、実サイト、フォーム入力、実顧客データ、ブラウザchrome、マウス/タッチ・フォーカス自動移動の全挙動、任意キーボードショートカット、スクリーンリーダー、色対・字幕・読み順等、WCAG全体や法令適合を対象外とする。モデル検証と実環境の人間中心試験は別。需要・WTPや他製品連携も未検証。ローカル保存は消去され得るためバックアップを保持。

一次資料・既存との差 (ZIP: FocusRouteStudio/docs/PRIMARY-SOURCES.md) · 設計 (ZIP: FocusRouteStudio/docs/ARCHITECTURE.md) · ブラウザ受入方法 (ZIP: FocusRouteStudio/docs/CI-BROWSER-GATE.md) · 診断例 (ZIP: FocusRouteStudio/examples/blocked-packet.json) · モデルsafeシナリオ (ZIP: FocusRouteStudio/examples/scenario.json)
