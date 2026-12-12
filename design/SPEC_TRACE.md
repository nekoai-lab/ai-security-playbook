# Design implementation trace / 2026-10-24


## 教材検索の見つけやすさ（2026-10-25）
ユーザーのMCP検索でヒットしない指摘。MPC・全角・エムシーピーの狭い表記ゆれに対応。条件で0件かつ語自体は一致する教材がある場合、検索語を保って条件を解除する操作を提供。トップの段階と教材一覧のテーマ/段階/種類の両方。無関係な部分文字列まで同義化しない。OGP変更とは別worktree/PRで管理。A案をユーザー承認。トップ/テーマ一覧は上部の大きな横長挿絵、教材一覧も全24本の承認素材を上部に表示。Tsukineko表記はカードではOGPに限定し、サイト内カードには追加しない。サイトの運営者は共通フッターのロゴAと「制作・運営：Tsukineko」で案内する（ユーザーの追記）。教材一覧はPC3列・中幅2列・スマホ1列、検索data属性とページングを維持。


| ID | 必須要件 | 出典 | 対象 | 証拠 |
| --- | --- | --- | --- | --- |
| R01 critical | デザインガイドを具体例で充実 | ユーザー依頼10/24 | /design-system/ | 画面・内部リンク検証 |
| R02 critical | Aの羅針盤と猫を正式ロゴに | ユーザー選択A | ヘッダー・favicon・ガイド | PC/スマホ画像 |
| R03 critical | Cをサイト内の案内役に | ユーザー追加依頼 | ルート入口・教材末尾・ガイド | PC/スマホ画像 |
| R04 critical | GitHubのデザインハーネスを取り込む | ユーザー追加依頼 | DESIGN.md / rules / runner / UX_REVIEW | before/after検査 |
| R05 critical | 既存のFIELD NOTES方向を保つ | ユーザー承認10/23 | 共通シェル・教材 | Before/After目視 |
| R06 critical | 脳・臓器を使わない | ユーザー指示10/23 | 全イラスト | 元画像・目視 |
| R07 critical | 320px・文字200%・キーボードを確認 | 既存ハーネス | 代表画面と操作 | ブラウザ検証記録 |

確認状況の集計と画像パスはUX_REVIEW.mdに残す。未確認は完了として扱わない。

R01–R07はUX_REVIEW.mdの対応表とrelease/の証拠で確認済み。追加R08（AIの参照負担削減）はAI_GUIDE.md・review-map.json・context/runnerの5テストで確認。速度改善率は未測定。


## Node教材の完成見本 2026-10-24

| ID | critical要件 | 対象 | 確認方法 |
|---|---|---|---|
| L01 | 学習目標と読む順を明示 | Node冒頭・既存Flow | 目視・目次と内部リンク |
| L02 | 図解から安全な確認へ接続 | 一つを確かめる節 | commandsへの2リンク |
| L03 | 確認済みと未確認を分離 | 本文・記録欄・出典 | 公式再確認と未確認のみの操作 |
| L04 | 記録を手元へ残せる | LessonRecord | 空入力・任意文字・書出し・送信保存なし |
| L05 | 小画面と既存UIを保つ | 開いた記録欄・共通シェル | 4幅・文字200%・keyboard・全体検査 |

証拠と達成状況はNode教材のUX_REVIEWに残す。全条件を確認するまで完成扱いにしない。

L01–L05はNODE_LESSON_REVIEW.mdの証拠で5/5確認済み。目標はoutcomesから目次前に表示する。機械のreview項目と、目視・操作の判断を分けて記録した。

## 2026-10-24 ヘッダー改善
- H01: 明示改行を除去し、通常表示320–1440pxでサイト名を1行表示する。
- H02: ナビに枠・ホバー・フォーカス・現在位置を設け、リンクであることを伝える。実際のタブではないためtabロールは使わない。
- H03: 狭い画面はナビを独立行へ。文字200%では折返しを許し欠落を防ぐ。
- H04: Aの猫とFIELD NOTES、既存教材・LICENSEを維持する。
- 設計: 単一行のワードマーク、区切られた3リンク、ハッシュと一致した項目のみaria-current。ガイド見本も同期する。
- 検証証拠: design/HEADER_REVIEW.md に記録する。

## 公開読者向けの整理（追加指示）
署名・無料表記、非公開原稿名・照合履歴・転載方針を公開ページから削除。LessonRecord部品・書き出し処理・専用CSSを撤去。一次資料と安全判断に必要な留保は維持。帯は朱色を維持し、補足文を12→16px・太字にして英語の装飾ラベルを削除。証拠はHEADER_REVIEWの追記とreader-cleanup検査。

## 育つ教材ライブラリ（2026-10-24承認）
I01: トップの全件列挙をやめテーマ・学習ルート・少数更新の入口へ。
I02: テーマ/前提知識/形式を分離し、Node.jsシリーズとして適用範囲を明記。
I03: 検索/絞り込み/件数/0件/解除/ページ送り/URL復元/JSなし閲覧。
I04: 既存URL維持、シリーズとルートの次を区別し、関連と所属へ戻れる。
I05: 公開/内容更新/情報確認日と変更要約、過去事例の現在確認先。
I06: 全生成ページを検査対象にし、安全上の留保・デザイン・LICENSEを維持。
正本: docs/superpowers/specs/2026-10-24-growing-library-design.md。実装計画は同日growing-library.md。

I01–I06の実装・検証・残課題はdesign/LIBRARY_REVIEW.md。全生成ルートとFULL検査対象の一致を必須化。初回公開日はgit初出、更新日は内容変更、確認日は根拠照合の日を使用し、分類だけの変更で確認日を進めない。

## 個人開発・AI実践教材の拡充（2026-10-24承認）
C01: PHPの2026年10月更新を、AIで作るサイトの実行環境確認と提供元照合へ結びつける。
C02: MCP接続前の信頼・権限・データ送信先を、2026-07-28の公式資料から確認する。
C03: エージェントの指示・実権限・承認・外部データを分離し、具体的な判断例を置く。
C04: 非エンジニアの個人開発に向け、APIキー、認証と認可、公開前の料金・復旧・設定確認を追加する。
C05: 各教材に対象・前提・学習目標・図・具体的な確認・判断例・一次資料と確認日を置く。危険な停止/削除/権限解除コマンドや、入力保存/ダウンロードは導入しない。
C06: 内容に合うテーマと目的別ルートを追加し、Node.js固有の前提を新教材へ押し付けない。全生成画面を検証対象に含める。

C01–C06の実装と内容照合はdesign/CONTENT_REVIEW.md。8分野の充足範囲はdocs/CONTENT_MAP.md。新規9教材に品質v1、旧5教材は導入前として別表示。役割表・チェックリストの証拠・事故と実験の区別を検査と編集レビューへ分離した。

## 2026-10-24 / Reader-first API key article

Approved: retain current site structure and assets; publish the approved API key narrative; increase useful inline diagrams/illustrations; simplify confusing read-next block. Evidence: article is framed for first-time external-service users, five figures show the situation, key types, build path, server boundary and inspection points. Existing compass logo / ExplorerCat / colors / URLs stay. Nine content requirements remain checked via explicit section coverage for narrative v2, not arbitrary fixed public headings. Verify dummy-key code, all routes/widths, route switching and final-step state, keyboard, text 200% and visual review. Results will be recorded in READING_REVIEW.md and UX_REVIEW.md.

## 2026-10-24 / More editorial illustrations and Node.js cards

User approved the key-setting scene and requested this illustration style throughout reading, plus a Node.js article card. Add two scenario artworks (API-key setting, runtime inspection), real-text mechanism diagrams, top-page reading cards and artwork on the existing library entries. Add one contextual Node.js card at the API article end, clearly a separate runtime concern. Maintain existing page structure and PHP feature; no new or duplicate search results. Validate responsive images/alt/CLS, explanatory text under zoom, links/search/route state and all pages/widths.

## 2026-10-24 / Approved illustration archive

Store approved designs and usage guidance for future reuse, as requested. Nine records distinguish formal identity, adopted scenes, poses/layout references, stamps and corrected expressions. Old rounded faces are not the current character reference. No site UI changes; verify source hashes, preview links and identical dist output. Evidence: ILLUSTRATION_LIBRARY_REVIEW.md.

## 2026-10-24 / Use approved cat designs in commands article

User requests actual article use after approving the reusable library. Begin with commands: investigating pose at introduction, peeking neutral face on the execPath distinction, and paw decoration between sections. Create individual transparent assets from approved composition/face references, without sheet labels or drawn card borders. Commands, sources, caveats and evidence-review date remain. Preserve text/keyboard access and reserve art space under text zoom. Verify full routes/widths and actual publication.
# All-article illustrated reading design / 2026-10-24

User authorizes applying approved illustrations to every article, creating meaningful additional art/diagrams and reducing repeated rules. Existing FIELD NOTES direction and individual cat designs are approved; proceed within that scope without another approval loop.

Scope: 14 lessons, shared next/related reading, illustration library and editorial rules. Every lesson gets scenario-relevant illustration and at least two real-text explanatory figures, including existing high-quality figures. Existing API/Node work stays. Use approved walking, thinking, laptop, pointing, side-peeking, tail and corrected-expression designs as individual assets, alongside existing investigate/top-peek/back companion and paws. Six additional scenario scenes provide context; they do not substitute for using the approved pose library.

Each visual must answer a reader question: where does information go, who can do what, what does a version check establish, what evidence remains missing? Technical text remains HTML, not baked into art. Preserve fenced commands, original claims, sources, caveats, checklists and reviewed dates. No new security claims, incidents or operational commands.

Repeated separators around article headings, figure exteriors, notes, checklist rows and next/related sections are removed. Use existing spacing/type/paper backgrounds. Keep table structure, diagram connections, focus rings and meaningful risk cues. Paw decoration has no horizontal rules.

Architecture: per-lesson typed visual data; LessonArt responsive imagery; LessonScene situation/reader question; LessonDiagram layouts for sequence, comparisons and scoped boundaries; existing CatGuide extended with approved poses. LearningContext gets a route-aware image that follows the same target as its link; related articles use compact illustrated cards. Do not copy the same cat into every paragraph.

Verification: matrix of lesson → illustration/pose/figures and insertion point, file/hash/provenance index, check/build/test, commands/URLs invariant comparison, actual image decode, four widths, expanded details, 200% text, no-JS, route-next state, keyboard, axe, screenshots, FULL audit all 38 pages. Record warning reasons/limitations; no threshold changes or excluded failures. Check communication costs and mobile vertical space. Preserve README/LICENSE and existing navigation/URLs.

## 会話ログ・配布物の教材追加（承認済み）
Z01: 2本の読者向けv2教材、各4図以上・挿絵・具体例と観察結果。
Z02: 参考著者の報告と架空演習を区別、原典へリンク。ログ保持と漏えい対応、実配布物の照合を説明。
Z03: 既存ルートとシリーズへ接続、既存ガード事例の限界を補強。
Z04: 全ルートFULL、例の実行、スマホ・文字200%・キーボード・公開URL確認。
計画: docs/superpowers/plans/2026-10-24-log-release-guides.md。証拠はUX_REVIEWへ追記。
Z01–Z04: LOG_RELEASE_REVIEW.md / UX_REVIEW.mdとlog-release-fullの証拠で確認。公開はCI/Pages後に別途確認する。
# 教材の少ないテーマを、理解と判断につながる入口へ

ユーザー方針: テーマを減らさず、丁寧・分かりやすく、必要な説明と具体例を補う。記事数や文字数を増やすだけにしない。

対象: ai-data-boundaries / app-architecture / access-control / incident-responseの4本をv2へ改訂。既存場面と猫ポーズを継続し、各4図以上、架空例のコードと出力、実例の分類・時点・一次資料、3役の確認、証拠つきチェック、分岐した次の行動を設ける。

記事で扱う問い:
- AI入力: 名前を消せば足りるか。入力・保存・学習・連携・共有を区別し、仮名化と情報を減らすことを説明。
- 構成: 動いた画面の裏はどこか。要求/応答、保存、公開、本番/プレビュー、依存更新、担当サービスを説明。
- 権限: ログインして本人のデータしか見えていないのに何が未確認か。画面の絞り込みと処理側の認可、A/B/未ログイン、所有者/操作/ファイル/共有を説明。
- 初動: AIに削除や交換を案内された後、何を終えればよいか。露出と悪用の区別、失効・履歴・保全・復旧・再開を場面別に説明。

全8テーマページ: 固有の状況説明、既存教材の挿絵付き主入口、学ぶ3つの問いと該当記事/節へのリンク、残りの教材、隣接テーマ。教材1本でも空の一覧ページにしない。シリーズや絞り込みの重複CTAを前面に出さない。既存URL/カテゴリ維持。

図はHTMLの文字。図・見出し・猫の周囲の罫線を増やさない。現行16記事/40ルートのまま。既存のREADME/LICENSE/基準は維持。

検証: 架空例の期待結果と拒否ケース、9coverage、内部リンク・節アンカー、型/ビルド/テスト、全40ルート×4幅FULL、axe/キーボード/文字200%/JSなし/画像/目視。既存警告と新規指摘を区別。CIとPages、公開URLを確認。

代替との比較: 単に短文を追加する方法では判断が変わらない。多数の小記事に分割する方法はページ間の移動を増やす。まず4本の包括的な解説とテーマ入口を充実させ、実装固有の手順は必要時に独立させる。

基本解説4本・全8テーマ入口の実装と検証はTHEME_DEPTH_REVIEW.md、UX_REVIEW.md、theme-depth-fullの証拠を参照。
# 外部サービス停止への備え / 1本ずつ作る候補の第1稿

対象は外部画像・AI・認証・予約APIを利用する個人開発者。記事ID external-service-failures、operations、入門解説、20分。17記事/41ルート。

場面: お店の案内アプリの外部画像が表示できない。データなしと通信失敗を区別し、残す機能と止める操作を決める。

範囲: 可用性/縮退/フォールバックを初出で説明。依存先地図、症状と原因の区別、read-only仮想応答でHTTPと空データと不正形式/timeoutを分類する例、独立した代替画像/本文、待ち時間、回数制限/待機と再試行、更新系の重複/結果不明、期限付きキャッシュの注意、障害時の表示/利用者の次操作、復旧確認/監視、担当別確認、証拠付きチェック。原典SCOPEWEST2026-10-17は著者の外部配信停止報告とし、32アバターのデータ削除や20対策全体の検証を主張しない。

視覚: 新規場面1、既存猫ポーズ3、HTML図5以上。失敗状態の比較は実テキスト。縦の罫線を並べない。既存共通LessonDiagram利用。

構造: ServiceFailureVisualとservice-failure-diagramsを分離。既存app-architecture/operationsから関連、solo-developmentシリーズの公開前後の間に置く。operationsテーマの質問を1つ新記事へ。新URLをreview-mapへ追加。

演習: 実通信・実キー・実予約なし。JavaScriptをNode.jsの練習用ファイルで動かす想定を明記し、読まなくても出力と比較できる。transportは事前に定義した架空結果を返すだけ。200空配列/200有効/401/403/429/500/503/timeout/network/JSONや型不正を区別。再試行の実装は本記事の目的外とし、自動リトライをサンプルに入れない。

検証: 原典/MDN/AWS一次資料、9coverage、例の期待結果と境界、41ルートのリンク/base/アンカー、check/build/test、FULL全41×4幅、axe/200%/キーボード/JSなし/画像/目視、PR/CI/Pages/公開。

進捗の正本: docs/CONTENT_BACKLOG.mdに最初の8テーマの実装状況を記載。この1本の完了を、残り全部の完了と報告しない。

外部停止の第1本はSERVICE_FAILURES_REVIEW.md、UX_REVIEW.md、service-failures-fullの証拠で検証。残り4候補と区別して報告する。

外部停止の最終レビュー: 503以外の未分類HTTP失敗を一時的と断定しない。回帰テストで区別し、記事のコードを修正。
# 依存の継続管理 / 候補の第2本

dependency-updates、operations、入門、20分。18教材42ルート。タイトル「自分は直していないのに、更新が必要になるのはなぜ？」。

読者の確認の先: 公開して動く、通知も来た。その次に、自分の構成に何が入り、何を直し、どの公開先で動くかをたどる。

説明: ライブラリ/直接と推移的依存/manifestとlockfile/ランタイムとコンテナ、公開後に新しい脆弱性が見つかること、検知と成立と未確認、CVSS等の重大度だけで優先を決めない、影響経路と修正版/回避策/修正なし、更新差分と互換性/テスト/配信、本番確認、dismiss/未検査/抑制と解消の違い、継続する小さな担当/判断/再確認日。

原典anizozina2026-10-22は運用設計の一次報告。社内期限や企業ツール一式を個人の必須にしない。Apache Log4jの一次公表を脆弱性事例として別に紹介し、全環境で悪用成立としない。

安全な例: 実repo/実脆弱性照合なしの架空リリース記録。検査が成功した0件と検査失敗を分け、PRマージ済みでも稼働版が違う対象を残す。どの版が安全かを番号比較で自作判定しない。実パッケージ変更・install・一括fixは載せない。演習はNode.jsのローカルファイル、通信なし。

図6以上、新場面1と既存猫3。閉じた状態と完了状態を比べるHTMLの詳細表示を用意。既存部品を使い、図と本文に罫線を多用しない。

接続: operationsテーマの主記事を個別Nodeニュースから新しい共通解説へ変更し、Node/PHP個別教材へ案内。update-operationsルートに加え時間更新。新規シリーズは増やさず単体・テーマ・ルートから読める構成。関連リンクとreview-mapに追加。CONTENT_BACKLOGの状態更新。

検証: 原典/Apache/GitHub/npm公式、9coverageと役割/事例/チェック、演習の出力と取得失敗/版差/未反映/未確認、check/build/test、FULL42×4、ブラウザ/画像/JSなし/200%/キーボード/検索とテーマ/次カード、CI/Pages/公開確認。既存色警告を混同しない。

依存管理の回遊: 学習ルートだけに属する記事ではLearningContextが出ない既存条件を修正。シリーズ優先を維持し、該当ルートをfallbackとして次/一覧/ラベル/クエリを静的にも提示する。JSなしと既存シリーズの導線を確認。
# GitHubの公開前ゲート / 第3本

github-guards、development、入門解説20分。19教材43ルート。題「緑のチェックが付いた。その変更を公開していい？」。

読者はAIの修正をPRとCIで確認している人。その確認が何の差分・どの条件・誰の権限で実行されたかを理解する。ブランチ/PR/コミット/CI/ワークフローを初出説明。指示とサービス側ルール、required checksとただの実行、対象枝/Active/bypass、本人レビュー制約、最新差分/検査範囲/失敗の見落とし、検査と公開の権限、信頼できないPRの設定/コード、秘密の渡し方、外部ActionのSHAと限界、更新/報告窓口を分ける。

原典mayabot2026-10-21の公開repo実践を参照するがmain直接pushの方針を移植しない。本教材はPR経由を説明し、実ユーザーrepoの設定変更は行わない。tj-actions changed-files2025年3月の事故は当事者の3/22 advisoryとGitHub公表を確認、侵害されたcommit/タグからの実行、ログへの秘密露出を概要だけ述べPoCなし。

演習: ローカルNode.jsの架空記録。必須check名と現在のcommit、成功、欠落/古い結果/未確認を比べる。GitHubの正確な全statusや全rulesを自作判定するものではない。許可された実マージを実行するコードはない。permissionsの最小片も示し、token権限と秘密やネットワーク制御を混同しない。

図6、比較3、新場面1、猫3。developmentテーマの質問1つを新記事へ、solo-developmentシリーズで公開前の間へ、関連とreview-mapに追加。既存URL/README/LICENSE/検査基準維持。source/date/9coverage/担当/チェックを必須。

検証: 34テスト予定、原文コードの出力・空必須list/欠落/古いcommit/pending/failure、type/build/全43リンク/FULL43×4/全ブラウザ・文字200%/新記事の画像/JSなし/キーボード/検索と回遊/CI/Pages/public。

# シークレット更新を稼働先まで追う / 第4本

secret-rotation、secrets、入門解説20分。20教材44ルート。保存先を更新し新しい実行が成功しても、旧プロセス・定期ジョブ・発行元の旧キーが残る境界を説明する。通常更新と漏えい対応を分け、二重キー対応は提供元が許可した場合だけ。Cloud Runの環境変数は起動時、マウントは読取時という公式仕様を例にし、全クラウドへ一般化しない。

原典numekudiの運用報告と、CircleCI2023-01-12事故報告を分離。架空の版名だけを使うNode演習、6つの実テキスト図、3状態比較、専用場面と猫3。値・実ログ・実キーを扱わず、実変更や失効は実行しない。ロールバック/暗号鍵の例外/次の定期実行までを扱う。

soloシリーズでapi-keysの次へ、secretsテーマ・関連・review-mapへ接続。README/LICENSE/既存URL/検査基準維持。9coverage、コードと結果、担当と証拠付きチェック、一次資料と確認日。check/build/test、FULL44×4、全ページaxeと文字200%、新記事キーボード/JSなし/画像/検索/回遊/目視、CI/Pages/publicで確認。

# 開発者自身の公開情報 / 第5本

developer-privacy、release、入門解説20分。21教材45ルート。本文は既に点検する読者に、コミット作者/プロフィールの初期値とURL/画像や配布物/既存公開の違いを説明する。匿名化保証や全員に実名非公開を勧めない。noreplyと表示名、WebとlocalGit、今後の設定と過去の履歴、pushブロックの最新コミット対象を明確化。

原典のアイコン初期値は著者自身の報告。独立確認した漏えい事故や第三者閲覧の証拠はないため、分類確認できる事例なしと理由を明示。未実施の推奨を実施済みと扱わない。法的な一般化やスキャンなし。既存公開は影響を整理し、履歴書換/forcepushを安易に提示しない。

実際の履歴や個人情報を取得しない架空データ演習、6図・比較3・専用場面・猫3。source/date/9coverage/担当/証拠付きチェック、releaseテーマとsoloシリーズでrelease-artifactsの次へ。README/LICENSE/URL/基準維持。型79、build45、40テスト予定、FULL45×4とbrowser/文字200%、記事画像/操作/JSなし/検索/回遊/目視、CI/Pages/public。

# 企業で使えるAIと個人情報 / 2026-10-24

ユーザーは残る解説を継続し、企業向けAIや学習オフで個人情報を使える条件を明確化するよう指定。既存の8候補は完了済み、CONTENT_MAPの深掘りとしてapproved-ai-dataを追加し、ai-data-boundariesの冒頭・許可・チェック・関連を改訂する。

一律禁止にしない。会社承認の用途・情報区分・必要項目・契約・設定・保持/閲覧・連携/出力先が一致する場合に実データを使う具体例を示す。料金・学習オフ・法人プランのいずれかだけを許可やゼロ保存の判定にしない。同意をすべての利用で必須と断定せず、個別の法令・契約上必要な確認を担当と行う。個人事業主も提供元の非学習と自分の顧客情報取扱いを分ける。

公式資料はOpenAI Business/Enterprise/APIの既定非学習、個人ChatGPTの設定、新規会話・履歴・フィードバック例外、Anthropic商用条件とフィードバック、Microsoft企業データ保護と権限/連携、PPC2023注意喚起。画面/プランの移行・個別契約は現在条件で確認し、全サービスへ一般化しない。過去脆弱性は一次公表で確認できた範囲に限定し、PoCを転載しない。

新記事20分、ai-tools、6実テキスト図、3状態比較、専用黒猫場面と案内3。実データと通信なしの用途別項目選択演習は、許可判定や匿名化を自動化しない。必要情報を残す承認済み業務と、加工だけで足りる作業の両方を説明。22教材46ルート。既存URL/README/LICENSE/数値基準を維持、テーマ/関連/seriesへ接続しreview-map更新。

型/build/43テスト予定、内容9項目と機構/コード/結果の欠落検知、用途未登録/項目不足を検査。CUSTOM診断で本文の折り返しを調整後、FULL46×4、全ブラウザ/200%、記事4幅の画像/図/比較/JSなし/キーボード/検索/テーマ/前後画像を確認。CI/Pages/公開URLまで1本ずつ仕上げる。次の深掘りは独立した候補とし、今回すべて完成と表示しない。

# Cloud account safety / 2026-10-24

CONTENT_MAPと既存backlogの後続クラウド教材。cloud-account-safety、access入門20分。23教材47ルート。AWSを公開に使う個人開発者に、ルート・日常の人の操作・アプリ実行、MFA・一時認証・最小権限を分ける。IAM Identity Center等の選択肢、信頼先と引受後の権限、資源側公開、AIが届く認証、連絡先/復旧、料金通知≠上限を扱う。

AWS公式root/IAM/MFA/CLI/監査/Budgetsを確認。組織管理のルート認証の削除・強制移行・実環境の権限変更を行わない。GetCallerIdentityは読取の実例で、利用者の情報を取得したりAIへ貼る必要はない。追加JSはダミー主体の分類だけで全ARN/IAM判定器ではない。成功やロール名を安全性/権限/MFAの証拠にしない。

DOJ2022-06-17公表を参照し、2019摘発と評決公表を区別。設定不備を悪用したデータ/計算資源の不正利用を説明し、ルートやMFAの設定・防止可能性を推測しない。攻撃/走査/削除コマンドなし。

6実テキスト図/比較3/専用猫場面/猫3、担当3と証拠付きチェック。accessテーマとsoloシリーズ、関連とreview-mapへ追加。README/LICENSE/URL/基準維持。次のuploads/billing等は独立した未完了候補として区別。

型87/build47/46テスト予定、機構/コード/結果欠落とダミー主体の不正/別account/不明形式を検査。CUSTOM診断後FULL47×4、全ブラウザ/200%、記事4幅/キーボード/JSなし/画像/検索/テーマ/前後画像/目視、CI/Pages/public。

## 2026-10-24 / Featured lessons and reader-first openings

User approved six illustrated homepage lessons, concise visual-first explanations and an opening that establishes reader value. Preserve #latest, existing top reading cards, new/updated feed and FIELD NOTES. See docs/superpowers/specs/2026-10-24-featured-lessons.md. Implement in isolated mini worktree; full mapped audit and browser review required before publication.

Featured requirements implemented: typed six-card data and shared art, current metadata, #latest preserved, reader-first opening/format rules. Evidence: design/FEATURED_LESSONS_REVIEW.md and featured-final-full. Final FULL errors 0; eight unchanged color warnings. 320px/200% existing guide overflow fixed without hiding content.

## 2026-10-25 / Reader-first navigation and authoring-only design guide

Approved by user: three audience/purpose entries (AI use, build apps, operate services) plus visible entry/practice/advanced prerequisites. Unify duplicated recommendation sections, retain article URLs and all eight recommended lessons, compact themes/updates. Keep the design guide source and assets, but omit its public route/footer link; validate it separately in a local-only preview without reducing thresholds. Plan: docs/superpowers/plans/2026-10-25-reader-navigation.md. General user is not synonymous with beginner. Do not change unrelated uploads work or #30/#31 content.

Implementation/evidence: READER_NAVIGATION_REVIEW.md, navigation-public-full and navigation-guide-full. Three real audience hubs and 23 explicit prerequisite notes; all eight recommendations retained. Public49 routes/GUIDE1 route checked separately at all four widths. Production guide absent; source and CI preview retained.

## 2026-10-25 / Reader navigation release confirmation

Release completed 2026-10-25: PR #34, merge f7ba4fc99d662ae6366b43f88402aa7a5eeec125, CI 40140283928 and Pages 40140345680 succeeded. Live smoke passed all 49 public routes, all 23 prerequisite headers, 3 audience hubs / all stages, eight recommendations, four-width keyboard/text200/old-query checks and no-JS stage links. The public design-system URL returned HTTP404; its source, preview build, link checks and GUIDE FULL remain. See navigation-public-full/public-report.json.
## AIレビューの合格と確認項目（2026-10-25）

| ID | critical要件 | 対象 | 確認方法 |
|---|---|---|---|
| AR01 | 1回の合格が保証しないことを、場面→図→事例→演習でつなぐ | ai-review-trust.mdx | 9coverageと内容レビュー（AI_REVIEW_TRUST_REVIEW.md） |
| AR02 | 再現実験の数字と限界をresearchと一致させる | 事例の節・表 | README/prereg/scoring/aggregate.jsonと照合、2回の組み合わせは再計算 |
| AR03 | 既存部品で図と比較を作る | ReviewVisual / ReviewComparison / review-diagrams.ts | LessonDiagramとfailure-comparisonの再利用、FULLと目視 |
| AR04 | 固有名・家族構成・再現手順を載せない | 本文 | 目視の読み直し |
| AR05 | 320/375/768/1280px・200%・キーボード・JSなし | 新記事と全ルート | ai-review-full と article-report.json |

AR01–AR05は確認済み。挿絵は承認済みreview-workbench-sceneの再利用で、新しい画像は追加していない。

## 2026-10-25 / Approved theme-first design proposal

User approved outputs/site-design-proposal.html and its journey map, then explicitly asked to implement while retaining existing FIELD NOTES styling. Inline level filters, informative topic cards and direct article names replace mandatory reader gateways on the homepage. Original strong orange band and five recent updates required. Theme destinations must expose actual lessons immediately. Preserve IDs, article bodies, new AI review lesson, source guide and old bookmarks; use existing tokens and full public/guide validation. Plan: docs/superpowers/plans/2026-10-25-theme-first-home.md.


## Issue #36 / OGP（2026-10-25）
ユーザー指定のFIELD NOTESカード仕様を実装。Shell headへ全ページのOGP、教材はtitle/summary/article、他は既存title/description/website。URLはsite/base。生成PNG1200×630は既存ロゴA・LessonSceneの承認素材から作り、紙・黒・オレンジ帯のみ。日本語ゴシックはsans-serif fallbackをNoto Sans JP（OFL）で固定しglyph path化、画面のtokens/CSSは不変。全HTML/画像/本文の不変・check/build/test・FULLとGUIDE FULL・目視を記録。1コミットでPR、マージ/公開はrequest-qa後に別途。

## 2026-10-25 カードの密度と構図
承認済みの文章主役/側面挿絵を実装。8テーマのポーズ/道具・向き・左右を明示指定し、教材一覧/おすすめ/場面入口にも分散。既存本文とOGPは維持。新規の全幅監査と検索/操作/目視を記録してからレビューへ。

### 最終承認の反映
- 文字＋脇の絵に全カードを揃える案、図記号と小さな尻尾中心の案は不採用。2026-10-25に場面画/のぞく/歩く/下部の場面画を混ぜる密度のある案を承認。
- トップとテーマ一覧8件へ5構図、教材一覧全24件とテーマ内教材へ承認済み素材、おすすめ先頭3件へ指さす/場面画/歩くを割り当てる。新規画像生成・左右反転はしない。
- すべてのテーマの教材/検索用データを維持。重複する汎用CTAを削り、テーマ見出しと代表教材を入口とする。1教材のテーマや絞り込み結果1件はその記事へ直接移動。
- 学習ルート3入口は3ポーズと場面固有リンク1つ。段階リンクは移動先のページで1組だけ提示。
- 機械証拠: `scripts/reader-navigation.test.mjs`。検証/目視記録は `design/UX_REVIEW.md` と `design/audit/2026-10-25/card-composition-*`。

## 2026-10-25 ヘッダーのGitHubボタンを削除
読者の主要な回遊に不要な右上のGitHubロゴ/リンクを共通Shellから削除。専用CSSを取り除き、サイト名とメインナビだけの配置へ。OGP・フッターのMIT License・記事の一次資料リンクは維持。全公開ルートと制作見本を最新ビルドで検証する。

## 2026-10-25 サイト構造の確認
全公開50ページと制作見本はShell経由でヘッダー/フッターを共通化済み。ナビの表示と所属先判定をsite-navigation.tsへ集約し、start/配下3ページの「学習ルート」選択漏れを修正。生成全ルートの共通枠一意性と選択状態を検査。CSSの大規模整理は公開条件にせず、保守上の課題として記録する。

## 2026-10-25 テーマカードの3列化と全体表示

- 要求: PCはおすすめ教材と同様に3列。8テーマを保持し、3・3・2で表示。単体猫だけでなくテーマが伝わる図、顔を切らない絵。
- 原因: scene-bottomの112px固定帯とcoverが顔を切り、絶対配置ポーズと左右分割が余白・文字位置を不統一にしていた。
- 設計: 絵→教材数→見出し→説明→実記事リンクの共通順。3列/2列/1列。4枚は承認済み場面をcontain、4枚は異なる既存ポーズとHTMLのテーマ手掛かり。文字200%時も領域が伸びる。
- 範囲: TopicCards、テーマ割り当て、回帰検査、素材ガイド。本文・検索レコード・OGP・出版社表記は維持。
- 検証: check/build/test、4幅の実ブラウザ配置・画像表示・絞り込み、公開FULL/GUIDE FULL。見た目の採用確認までは公開しない。
- 記録時点: カードのマークアップ初稿の作成後に追記。実装前記録の順序を守れなかったため、以後の割り当て・検証前に要件を固定。

## 2026-10-25 承認済み世界観イラストへの差し替え
- ユーザーがcard-world-previewを承認。development/secrets/connections/operationsのポーズ＋ラベルを新規承認の場面画4枚へ差し替える。8テーマ、3/2/1列、文章とリンクは維持。
- 原本PNGと生成記録、承認日、用途を素材台帳へ保存。Web用480/960 WebPを作成し、既存の本文/OGPの画像割り当ては変更しない。
- ラベル用DOM/CSSと不要なレイアウト指定を削除。場面はcontainで全体表示。新しいCardArtの種別はテーマの独立画像を指定し、他のカードへ波及させない。
- check/build/test、画像寸法/台帳/割り当てテスト、公開/見本FULL、4幅の画像/絞り込み/文字200%を実施する。

## 2026-10-25 全教材カードの画像枠統一
- 指示: 全ての教材カードの画像サイズを揃え、画像周囲の余白をなくす。テーマ、おすすめ、教材一覧、テーマ内検索、学習ルート/シリーズ、関連記事、本文内ReadingCardと入口カードを対象とする。
- 原因: 部品ごとの128/144px固定高、ポーズだけの小枠、画像外側padding、横並びが混在していた。
- 設計: CardArtに3:2の画像枠を集約し、全画像はカード上端・左右端に接して表示。共通image-card/card-copyで余白は文章側のみ。承認済み3:2場面画を使用して無理な切り抜きと単体ポーズの空欄を避ける。本文内の案内猫・図は維持。
- リストはPC3列/中間2列/スマホ1列、本文幅の関連記事は2列/1列。読順と全リンク/検索記録は維持。画像が全幅1320pxになる過大な単列を避ける。
- 検証: 全カード種別で画像幅=カード幅、上端/左右余白0、比率3:2を全4幅のDOMで測定。既存テスト、画像承認/原画比率、検索/キーボード/文字200%、公開/見本FULLと目視、別AIレビュー後に公開。

### 同日の追加指示: noteの記事カードと教材ごとの別イラスト
- note公式「登録画像の推奨サイズ一覧」を参照。画像枠を1280:670（約1.91:1）へ変更。上端・左右の余白なしは維持する。
- 24教材の既存原画17場面を確認。重複する7教材（basics/commands/mcp-permissions/agent-permissions/php-october-2026/checklist/operations）には個別の新しい場面を生成。同一教材の再登場は同じ絵を使い、異なる教材同士で絵を流用しない。
- 原画は保存し、表示では重要部が入る位置を指定。7新作は横長表示の中央安全域を生成指示に含め、カード実画面でも顔と重要な道具を確認する。note公式参考URL: https://www.help-note.com/hc/ja/articles/360000231642

### 同日の追加指示: OGPも教材カードと同じ挿絵
- lessonCardSourceを唯一の参照元にして24教材の共有カードにも同じ固有画像を使う。1200x630 PNG、左タイトル/右挿絵、ロゴA＋Tsukineko、オレンジ帯のみの既存仕様は維持。
- 右側の縦長領域では画像ごとの焦点位置を指定し、猫が枠外へ落ちないよう生成・目視する。原画自体は変更しない。OGP全件の画像参照一致/重複なし/寸法/ハッシュと焦点範囲のテストを追加。

## 2026-10-25 個別記事リンクの肉球マーカー
- ユーザーがカードの見やすさを承認し、個別記事の遷移先が分かるよう左に肉球アイコンを依頼。
- ArticleLabelを共通化し、承認済みpaw-orange-64.webpを20pxで表示。飾りはalt空/aria-hidden、文字は実テキストのまま。テーマカードの記事リンクは本文16pxと下線でテーマ名と区別する。
- 教材一覧/テーマ内/おすすめ/ReadingCard/関連記事の個別記事タイトルにも同じマーカーを使う。テーマ名・学習ルート等のグループリンクや画像枠には付けない。OGPは維持。
- 画像枠はdata-card-mediaで検査し、肉球を記事の場面画と混同しない。キーボード、フォーカス、全4幅、文字200%、公開/見本FULLを確認する。

- 追加点検でLearningContextの「次に読む」に旧画像枠/旧参照元が残っていたため、共通CardArtとlessonCardSourceへ統合。ルート変更のクライアント処理はタイトル本文だけを更新し、肉球を消さない。個別記事でなく一覧へ戻る場合は肉球を非表示にする。

## 2026-10-25 フッターからトップへ戻る
- 共通Shellのフッターロゴとサイト名を、baseを含むトップへのリンクにする。見た目を保ち、キーボード操作と44px以上の領域を確認する。全ページに同じリンクを出す。

## 2026-10-25 PCのLPを山岳背景で囲む
- 承認済み案:左右へつながる山岳パノラマを画面固定。中央の紙面は最大1200pxで通常スクロール。トップだけに適用、スマホは外側余白なく全幅を使う。
- 素材は承認イメージから背景用に派生生成し原本・指示・配信版を保存。本文の可読性とカードの統一枠、ロゴ、OGPを保持。画像は装飾、PCのみ読込。画面幅・スクロール・画像リクエストを実測する。

## 2026-10-25 クリエーター紹介と利用条件
- 承認済みの紹介案をトップ末尾・about・記事末尾へ。note/Zenn/X/問い合わせを共通化、Tsukineko表記と正式ロゴを使用。新しい個人マークやSNSプロフィールの推測はしない。
- コードのMIT本文を保ちつつ、本文・独自図解・ブランド素材の適用範囲を別記。過去のMIT許諾・第三者条件・法定引用を尊重し、AI生成物の独占権を一律保証しない。選択/コピー/右クリックを妨げない。
- 記事へ著者名と元記事URL、利用条件を表示。独自ドメイン/非公開化/監視/通信機能は追加しない。

## 2026-10-26 GA4で流入・閲覧・サイト内検索を計測
- ユーザー提供の測定ID G-Q83DQP6PS5（専用ストリーム16202145101）を共通Shellへ。検索語は教材改善に使うため拡張計測ONを維持。標準ページビュー/検索イベントを独自イベントで重複送信しない。
- 本番ビルドかつ本番origin/base内だけでGoogleタグを読む。開発・localhost/別ホストのpreview・制作見本では通信しない。広告向けシグナルは無効、独自の入力収集やUser-IDは追加しない。アクセス解析の説明をprivacyと共通footerへ。
- IDの存在だけで受信完了と扱わず、タグ初期化・通信・検索語・拒否機能/通信失敗時のサイト動作を確認。GA管理画面の集計は閲覧権限がないため別途確認。

- 実タグ検証でURL訪問のview_search_resultsは取れるが、画面内検索の履歴更新では検索語イベントが取れないことを確認。トップ/一覧の検索確定時だけplaybook-searchを発火し、標準のsearchイベントで補完する。手動page_view/view_search_resultsは送らず、確定検索(search)と結果URL閲覧(view_search_results)を別集計とする。

## 2026-10-26 SEO・AI検索監査
- 全52ページの実DOM監査で説明文5ページ共通・タイトル1組重複・JSON-LD全ページなし・サイトマップ404を確認。canonical/H1/本文SSR/内部リンクは維持。root robots404は遮断ではない。Search Console/実ユーザーCWVは未確認。
- 著者/発行者・記事の公開/内容更新日・パンくずを、表示中の情報と一致する構造化データへ。説明文と検索結果用タイトルを固有化。ビルドに基づくsitemapを追加し日付の水増しをしない。
- モバイルラボのトップLCP3.8秒・画像配信量を改善。元PNG/WebP/OGP・絵の構図を維持し、AVIFと対応ブラウザ向けsourceを追加。動的な次記事も同じ画像を保持する。
- 特別なAIファイルや構造化データで掲載を保証しない。公開URLや著作権の方針、GAの本番限定・検索イベントを維持する。
- 最終検証: check/build/test・制作見本成功、公開FULL3324/0error/4warning・見本60/0error/4warning。全212画面/文字200%/キーボード4幅/次記事68組を確認。証拠はdesign/audit/2026-10-26/search-*、運用はdocs/SEO.md。

## 2026-10-26 セキュリティ更新記事の先行公開
- ユーザー承認: 記事公開と日報取得・自動公開基盤を分離。この記事PRは一次資料照合・別AI QA・CI・本番確認を経て先行公開し、基盤は別PRに保持する。
- 更新一覧→修正内容を先に示す詳細→既存教材。承認された表ののぞき猫・確認カードの歩く猫と短い導入を既存素材で再現。公開データは実行コードのないJSONのみ、非公開日報をビルドへ入れない。

## 2026-10-26 全ページでPCの山岳背景を共通化
- 承認: PCは全ページで固定山岳背景と中央1200px紙面。スマホは全幅・背景画像通信なしを維持。
- Shellの背景既定値をONにし、トップ専用の指定を外す。CSS・背景画像・本文幅の定義は追加しない。
- 全公開ルートの生成HTMLで背景の存在を検査。FULL/制作見本とブラウザ、広いPC幅での固定位置・中央紙面・スマホ通信を確認して公開する。

## 2026-10-26 更新記事の骨格を既存教材へ統一
- ArticleFrameで外枠・ヘッダー・PC目次/スマホ折りたたみ目次・本文位置を共有。既存教材のDOMクラスと本文640pxを維持する。
- 更新記事の表→対象→対応、猫・安全な確認案内・一次資料・日付は保持。記事の内容更新日をレイアウト変更で進めない。
- 自動公開基盤と画像の作り直しは変更範囲に含めない。全幅検査と既存教材の比較で検証する。

## 2026-10-26 承認済み更新記事プレビューの反映
- ユーザー承認: PCは細い目次160px/間隔32px/表約928px、コンパクトな冒頭、発表・最終更新を主表示。掲載・確認日は補足へ。
- スマホは修正1件ずつの表示、対象と説明を読みやすく配置。猫・山・紙の世界観、本文の事実と日付を維持。
- ArticleFrameのupdate variantで適用し、通常教材はstandardを維持。自動公開や新素材は対象外。

## 2026-10-27 Tailworm
承認済み更新記事構成。共通枠・機能表・SSH比較図・接続先確認・役割別対応。研究者と公式、未確認を区別。既存猫を再利用。FULL・独立QA・CI・本番確認後公開。

## 2026-10-27 歩く猫の接地
猫を置くcheck-introをカードと同じ40em幅へ制限。PCの広い記事列右端へ猫が離れる問題を修正。既存歩行画像と足元のオフセットは維持。320/375/768/1280/1920でカード幅・右端・足元・文字重なりを確認。

## 2026-10-28 Warpログ確認ガイド
承認済み原稿を新着・更新へ追加。事故の一次照合未完了を明示し、公式の通常仕様と報道を分離。学習・機能保存・テレメトリの3分岐図、仕様差異、共有と伏せ字の限界、役割別確認。既存猫と共通update枠を使う。非公開日報の本文・識別子を公開しない。FULL・独立QA・CI・本番確認後公開。

## 2026-10-31 Cursor拡張の配布事故
ユーザー承認の速報確認ガイドを新着・更新へ追加。特定の配布元・2版・OS・期間を冒頭へ。現在の版と過去の導入を区別し、該当/未確認/別経路の判断、GUIでの確認、役割別対応と証拠を示す。公式の単一IOC不在を安全保証にしない。既存update枠・承認済み猫・OGPを再利用し、自動公開基盤は変更しない。FULL/制作見本/独立QA/CI/実URL確認後に公開。

## 2026-10-31 Cursor記事の読者案内改善
ユーザー承認の読者レビュー4点を反映。対象4条件を冒頭へ集約、実画面と区別した模式図、現在と過去の確認、結果別行動、常時表示の個人向け相談文、用語の説明へ整理。外枠・猫・一次資料と安全上の区別は維持。

## 2026-11-02 外部の手順・モデルコード
人の依頼による2本の記事追加。AIRのREADME実行経路とPlutoのモデルコード実行を分け、公式仕様と研究者報告を区別。読むだけの確認、権限の境界、相談文、証拠、相互リンクを設置。既存ArticleFrameと猫point/thinkを利用。内部日報や悪性配布先・実行コマンドは掲載しない。

## 2026-11-09 更新一覧の専用イラスト
新着・更新で共通の絵が連続していたため、セキュリティ更新のカード21枚を各記事に合う別の場面へ変更する。黒猫の顔立ち・彫刻調の世界観・既存カードの寸法を保ち、元PNGと生成指示は制作フォルダに保存。サイトには480/960幅の配信用画像を置く。記事IDとの一致・画像の重複・実画面を確認して公開する。

## 2026-11-18 Claude Codeのリポジトリ設定改変
GTIG報告の侵入事例と、Claude Code公式の設定・フックの一般仕様を分け、利用前の設定確認、変更レビュー、PATの棚卸しへつなぐ。更新JSONは既存の読み込み・更新日順の表示を使う。専用カードには、黒猫が道具を動かす前に設定帳を読み、見覚えのない紙片に気づいて首をかしげる場面を描いた。元PNGと生成指示は制作フォルダ（リポジトリ外）に保存し、480×320・960×640のWebPを用意し、960×640には元のWebPより小さいAVIFも配信する。既存テストで記事生成・参照先・更新カード間の画像重複と配信寸法を確認する。

## 2026-11-22 MONAI Labelのアップロード先の確認
Amazonの事例報告とMONAI Labelの公開勧告を参照し、保存先の制限、実行ユーザー、公開時の認証の確認へつなぐ。勧告の修正版欄と、0.8.6に含まれる修正PRの確認結果を分けて記載する。専用カードは、医用画像の研究室で黒猫がファイルの行き先を示す矢印に気づく場面。承認済みのAPIキー挿絵と考える黒猫を参照し、元PNGと生成指示は制作フォルダに保存した。配信は既存の3:2の枠に合わせた480×320・960×640のWebPと、軽量な960×640のAVIFを使う。

## 2026-12-01 accumulated updates

22 new public updates and three matching follow-ups reuse the existing article frame. Article-specific card images remain 3:2 at 480×320 and 960×640. No navigation, branding, or automation redesign.

Text-only 200% at 320px exposed unbroken technical paths in action-list spans on NuGet, Signal, APIM and Optimizely. DOM text ranges exceeded the viewport while their containing spans did not; action-list wrapping resolves NuGet and Signal. APIM and Optimizely also contain long Latin product names in the H1, requiring the same emergency wrapping on update article headings. Preserve content and font size; add wrapping rather than hide overflow. Validate normal and 200% display, all routes/full widths, keyboard, build and regression checks.

The full audit also identified short Japanese final lines in comparison cells, including the existing MONAI article, and the authorities eyebrow. Comparing normal, pretty, and auto-phrase wrapping showed auto-phrase keeps phrase endings together (last lines increase from about two to 8–17 characters). Use phrase-aware wrapping for these prose cells and update eyebrows without changing text, font sizes or audit thresholds. Rebuild and repeat FULL after the final asset build; earlier diagnostic runs overlapped a build and captured transient missing pages and are not release evidence.

## React2Keys 更新情報（2026-12-02）

CloudSEKの公表と公式修正情報を既存の更新記事枠で案内する。更新一覧には、接続された機器群を探検猫が見渡す承認済みの `field-notes-hero` を全景のまま専用配信用画像に変換して使う。割り当ては `DEC01_ART_ASSIGNMENTS.json`、配信寸法と更新カード間の画像の重複は `scripts/security-updates.test.mjs`、表示検査の対象は `review-map.json` に記録する。

## 2026-12-03 source-verified article updates

Use the existing security-update frame for one new Docker Sandboxes article and matched CISA/React2Keys updates. Preserve factual announcement versus publication dates and researcher demonstrations versus observed incidents. New article title and lead state the product, failure and reader action. Public data only; no private environment inventory. No changes to intake, automation, or shared UI.

New card uses canonical GitHub explorer-cat references, low body proportions, paper/sepia/vermilion palette, 3:2 at 480×320 and 960×640. Original, exact prompt and anatomy inspection in illustration-library/dec03-docker-card.json. Paper-strip interaction provides gentle humor; no text, logo, frame or extra limbs. Mandatory full-route/all-width, keyboard/text200/visual and independent editorial review before release.

## DOMPurify の更新情報（2026-12-05）

既存の更新記事枠で、3.4.18 と 3.5.0 の修正範囲、確認時点の npm latest、間接依存のロックファイル、対象となるテンプレート処理を案内する。更新カードには承認済みの `review-workbench-scene` を割り当て、480×320・960×640 の専用 WebP と AVIF を配信する。割り当ては `DEC01_ART_ASSIGNMENTS.json`、表示検査の対象は `review-map.json` に記録する。寸法と更新カード間の重複は `scripts/security-updates.test.mjs` の検査対象。

更新一覧（`/updates/`）の 320・375px で確認された横はみ出しに対応し、タイトルの設定名の前後に空白を置いて折り返し位置を確保する。記事ページの概要は設定名を日本語で説明する。全要素の文字サイズを2倍にした際の 320px の計測結果と再確認の担当は `UX_REVIEW.md` に記録する。

## ARTEX の続報（2026-12-08）

既存の ARTEX 更新記事に NebuSec の ArtexPot 調査と、11月13日付 FLASH に続く FBI の12月5日付 PSA を追加する。テストコンテナ内の実験結果、公開ハニーポットで観測した権限、FBI の推奨、記事から導いた運用上の確認を区別する。既存の権限教材へ案内し、攻撃の再現手順は掲載しない。

既存の記事枠・画像・URLと初回公開日を使い、更新日と確認日を12月8日とする。型・ビルド・テスト、FULL の全画面・全幅、生成 HTML のトップと更新一覧、共有カードの参照先と寸法を確認する。機械検査と公開前の確認は UX_REVIEW に記録する。

OGP 画像には更新情報共通の共有カード（既存仕様）を使う。

## 2026-12-08 public backlog

Publish twelve source-verified incident/advisory articles and update the existing Node.js article with the December release announcement. Preserve the existing brief frame, public-only facts, event-first lead, affected usage and conditional actions. Separate Astro authorization from image XSS; reconcile already published DOMPurify and ARTEX without duplication. No intake, automatic publishing or shared UI changes.

Cards: twelve distinct 3:2 scenes using the canonical GitHub explorer-cat body/face, cream paper, sepia ink and vermilion backpack. Original PNG and exact prompts plus individual limb inspection are retained; 480x320 and 960x640 WebP/AVIF deliveries. Trace two forelegs, two hindlegs and one tail at original and card size. No reused generic card, text/logo/border, cropped ears or extra limbs. Full current route/width audit, manual keyboard/text200/visual review and independent editorial review are required before publication.

Update-index text200 correction: the existing DOMPurify identifier can exceed the intrinsic grid width at 320/375px after text-only enlargement. Keep the two-column/mobile one-column layout and copy; allow card-copy min-width:0 and overflow-wrap:anywhere rather than shortening titles or hiding overflow. Verify the whole index at 320/375/1280px with normal and text-only 200%, all filter buttons and representative long-title card. Rerun FULL after rebuilding.

## HashiCorp CIの続報の追記（掲載 12/8、更新 12/9）

| 要件 | 実装・確認先 |
| --- | --- |
| 12月8日の公式更新、Aikidoの観測と認証情報の推定、未公表事項を区別する | `src/data/security-updates/hashicorp-ci-2026-12.json` の事案表・確認範囲・出典。発表は12月7日、#85での掲載は12月8日、続報の追記と確認は12月9日 |
| 版固定・公式配布元・自動更新の一時停止・ログ確認はHashiCorp、リリース経路の照合はAikidoの推奨として示す | 同JSONの読者別の確認項目と関連教材 |
| 既存の同一事案のURLと専用カードを使う | `design/review-map.json`、`design/assets/illustration-library/dec08-cards.json`、`public/images/avif-delivery.json` に登録済み。480/960のWebPとAVIFを共用 |

検証記録は `design/UX_REVIEW.md`。公開判定には独立レビュー、FULL検査、キーボード・文字200%・目視確認が必要。

証拠（Claude、2026-12-09）：check・build・test 通過、design:audit CUSTOM 375/1280 error 0、FULL 488画面 error 0（既存警告8）、文字200%・キーボード・目視、OGP は共通カードで og:title/description/alt が記事と一致。詳細は `design/UX_REVIEW.md` の同日の節。

## GitHub の偽ダウンロードと偽スキル（2026-12-09）

| 要件 | 実装・確認先 |
| --- | --- |
| Socket と AIR Security の観測、各社の推定、未確認の影響を区別する | `src/data/security-updates/github-mops-stealer-2026-12.json` の事案表・確認範囲・出典。掲載日・確認日は12月9日 |
| 導入前の配布元・同梱物・実行内容の確認と、実行後の復旧を案内する | 同JSONの対応欄。侵害指標は Socket の報告へリンクする |
| 既存の更新記事枠で記事・一覧・トップの導線を確認する | `design/review-map.json` と生成HTML |

カード画像の原本・生成指示は `design/assets/illustration-library/dec09-mops-card.json` に記録する。配信画像は480×320・960×640のWebPとAVIFを使う。

証拠（Claude、2026-12-09）：一次資料（Socket・AIR Security）を Codex と Claude の両方が本文で照合。check 0/0/0・build 123ページ・test 全通過、design:audit CUSTOM（記事・新着一覧・トップ × 375/1280）96 passed / error 0、FULL（123ページ×4幅＝492画面）7864 passed / error 0（既存の警告8件のみ。この記事は含まない）、文字200%・キーボード（320/375/1280）・目視、OGP は共通カード `ogp/default.png`（1200×630）で og:title・description・alt が記事と一致。詳細は `design/UX_REVIEW.md` の同日の節。

## ARTEX の続報（2026-12-09）

既存の ARTEX 更新記事に、CrowdStrike が報告した Apereo CAS の侵害、Apereo の修正告知、Fortra の Cobalt Strike ライセンス失効を追加する。CAS の観測事実と侵入口・AI 利用に関する評価を区別し、Fortra での AI の具体的な使われ方は未公表と記す。認証基盤の更新確認、秘密の入れ替えの準備、通信制限と監視を読者の確認項目に加える。

既存の記事枠・画像・URL・初回公開日を使い、更新日と確認日を12月9日とする。公開前の検証は UX_REVIEW に記録する。

証拠（Claude、2026-12-09）：CAS の件は CrowdStrike（12月7日）と Apereo（9月8日）の本文を Codex と Claude の両方が照合。Fortra の2ページは Codex が本文を読み、Claude の取得は HTTP 403 で照合できなかった。check 0/0/0・build 123ページ・test 全通過、design:audit CUSTOM（記事・新着一覧・トップ × 375/1280）96 passed / error 0、FULL（123ページ×4幅＝492画面）7864 passed / error 0（既存の警告8件のみ。この記事は含まない）、文字200%・キーボード（320/375/1280）・目視、OGP は共通カード `ogp/default.png`（1200×630）で og:title が記事と一致。詳細は `design/UX_REVIEW.md` の同日の節。

## 2026-12-10: source-verified pending articles

Publish four individual incidents/advisories (ws, Kubio, Apereo CAS, Fortra). Update Node.js from announcement to available security releases; restore ARTEX to its own incident/research coverage, moving CAS/Fortra into standalone pages instead of mixing mechanisms. Preserve existing URLs, canonical illustration style and article frame. New publication/update date is December 10; primary-source/editorial review date remains the actual December 9 review date. Facts are attributed and scoped, not safety guarantees. No intake, automatic-publication, main checkout or operational configuration changes.

Four distinct 3:2 cards at 480x320/960x640, cream/sepia/vermilion, exact canonical explorer references. Original PNG, prompts, roles and individual limb trace saved in dec09-cards.json. Check two forelegs, two hindlegs, one tail; face/palette/crop at original and card size. All current routes and four widths FULL, manual keyboard/text200/visual, independent manuscript and visual review, exact-head CI and normal production URLs required.

## 残件の独立した脆弱性5件（2026-12-10）
一次資料の対象・修正版、既出との差を確認。事実→読者→確認→結果別対応を独立編集レビュー。原本の探検猫を参照した別場面5枚、横3:2・480/960px・手足と顔を原寸とカード寸法で検品。全経路4幅、文字200%、キーボード、制作見本は新状態で確認する。日報や自動公開とは分離。

## 2026-12-10 uploads lesson

Complete the remaining PR68 manuscript in an isolated current-main worktree. Copy only the new lesson/diagrams/comparison/example and existing individual art; do not overwrite old shared files or reuse old audits. Start with the historical GitLab/ExifTool fact, then reader task, acceptance/processing/storage boundaries, safe dummy observation and expected results. Separate URL issuance authorization from bearer possession, mark unknowns and solo-operator escalation. Preserve current FIELD NOTES components; add real paths/series/reader journey and upload visual validation rather than exempting the lesson. Reuse existing character without redrawing; 3:2 deliveries and full ears/paws. Full route/width audit, JS-disabled functionality, keyboard, text200, images, independent editorial/visual review, exact-head CI and deployed URL evidence required.

## 2026-12-10 ClickFix・暗号解析ポリシー・HCP Terraform続報

| 要件 | 対象 | 確認方法 |
| --- | --- | --- |
| 公式発表、報道、未確認事項を出典と時点で示す | 新規2件とHashiCorp既存記事への続報 | 提供された事実確認メモとの独立編集照合 |
| 新規2件に承認済みの異なる場面を割り当て、HashiCorpは既存画を使う | 更新一覧・詳細・素材台帳 | 480/960のWebP・AVIFと更新カード間の重複を検査 |
| 新規の詳細2経路を公開検査に含める | review-map.json | check・build・testと公開FULL。表示、キーボード、文字200%の確認状況はUX_REVIEWに記録 |

## 2026-12-12 Python http.client の更新記事

| 要件 | 証拠 |
| --- | --- |
| 告知、影響範囲、修正の配布状況を明示する | `src/data/security-updates/python-http-client-2026-12.json` の事案表・確認範囲・一次資料。10月記事とは対象機能と更新判断が異なるため独立掲載。 |
| 長さの食い違いを示す記事固有のカードを使う | 長さの異なる2枚の紙を見比べる構図を保ち、APIキー挿絵と修正版表情を参照して猫の顔を修正。生成指示と、原寸・480幅で正本と顔を比較した結果は `design/assets/illustration-library/dec12-python-http-client-card.json`。 |
| 既存カードと同じ配信形式と確認対象にする | 480×320・960×640のWebPとAVIF、配信台帳、`design/review-map.json` の記事ルート。 |

## 2026-12-12 unzipperの勧告データ更新
日報3件は既出と照合済み。新規記事を水増しせず、unzipperのGitHub Advisory Databaseの変更を既存記事へ反映。対象0.12.4以下・修正0.12.5、開発元の古い欄は別に説明する。既存の構成・カード・URLを保持。全文編集レビュー、全経路全幅・文字拡大・キーボード・表示と本番を確認。
