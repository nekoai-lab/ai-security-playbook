# FIELD NOTES v1.1 公開前の確認記録


## A案カード・教材検索・運営者フッター（2026-10-25）

ユーザーがA（PC・スマホとも上部に大きな横長の絵）を承認。トップ/テーマ一覧の8カードを拡大。教材一覧は2本だけだった画像表示を24本へ。既存のLessonScene正本からLessonArtを使用し、新しい絵・書体・色は作らない。画像は2:1・object-position40%、PC3列/中幅2列/スマホ1列。縦長になる分、既存の12件ページングと絞り込みを維持。ルート/シリーズ等は既存のLessonCard表示を保つ。

TsukinekoはOGP #39と共通フッターに限定。サイト内カードへ名前/マークを反復せず、フッターのロゴAと「制作・運営：Tsukineko」で運営主体を示す。リポジトリ内で別のTsukineko名の素材は見つからず、ユーザーが確認した正式ロゴAを使用する。

MPC/全角/エムシーピーをMCPとして照合。AMPC等の無関係な部分文字列は同義化しない。4表記とも同じ5件・MCP教材リンクあり。語に合う教材があるのに条件で0件の場合、語を残してテーマ/段階/種類（トップは段階）を解除できる。0件時のaxeで見つかった結果領域のARIA不備はregion roleで修正。

check（102ファイル0件）/build（50ページ）/test、制作見本build/check成功。公開FULL3196passed/error0/既存warning4、GUIDE FULL60passed/error0/既存warning4。全204画面のaxe・実行エラー・はみ出し0、375px全ページ文字200%。4幅で検索4表記、条件解除と語の維持、戻る、キーボード、検索状態のaxeと文字拡大を確認。0件状態のCUSTOMもerror0。画像上部・比率2:1と実幅（320pxで288px、1280pxのテーマで588px）、全24画像デコード、ページ2、no-JS全24件、カード内署名なしと全50ページのfooter publisherを確認。PC/スマホとフッターを目視。

旧5教材の編集基準移行と、commands/制作見本の計8件の色数注意は別課題として維持。検査基準の緩和・失敗の除外なし。画像と検査記録はdesign/previews/library-discoveryと同日のcatalog-search-* / library-poster-report。OGP #39と別PR、マージ・公開は未実施。

## 要件と証拠

| 要件 | 実装と確認 | 証拠 |
|---|---|---|
| R01 ガイドの拡充 | 12節、ページ構成・スマホ・MDX制作・品質。12リンクを実際に操作 | design-system.astro、ブラウザ記録 |
| R02 正式ロゴA | ヘッダー・favicon、縮小・単色・余白の見本。画像読込確認 | BrandMark、public/brand、identity画像 |
| R03 案内役C | 学習入口・教材末尾。主要操作を妨げない配置を確認 | ExplorerNote、companion/lesson-end画像 |
| R04 既存ハーネス | 契約・要件追跡・実行コマンド・before/after。全28条件のerror 0 | release/VALIDATION.md |
| R05 FIELD NOTES維持 | 紙・黒・朱色、承認済みの機械イラスト。入口・教材・制作ガイドの3型 | before/after、各画面の目視 |
| R06 脳・臓器を使わない | 承認済み機械イラストとA/Cのみ追加。教材の根拠は文章で提示 | docs/IMAGE_ASSETS.md、元画像 |
| R07 小画面・拡大・キーボード | 全7画面×4幅、代表3画面で文字200%と本文スキップ、チェック操作 | browser.json、brand-browser.json |
| R08 AIの参照負担を減らす | 約900文字の入口、変更→参照先の対応表。未知の変更は全画面へ。途中診断と公開前確認を分離 | AI_GUIDE、review-map、5つの回帰テスト |

当初のcritical 7/7と、追加のR08を確認。ここでいう達成は仕様・操作・画面の確認であり、学習効果やAIの速度改善の実証を意味しない。

## 機械検査

- 型検査 0 errors / 0 warnings / 0 hints。7ページのビルド、base・資産・内部リンク・アンカー検査成功。
- AI参照先の選択・不明変更時の全画面への復帰・教材一覧との整合・FULL/QUICKの分離・終了コード伝播の5テスト成功。
- 7画面×320/375/768/1280pxの28条件で横はみ出し、ブラウザエラー、axe WCAG A/AA違反0。
- ロゴ・猫の画像読込、12ガイドリンク、教材チェックリスト、学習入口、キーボードの本文スキップを確認。
- 代表3画面の375px幅で、計算済みの文字サイズを2倍にしてページの横はみ出し0。すべてのスクリーンリーダーやズーム環境の網羅検証ではない。
- 全体のdesign-audit: **436 passed / 12 failed（error 0） / 56 review**。12件はすべて色数のwarning。raw出力のreview 56件は機械では判定しない項目で、下の目視確認と分けて保存した。
- QUICKは3代表画面×2幅の6条件。FULLは全7画面×4幅の28条件。QUICK/CUSTOMは公開承認の代わりにしない。

## 測定方法の修正と前後比較

共通ハーネスの測定v2を使用。検証commit 77538fa、mainへの統合32f1d1b。非公開エンジンのコードはこの公開repoへ含めない。

旧判定は、文中の強調・コード・別の段組みを同じx座標の束として扱っていた。同じ親要素に属する文字ブロックを比較し、指摘へ親・対象のDOMセレクターを付けるよう修正した。コードの明示改行と文中断片を、段落末尾の孤立行と混同しない。旧measure.jsonは元の判定を保つ。

本当の兄弟要素の2px差と短い最終行を引き続き検出する回帰を含む18テスト、共通ハーネスのCI成功を確認。しきい値と有効ルールは変更していない。旧16件の指摘減少を、すべて画面改善による効果とは扱わない。

mainの23eaa34も同じ測定v2・同じ契約・全28条件で再測定した。main-v2は291 passed / 157 failed（error 137） / 56 review、導入案は436 / 12（error 0） / 56。条件ごとの判定数であり、137個の独立した不具合ではない。以前の9/12条件の集計と直接比較しない。

## 目視と判断

共通シェルはPC・タブレット・スマホで確認。ホーム、制作ガイド、5教材の先頭・本文・末尾、表・コード・チェックリストの代表箇所を確認。画像はminiの各audit/screenshotsと /tmp/ai-security-playbook-qa/screenshots に保持する。ブラウザ確認に対応したスクリーンショットを優先し、ビルド成功を見た目の成功へ読み替えない。

| 観点 | 確認した内容 |
|---|---|
| 最初の画面 | ホームの学習開始、教材の題名と目次、ガイドの制作入口が分かる |
| 主な操作 | ホームの朱色ボタンを主操作にする。読了後は次の教材へ進める |
| 階層 | 見出し・本文・補助文字、目次と本文、出典と操作を区別する |
| バランス | Cを各カードへ反復せず、入口と読了位置に限定する |
| 世界観 | 承認済みの紙・インク・朱色・機械図を維持。脳や臓器を追加しない |
| 内容 | 教材の事実、確認日、一次資料、未確認範囲を変更しない |
| 文言 | 次の行動を文字で伝える。未実装の検索やログインを追加しない |
| 画像 | 写真は使用せず、ユーザーが承認した図像と生成条件を保持する |

主観的な好みと学習成果は機械判定と別である。ユーザーの今回の採用判断を方向性の承認とし、利用者テスト済みとは表現しない。

## 残すwarningと負担

色数warningはホーム4条件、ガイド4条件、確認コマンド4条件。学習レベルの識別・意味のある注意/危険色、ガイド内のパレット見本、コードの構文色を保つために残した。ブランドの強調色は朱色。warningの基準値は緩めていない。

スマホでは文字拡大とCの案内でスクロールが増える。詳細ガイド自体をAIの入力として毎回読む運用にはせず、短い入口から正本と必要な節へ進む。AIの参照量は減らせるが、判断時間・品質の改善率、読了率、回遊率は未測定。私的エンジンは公開CIでは実行せず、ローカル確認と公開CIを分ける制約も残る。

## 保存先

当初のbefore/finalは経緯として保持。最新の公開前判断はrelease/、同条件の旧mainはmain-v2/、今回の人による確認と限界はこの文書を参照する。READMEとLICENSE、教材の事実内容は変更していない。

## Node教材の完成見本

同日の追加実装はNODE_LESSON_REVIEW.mdを参照する。目標・確認・手元の記録をつなぎ、追加のcritical L01–L05は5/5確認。公開前の全28条件は引き続きerror 0。最新の証拠はaudit/2026-10-24/node-lessonとnode-lesson-openに保存する。

## 2026-10-24 ヘッダー更新

サイト名の1行表示と操作が分かるナビを実装。最新の検査・警告理由・目視・トレードオフは [HEADER_REVIEW.md](./HEADER_REVIEW.md)。

追加の公開文面整理・記録機能撤去・帯の文字改善後はHEADER_REVIEWの最終版とaudit/2026-10-24/reader-cleanupを参照。旧記録機能の検証記述は履歴。

## 2026-10-24 育つ教材ライブラリ

テーマと検索、目的別ルート、Node.jsシリーズ、日付と更新履歴を分離。要求対応・全18ページの検査・警告理由・導入効果と限界は [LIBRARY_REVIEW.md](./LIBRARY_REVIEW.md)。旧7ページ版の結果を現行版へ流用していない。

## 2026-10-24 個人開発・AI教材の拡充

8分野、全14教材へ。新9教材の内容・事例分類・役割別確認・品質ルール・旧教材との差分・検証は [CONTENT_REVIEW.md](./CONTENT_REVIEW.md)。

## 2026-10-24 / 読み物と図解の改訂

[READING_REVIEW.md](./READING_REVIEW.md)を現行のAPIキー教材・読了欄の確認記録とする。既存構成・資産を再利用し、5図と実コード例を追加。v2は固定見出しではなく9項目のcoverageを検査する。[FULL検査](./audit/2026-10-24/reading-final/VALIDATION.md)と同フォルダのブラウザ・操作結果を参照。旧5教材の内容移行や、全記事の読み物化まで完了したとは扱わない。

## 2026-10-24 / 場面の挿絵とNode.jsカード

[VISUALS_REVIEW.md](./VISUALS_REVIEW.md)に2つの新規挿絵、APIの8図、Node.jsのカード・比較図を記録。既存構成とPHP特集を残し、検索結果は14件のまま。[全幅FULL検査](./audit/2026-10-24/visuals-full/VALIDATION.md)とブラウザ・画像読み込み・操作結果を参照。挿絵を安全性の証拠や技術図として扱わない。


## 2026-10-24 / 記事の猫ガイド

[CAT_GUIDES_REVIEW.md](./CAT_GUIDES_REVIEW.md)に確認コマンド記事への初回配置、個別透過素材、部品化、効果と負担を記録。既存コマンド・一次資料・情報確認日は維持。[FULL検査](./audit/2026-10-24/cats-full/VALIDATION.md)は全38ページ×4幅、error 0。既存の色数警告8件は残す。装飾は読解を支える役割で、安全性の保証や実測した学習効果とは扱わない。


## 2026-10-24 / 全記事の挿絵・図解と罫線の整理

[ARTICLE_VISUALS_REVIEW.md](./ARTICLE_VISUALS_REVIEW.md)に14記事の配置一覧、承認済みポーズの採用、新しい場面、図解、回遊、変更前後と負担を記録。[最新FULL検査](./audit/2026-10-24/articles-full/VALIDATION.md)と同ディレクトリのブラウザ確認を参照。過去の検査を今回の合格へ流用せず、残る色数警告8件と内容移行前の5教材を明記。罫線多用を避けるルールをDESIGNとILLUSTRATION_GUIDEへ追加した。

## 会話ログ・公開ファイル教材（2026-10-24）
- 2本追加し16教材・40ルート。編集・出典・安全境界はLOG_RELEASE_REVIEW.md、計画はdocs/superpowers/plans/2026-10-24-log-release-guides.md。
- FULL: `design/audit/2026-10-24/log-release-full`。2552 passed / 8 warning failed / error 0 / 320 manual-review。全40ルート×4幅。以前と同じdesign-system（14色）とcommands（15色）の色数警告が各4幅残る。新規警告・除外・基準緩和はない。完全無警告とはしない。
- 全40ルート×4幅のaxe・表示・pageerror・はみ出し検査成功、全40ルート375px文字200%成功（browser-report.json）。
- 全16記事×4幅、画像デコード、axe、キーボード、320/375px details全展開200%、JSなしでの本文・図解・次記事を確認（article-report.json、64ケース、既存10ポーズ継続）。
- 新規記事は4図+場面1+猫案内2をそれぞれ実DOMで確認。検索2語と3つのルート別次記事・画像を確認。375/1280pxの導入・場面・図・猫・次カードを目視し、文字・主題欠けなし。画像は480/960WebP、PNG原本は設計資産。
- 型55ファイル0件、40ページビルド/内部リンク、18テスト成功。公開URL確認はデプロイ後に実施。

## 基本解説と少数テーマの拡充（2026-10-24）
- 4本をv2の包括的な読み物に改訂、全8テーマに状況・主記事・3つの疑問と該当節・隣接テーマを追加。16教材/40ルートのまま。内容レビューと根拠はTHEME_DEPTH_REVIEW.md。
- FULL: `design/audit/2026-10-24/theme-depth-full`。2552 passed / error0 / 8既存色数warning / 320 manual-review。design-system14色・commands15色の各4幅のみで、新規警告なし。基準・除外は変更しない。
- 全40ルート×320/375/768/1280pxのaxe/pageerror/はみ出しなし、全40ルート375px文字200%成功（browser-report.json）。
- 8テーマ/4記事×4幅、24疑問のリンクとアンカー、画像、キーボード、JSなし、4記事320/375px details全展開200%成功（topic-article-report.json）。テーマの4記事はそれぞれ4図+場面1+猫2。変更前後の4テーマ/4記事を375pxで比較、375/1280pxで主入口・図・猫・文字階層を目視（comparison.json）。
- check59ファイル0件、build40ページ、24テスト成功。v2の出典map最終行を認識しない検査不具合も修正し、必須条件の欠落を拒否するテストを維持。
- 既存5件のpre-policy状態は維持し、全教材の現行内容基準適合は主張しない。公開確認はCI/Pages後に実施。

## 外部サービス停止の教材1本（2026-10-24）
- external-service-failuresを追加し17記事/41ルート。6図+開いて比べる3状態+場面1+猫3。根拠・限界・内容の編集判断はSERVICE_FAILURES_REVIEW.md、候補の進捗はCONTENT_BACKLOG.md。
- FULL: design/audit/2026-10-24/service-failures-full。2616 passed / error0 / 8既存色数warning / 328 manual-review。design-system14色・commands15色の各4幅のみ。新しいwarningなし。基準/除外の変更なし。
- 全41ルート×4幅のaxe/pageerror/横はみ出し検査、全41ルート375px文字200%成功（browser-report.json）。
- 新記事の4幅、画像デコード、3状態のキーボード開閉、JSなし、320/375px details全展開200%、検索/operationsテーマ/シリーズ次リンクと挿絵を確認（article-report.json）。375/1280pxの場面・状態図・比較・結果不明図・猫・次カードを目視。新しい絵は概念として扱い、本文とHTML図で説明。
- check63ファイル0件、build41、27テストと全ローカルリンク/画像/アンカー/base成功。過去5記事のpre-policy状態は維持し、全教材の現行基準適合は主張しない。
- 公開はPRのCI・Pagesと公開URLを確認して完了とする。

### 外部停止教材の最終内容レビュー補正
未分類HTTP失敗も一時的と表示する例を補正。503の分岐を明示し、400/404/409/500等は原因や回復を断定しない一般的な取得失敗へ。回帰テストを先に追加して失敗、修正後28テスト成功。check63ファイル0件、build41、全内部リンク/アンカー成功。
補正後FULLはservice-failures-finalで2616 passed/error0/既存色数warning8/manual-review328。新記事4幅の全画像/比較操作/axe/文字200%/JSなし/検索/回遊も再確認。全41×4幅のブラウザ検査は補正前service-failures-fullに記録し、この補正では本文の表示コードと回帰テスト、記録のみを変更。補正後の公開URLはデプロイ後に再確認する。

## 依存管理の第2本（2026-10-24）
18教材/42ルート。6図+3状態比較+新場面+猫3。根拠と限界はDEPENDENCY_UPDATES_REVIEW.md。運用の共通入口を新記事へ、update-operationsルート35分。LearningContextはシリーズ優先でpath fallbackを追加。
FULL: dependency-updates-full、2680 passed/error0/既存色数warning8/manual-review336。基準変更/除外なし。全42×4幅axe/pageerror/はみ出し、全42ページ375px文字200%成功。新記事4幅の画像/図/比較/全展開200%/キーボード/JSなし/検索/テーマ/次画像、全18記事の回遊をJS有無で確認。型67ファイル0件、build42、31テストとリンク/base/アンカー成功。公開はCI/Pages/URL確認後。

## GitHub公開前ゲートの第3本（2026-10-24）
19記事/43ルート。6図+3比較+新場面+猫3。根拠と限界はGITHUB_GUARDS_REVIEW.md。開発テーマ/公開前シリーズ/関連に接続。
FULL github-guards-fullは2744passed/error0/既存色数warning8/manual-review344、基準変更と除外なし。全43×4幅axe/pageerror/はみ出し、全43ページ375px文字200%成功。新記事4幅の画像/図/比較/全展開200%/キーボード/JSなし、URL反映後の検索、テーマと前後の次画像を確認。型71ファイル0件、build43、34テストとリンク/base/アンカー成功。公開はCI/Pages/URL後。

## キー更新の第4本（2026-10-24）
20記事44ルート。6図・3比較・専用場面・猫3。SECRET_ROTATION_REVIEW.mdに内容と限界を記録。型75ファイル0件/build44/37テスト成功。初回320px本文2箇所の折り返しを整え、最終FULL2808passed/error0/既存warning8/manual352。全44×4幅axe/overflow/pageerrorと全44文字200%、記事4幅/全展開200%/キーボード/JSなし/検索/テーマ/前後画像を確認。閾値変更・除外なし。公開はCI/Pages/URL後。

## 開発者自身の公開情報 / 第5本（2026-10-24）
21記事45ルート。6図・3比較・専用場面・猫3。内容の根拠・原典の報告との区別・限界はDEVELOPER_PRIVACY_REVIEW.md。型79ファイル0件/build45/40テスト成功。初回の本文/比較見出しの孤立文字を修正し、最終FULL2872passed/error0/既存warning8/manual360。全45×4幅axe/pageerror/overflow、全45ページ375px文字200%、修正後記事4幅/全展開200%/キーボード/JSなし/検索URL反映/テーマ/前後画像成功。目視あり。しきい値変更と除外なし。公開はCI/Pages/URL後。

## 追加5本の公開確認完了（2026-10-24）
1本ずつCI/Pages/公開URLを確認。第5本はPR23/Pages40094595449、公開45ルート成功。全8候補の対応先と各回の証拠はCANDIDATE_PUBLICATION_REVIEW.mdとdocs/CONTENT_BACKLOG.md。今回の完了記録はdocs/designのみ、実装・教材・基準変更なし。

## 企業向けAIと実データ利用（2026-10-24）
22教材46ルート。既存入口に一律禁止でない旨と承認/必要性の図、独立解説に6図/比較3/専用場面/猫3。型83ファイル0件/build46/43テスト成功。CUSTOM初回の320px折り返し3箇所を文言で直し、再診断128passed/error0。FULL approved-ai-full2936passed/error0/既存色数warning8/manual368。全46×4幅axe/overflow/pageerror、全46ページ375px文字200%成功。記事4幅/全展開200%/JSなし/キーボード/検索/テーマ/前後画像と入口の明示/本文リンク/短い既存route画像を確認。目視あり。基準変更と除外なし。内容と未確認範囲はAPPROVED_AI_DATA_REVIEW.md。公開はCI/Pages/URL後。

## クラウドの管理と実行の権限（2026-10-24）
23教材47ルート。6図/比較3/専用場面/猫3、access/series/関連へ接続。型87ファイル0件/build47/46テスト成功。CUSTOMの320px折り返し2箇所を修正、再診断128passed/error0。FULL cloud-account-full3000passed/error0/既存warning8/manual376、全47×4幅axe/pageerror/overflowと全47ページ375px文字200%成功。記事4幅/全展開200%/JSなし/キーボード/検索/テーマ/前後画像を確認し目視あり。構成テストのコード欠落変異をshとjsの実構成へ合わせ、検査基準の緩和はない。内容はCLOUD_ACCOUNT_REVIEW.md。公開はCI/Pages/URL後。

## 2026-10-24 / Featured lessons

## Evidence
- npm run check: 89 files, 0 errors/warnings/hints.
- npm run build: 47 static routes.
- npm test: design 5, catalog 4, content 5 and examples 32 = 46 passing tests.
- Final FULL: design/audit/2026-10-24/featured-final-full, all 47 routes × 320/375/768/1280. 3000 passed, errors 0, warnings 8, manual review prompts 376.
- The 8 existing color-count warnings remain on design-system and commands at four widths each. No thresholds or exclusions changed.
- Browser report: 188 route/width cases, no axe WCAG A/AA violations, page errors or horizontal overflow; all 47 routes at 200% text on 375px.
- Focused report: six unique selected lesson IDs, six real destinations, metadata and decoded images at four widths; correct one/two-column layout; Tab/Enter; homepage 200% text at all four widths; six cards without JavaScript.
- Visual review: final six-card section at 375/1280 and existing guide at 320px/200%. Ivory/ink/orange contrast, heading hierarchy, image composition, reading order and no repeated border decoration reviewed.

## Failure resolved
The first focused 320px/200% run exposed an existing home-paths ExplorerNote overflow (360px document at 320px viewport), outside the new cards. Its grid text child kept its automatic minimum width. A homepage-scoped min-width:0 and overflow-wrap:anywhere produced 320px document width in a minimal browser experiment, then passed the final focused run. No overflow was hidden. Final FULL and browser reports were rerun on the rebuilt final version.

## Scope and limitations
README/LICENSE, lesson facts and article bodies unchanged. The separate uploads-and-input working tree was not altered or published. Five legacy lessons are not newly certified against the newer editorial contract. Automated accessibility and screenshots do not establish complete assistive-technology coverage. The final reports use the isolated mini preview on port 4389; earlier diagnostics are not release evidence.

Publication: pending CI, exact-head merge, Pages and public six-card/link smoke verification.

## 2026-10-25 / Reader navigation

Three purpose/audience entries with explicit prerequisite stages; recommendations unified. See READER_NAVIGATION_REVIEW.md. Public FULL errors 0/warnings4; separate GUIDE FULL errors0/warnings4. Browser200 route/width cases and focused keyboard/no-JS/text200 pass. Eight existing warnings remain across both scopes; no rules changed. 375px first guided choice y4309→887, document9693→6152; layout metrics are not user-test evidence. Article bodies and main #30/#31 preserved.

## 2026-10-25 / Reader navigation release confirmation

Release completed 2026-10-25: PR #34, merge f7ba4fc99d662ae6366b43f88402aa7a5eeec125, CI 40140283928 and Pages 40140345680 succeeded. Live smoke passed all 49 public routes, all 23 prerequisite headers, 3 audience hubs / all stages, eight recommendations, four-width keyboard/text200/old-query checks and no-JS stage links. The public design-system URL returned HTTP404; its source, preview build, link checks and GUIDE FULL remain. See navigation-public-full/public-report.json.
## AIレビューの合格と確認項目（2026-10-25）
24教材48ルート。6図・3比較・表・場面（既存review-workbench-sceneを再利用）・猫3。内容と根拠・限界はAI_REVIEW_TRUST_REVIEW.md。型93ファイル0件/build48/51テスト成功（examples 37）。CUSTOM初回 ai-review-diagnostic-initial は320pxの孤立文字3箇所（本文2・比較の見出し1）をerrorとして指摘。文言を整え、再診断4幅でerror0。表の見出しも短くした。FULL ai-review-full は最終版で3064passed/error0/既存色数warning8（design-system・commandsの各4幅、従来と同じ）/manual-review384。しきい値変更・除外なし。 公開前の内容確認で、猫の見出しと使い回しの1文の言い切りを弱めた（記録と合わない強さ）。この worktree で preview を別ポート（4395）に立ててFULLを再実行し、3064passed/error0/既存warning8で同じ。既定ポート4387に残っていた別作業の古い preview で測ると新記事が404になり誤判定するため、DESIGN_PREVIEW_URL で自分のpreviewを指す。 main の読者導線（#34・#35）の後に載せ直し：level を「発展」、prerequisiteNote を追加、reader-journeys の build-apps に github-guards の次として登録。check/build/test 成功、FULL（自分の preview）3196passed/error0/既存warning4。
全48×4幅のaxe（WCAG 2.0/2.1 A・AA）/pageerror/横はみ出しなし、全48ページ375px文字200%成功（browser-report.json）。新記事は4幅で図8（6図+比較+場面）・猫3・全画像デコード、Tab/Enterで比較の開閉とフォーカス表示位置、320/375pxでdetails全展開200%、JSなしで比較・表・結果が読める、URLのqによる検索、releaseテーマの疑問、シリーズ前後の次カードと画像（article-report.json）。320px・320px文字200%・1280pxの全体と各図を目視。表とコードは既存の横スクロール領域で、320pxでは3列目・長い行がスクロール先になる（既存教材と同じ挙動）。
ブラウザ検査は私的ハーネスと別に、作業用の Playwright + axe-core スクリプトで実施（公開repoには入れていない）。自動検査とスクリーンショットは支援技術での完全な確認を意味しない。公開はCI/Pages/URL確認後。


## Issue #36 / OGP共有カード（2026-10-25）

本体のpreflightは未コミット28件・レーン記載なし・main先行の注意。ユーザー指定どおり本体を修復/変更せず、origin/main 4b24d2dからfeat/ogp-cardsの指定worktreeで作業。.envファイルは開いていない。

Shell headと教材のarticle指定を追加。50ページで全OGP・twitter:card、frontmatter/既存titleとdescriptionの一致、絶対URL/site/base、PNG/JPEG・1200×630を検査。25 PNGを承認済みの正式ロゴA / LessonSceneから生成。見出し64px、3行まで・長い場合shortTitle、summaryなし。ロゴA＋Tsukineko、中央1000×500に重要要素。紙・墨の濃淡と上端12pxの橙色だけ。Node.jsの場面は左へ寄せて顔を保つ。全25枚の猫と文字を目視、トップ・AIレビュー・共通一覧用をPRで提示。

日本語ゴシックfallbackをOFLのNoto Sans JPへ固定し、字形pathへ変換してPNG化。画面用CSS/トークンは変えない。OSフォントへの黙った代替・新しいイラスト生成・原稿/README/LICENSEの変更なし。取得commit/hash/ライセンスと再生成手順はdesign/ogp。

check（105ファイル0件）/build（50ページ）/test成功。制作見本build/check成功。公開FULL3196passed/error0/既存color warning4/manual400、GUIDE FULL60passed/error0/既存color warning4/manual8。全204画面のaxe・横はみ出し・実行エラー0、375pxの全50ページ＋見本文字200%成功。キーボードでトップ段階・一覧検索を確認。変更前後の全50ページbodyが完全一致。ローカルHTTPで25画像200、公開用ビルドの見本404・制作見本200。しきい値変更・検査除外なし。

ogp-metadata-report.json / ogp-browser-report.json / ogp-*-fullを参照。旧5教材の編集基準移行未了と既存8件の色数注意は今回解消した扱いにしない。マージ・公開はしていない。request-qaレビュー後の公開画像URL200と各共有サービスでの表示/キャッシュ確認は未実施。Issueの公開後条件はそこで確認する。

## 2026-10-25 カードの密度・構図の再設計

### 変更と意図
- ユーザーは全面の大きな猫の反復を指摘。小さな図記号だけの案も余白が大きく魅力が下がるため不採用。最終承認は、場面画/のぞく/歩く/下部の場面画を混ぜる案。
- トップとテーマ一覧8件に5構図。24教材とテーマ内教材は場面画と8種以上の既存ポーズ。おすすめ先頭3枚は指さす/APIキー場面/歩く。複数ポーズの使用を実際の配置まで確認した。
- テーマの重複CTAを削除し、見出しと教材リンクを入口へ。段階で1教材なら直接記事へ。学習入口の汎用段階リンク3回反復も整理し、遷移先で段階を1組提示。

### 最終ビルドの機械検査
- check:108ファイル、error/warning/hint 0。build:50ページ。npm test:成功（reader-navigation 10項目含む）。GUIDE build:51ページ、専用check成功。
- 公開FULL:3196 passed、error 0、色数warning 4、manual review 400。GUIDE FULL:60 passed、error 0、色数warning 4、manual review 8。基準・除外・検査対象を変更していない。
- 既存warning:commandsの色数15と制作見本の色数14を4幅で検出。今回のカード由来の色数増加ではない。5本の旧教材の内容品質を、このUI検査で再認定したものではない。
- 公開50ページ×320/375/768/1280＋制作見本4幅の204画面。axe、実行エラー、横はみ出し0。375pxで全50ページ＋制作見本の文字200%を確認。
- MCP/MPC/ＭＰＣ/エムシーピー、0件から検索語を残して条件解除、履歴・キーボード、段階別の見出し遷移先、12件ページ送り、JSなしの24教材/8テーマを4幅で確認。
- 最初に見つかった矢印のサイズ差と語尾の折り返し9件は修正。3ページCUSTOM診断と、その後の全件FULLで再確認。初回指摘はinitial-findings.jsonに残した。

### 目視と実用面
- topics-desktop/mobile、featured-desktop/mobile、library-desktop/mobile、entriesのPC/スマホを確認。原画と照合して最初の場面画の顔の位置を38%へ調整。本文と画像の間に空欄を増やすおすすめの行サイズも修正。
- 顔・見出し・記事リンクの重なり、猫のポーズ/視線/構図の連続、白地の量と教材の密度を一覧で確認。これらは自動監査のmanual review項目とは別の目視記録であり、400件すべてを自動合格と表現しない。
- 場面画とポーズを混ぜるため画面のリズムが変わる。画像を全カード上部へ統一する規則は採らず、IDごとの構図を維持し、追加時は検索後の並びも確認する。
- 記録:design/audit/2026-10-25/card-composition-*。実装プレビュー:design/previews/card-composition/。本文・技術図・OGP・README/LICENSEは変更なし。公開はPRレビュー後。

### OGP公開版との統合確認
作業中にmainへ入った#39（8df7fff）を取り込み、SPEC_TRACEとUX_REVIEWの双方の追記を保持して競合解消。OGP生成とその4テストを含めてcheck/build/test、制作専用build/checkを再実行。公開FULL 3196 passed/error 0/warning 4、GUIDE FULL 60 passed/error 0/warning 4、204画面のaxe/実行エラー/はみ出し0と全ページ文字200%、検索/段階/ページ送り/履歴/JSなしも統合後に再確認。OGP画像・本文の仕様変更なし。UIの実装プレビューも統合後に更新。

## 2026-10-25 ヘッダーのGitHubボタン削除
- 右上のGitHubロゴ/リンクを全ページ共通のShellから削除し、使わなくなる専用CSSを削除。デスクトップのメインナビにmargin-left:autoを移し、ロゴとサイト内ナビの配置へ。
- フッターのMIT License、記事のGitHub参照、OGPを維持。全50ページのヘッダーにGitHubリンクがないこと、各メインナビが3リンク、ロゴが1リンクであることを確認。
- 320/375/768/1280でスキップ→ロゴ→教材を探す→学習ルート→新着・更新のTab移動、はみ出しなしを確認。375/1280の通常表示スクリーンショットを目視。
- check:108ファイル、error/warning/hint 0。build:50ページ。npm test成功（OGP4テスト含む）。制作専用build:51ページ/check成功。
- 今回の最終ビルドで公開FULL 3196 passed/error 0/warning 4、GUIDE FULL 60 passed/error 0/warning 4。既存のcommands/見本の色数警告は維持。基準の変更・検査対象の除外なし。
- 全204画面でaxe/実行エラー/横はみ出し0。375pxで全50ページと制作見本の文字200%を確認。機械検査のmanual reviewは公開400/見本8であり、自動合格とは区別する。
- 証拠:design/audit/2026-10-25/header-cleanup-*。画像:design/previews/card-composition/header-{desktop,mobile}.png。PR #41へ追加、未マージ・未公開。

## 2026-10-25 共通枠・サイト構造の確認
全50ページと制作見本は共通Shellを通ることを確認。ナビ定義をsite-navigation.tsへ集約し、start/3ページの学習ルート選択漏れを修正。109ファイルのcheck/build/testと公開/見本FULL、全204画面・文字200%を最新ビルドで再確認。新規error 0、既存色数warningのみ。構造・保守上の注意・検証範囲はSITE_STRUCTURE_REVIEW.md。

## 2026-10-25 テーマカードを3列で見渡す

- 要求はPCの3列化、テーマに合う絵、顔の切れの解消。8テーマを保持して3・3・2、768pxは2列、320/375pxは1列。空カードで数合わせしない。
- 構成は絵→教材数→見出し→説明→実記事リンク。絵を4場面と4ポーズ＋HTMLのテーマ手掛かりに分ける。人物・猫の頭を帯で切り取らず、承認済み画像の全体をcontainで見せる。
- 代案の2列継続は一覧が長くなる。全カードを大きな場面画にする案は以前の反復感が再発する。採用案は共通の読み順を保ちつつ絵の内容を変える。3列では折り返しが増えるが、本文16px・操作44pxを維持し、タイトルやリンクを省略しない。
- 初稿の文字200%で3枚の図ラベルが見出し領域へ出ることを実測。図領域の固定上限を外し、ポーズ寸法を保持しながらラベルに応じて高さが伸びるよう修正した。全4幅の100%/200%でラベルと本文の境界を再測定して解消。
- checkは109ファイルでerror/warning/hint 0。buildは50ページ、npm test成功、制作見本のbuild/checkも成功。
- 今回の最終ビルドの公開FULLは3196 passed/error 0/warning 4、GUIDE FULLは60 passed/error 0/warning 4。既存のcommandsと制作見本の色数警告のみ。規則や検査範囲は変更していない。
- 段階別リンク・12件ページ送り・履歴・キーボード・画像デコード・JSなしの24教材/8テーマを4幅で再確認。3/2/1列、全画像contain、100%/200%のラベル領域も実測。
- 目視はPCとスマホの8枚全体で、顔/耳/尻尾・道具の表示、文章順、リンク配置を確認。公開FULLの400件と見本8件のmanual review全件を自動合格と表現しない。最終のデザイン採用はユーザー確認へ。
- 証拠はthree-column-final-{public,guide}-full、three-column-layout.json、three-column-interactions.jsonとdesign/previews/three-column-cards。教材の事実・OGP・正式ロゴ・README/LICENSEは変更なし。

## 2026-10-25 承認済み世界観イラストの採用

- ユーザーの「いいね差し替えて」を受け、テーマ4枚をapp-workshop / keys-and-records / agent-field-tools / maintenance-lookoutへ差し替え。8テーマすべてが背景と道具のある場面となり、補助ラベルと専用レイアウトの残骸を削除した。
- CardArtに独立したillustration種別を追加し、本文とOGPの画像割り当ては維持。新作4枚は原本PNG・生成記録・承認日・SHA256と480/960 WebPを台帳へ保存。配信用8ファイル合計約1.2MiBで、実際の配信はsrcsetで選ぶ。
- check:109ファイル、error/warning/hint 0。build:50ページ、npm test成功（新規4素材の寸法/形式/SHA/承認と全8カード割り当てテストを含む）。制作専用build/check成功。
- 新しい最終ビルドで公開FULL 3196 passed/error 0/warning 4、GUIDE FULL 60 passed/error 0/warning 4。既存commands/制作見本の色数警告のみで、規則や対象除外は変更なし。
- 全204画面のaxe/実行エラー/横はみ出し0。375pxで全ページの文字200%、加えてテーマは全4幅の100%/200%で3/2/1列と画像contain、段階別のリンク、ページ送り、履歴、キーボード、JSなし24教材/8テーマを確認。
- PC/スマホの実装スクリーンショットを承認済みのcard-world-previewと比較。耳/顔の切れ、本文との重なりがなく、歩く/のぞく/背中越し/ルーペの場面が割り当てられることを目視。公開400/見本8のmanual review項目は自動合格と表現しない。
- 証拠:design/audit/2026-10-25/world-swap-*、design/previews/world-swap/。今回の要件はユーザー承認済み、PR #42を更新して別AIレビュー後に公開する。

## 2026-10-25 全教材カードとOGPの統一

- ユーザーの「全教材カード」「余白なし」「教材ごとに別物」「noteを参考」「OGPも同じ画像」を反映。画像枠をCardArtの1280:670へ、カードと文章余白をcard-system.cssへ集約した。テーマ、おすすめ、教材一覧、テーマ内/検索結果、学習ルート/シリーズ、関連記事、本文内ReadingCardと入口カードを対象とする。
- 画像は上端・左右に余白なし。128/144px固定高、小さな単体ポーズ枠、画像の外側padding、横並び配置を削除。PC3列/中間2列/スマホ1列、本文幅の関連記事は2列/1列。画像を全幅の巨大な単列にしない。
- 24教材の原図は17種類だったため7場面を制作。森の道、橋の接続箱、棚の道具、サーバー小屋、観察机、対象別の確認台、観測台。黒猫の胸の白い斑が出た1枚は、正本の黒い毛へ修正。生成指示・原本・寸法・SHA・Web用480/960を台帳へ保存。同じ教材は同じ絵、異なる教材は24種類の別の絵とする。本文内の案内ポーズと本文の場面割り当ては維持。
- OGPはlessonCardSourceで同じ24枚を参照。1200x630 PNG、固定フォントとタイトル、ロゴA＋Tsukineko、帯のみオレンジの仕様を維持。右側挿絵の焦点を教材ごとに指定し、顔が枠外に落ちないことを全25枚の比較画像で目視した。
- check:109ファイル、error/warning/hint 0。build:50ページ、npm test成功。制作見本build/check成功。reader-navigationは14テスト、OGPは5テスト。画像ファイル名だけでなく内容ハッシュでも24教材の重複を検査。寸法属性と配信ファイル、台帳、OGP参照元も照合。
- 最終版の公開FULLは3196 passed/error 0/warning 4、GUIDE FULLは60 passed/error 0/warning 4。既存のcommands/制作見本の色数警告のみ。規則・しきい値・検査対象の除外なし。
- 全204画面でaxe/実行エラー/横はみ出し0、375pxで全ページの文字200%を確認。全カード種別を7代表ページ×4幅で実測し、画像幅=カード幅、上端/左右の内側余白0、1280:670比率を確認。検索表記揺れ・段階別遷移・キーボード・ページ送り・履歴・JSなしも4幅で確認。
- PCの24教材（12件×2ページ）、8テーマ、おすすめ3件、スマホの関連記事、全OGPを比較して目視。公開400/見本8のmanual reviewを自動合格と表現しない。証拠:card-release-*、design/previews/card-standard。本文の事実・README/LICENSE・デザインガイド非公開は維持。

## 2026-10-25 個別記事リンクを肉球で明示

- 個別記事の見出しに承認済み肉球を添えるArticleLabelを共通化。テーマカードの記事リンクは16pxと下線を併用する。テーマ・一覧へのリンクには付けず、肉球を安全判定や完了表示に使わない。装飾画像は空altとaria-hiddenで読み上げの重複を防ぐ。
- 教材一覧・おすすめ・関連記事も共通マークを使用。読了後の「次に読む」に旧画像枠が残っていたためCardArtへ統一し、ルート変更時も記事名・画像・肉球の表示が保持されるよう更新した。
- checkは110ファイルでerror/warning/hint 0、50ページbuild、npm test、制作見本build/check成功。最終公開FULLは3196 passed/error 0/warning 4、GUIDE FULLは60 passed/error 0/warning 4。既存警告のみで規則・しきい値・除外は変更なし。manual review 400/8件は自動合格と表現しない。
- 全204画面でaxe・実行エラー・横はみ出し0、全50ページの375px文字200%を確認。4幅で記事リンクの16px・下線・44px操作領域とキーボード遷移を確認。「次に読む」は4幅×17組、計68組でリンク先・肉球・原画像・寸法・共通比率を検査した。
- 証拠:article-affordance-public-full、article-affordance-guide-full、article-affordance-browser.json、article-affordance-links.json、article-affordance-next.json、design/previews/article-links。画像原本や教材の事実、OGPの内容は変更なし。

## 2026-10-25 フッターロゴからトップへ戻る

- 共通Shellのフッターブランドをトップへのリンクに変更。baseを含むURL、明確な読み上げ名、44px以上の領域、既存フォーカス表示を使用。紙面の構成やロゴは維持する。
- check/build/test、制作見本build/check成功。今回の最終ビルドで公開FULLは3196 passed/error 0/warning 4、見本FULLは60 passed/error 0/warning 4。既存警告のみで規則変更なし。manual review 400/8件は自動合格扱いしない。
- 全50ページ×4幅でリンク先と操作領域、全204画面でaxe/横はみ出し/実行エラー0、375pxで文字200%を確認。記事の末尾からEnterでトップへ戻る動作を4幅で確認。スマホのフォーカス枠とロゴ・運営表記の配置を目視。
- 証拠:footer-public-full、footer-guide-full、footer-browser.json、design/previews/footer/home-mobile.png。山岳背景案の本番実装は含まない。

## 2026-10-25 PCのLP背面に固定山岳パノラマ

- 承認された山岳背景の案を、トップ限定のmountainBackdrop propと専用CSSで実装。1280px以上は最大1200pxの不透明な紙面、背面の連続パノラマは画面固定。documentの通常スクロールを保ち、独立スクロールや追従JSは使わない。
- 1280px未満はsite-frameをdisplay:contentsに戻して全幅の紙面を維持。picture/sourceのmediaで山岳画像の通信自体を止め、装飾は空alt・aria-hidden。記事/一覧には背景を出さない。
- 最初のPC実画面で見出しが3行に折れたため、中央幅に合わせPCの見出しを64pxとし、承認案の2行へ修正。ヒーロー画像の拡張幅を紙面内に収めた。スマホのタイトル・本文・カードの幅は維持。
- 原本PNGと生成指示を保存し、1920/2560 WebPは約320/423KB。台帳にSHA・寸法・派生の由来を記録。背景案そのもののユーザー承認と、背景単体の派生生成を区別する。既存カード・本文の絵・OGP・ロゴは変更しない。
- check/build/test、制作見本build/check成功。今回の最終ビルドで公開FULLは3196 passed/error 0/warning 4、見本FULLは60 passed/error 0/warning 4。既存警告のみでしきい値や対象除外は変更なし。manual review 400/8件を自動合格と表現しない。
- 全204画面でaxe/実行エラー/横はみ出し0、全50ページの375px文字200%を確認。8幅でPC中央1200px・左右中央配置・スクロール後の背景座標固定・スマホ画像リクエスト0・一覧に背景なしを実測。ホームは7幅の文字200%とスキップリンク操作も確認。PC上部/スクロール後とスマホを目視し、本文背後に山が透けず、左右が同一の風景として残ることを確認。
- 証拠:mountain-public-full、mountain-guide-full、mountain-layout.json、mountain-browser.json、design/previews/mountain-backdrop。

## 2026-10-25 発行者紹介・発信先・利用条件

- ユーザー承認の案を実装。creator.tsを正本として、トップ末尾とaboutに紹介、全教材末尾に小さな著者欄・元記事URLを追加。共通フッターからnote/Zenn/X/問い合わせへ進め、トップへ戻る既存リンクも維持する。新しいロゴや外部送信・コピー制限は追加しない。
- termsとLICENSE-CONTENTを追加。MIT本文は保持し、コード・自作サンプルと教材本文・独自図解・ブランド素材の適用範囲を区別。旧版の許諾を遡って取り消さず、第三者条件・法令上の引用・AI利用素材の権利範囲を明記。READMEは該当の一文だけ整合させ、AUTHORINGに共通管理のルールを追加。ドメインや公開範囲、教材の事実と日付、画像・OGPは変更しない。
- 初回FULLでXリンクが27×44px、元記事URLの行が長い、about案内の末尾だけ折り返す問題を検出。Xを幅44px以上へ、URLを32emへ、案内リンクを独立段落へ修正し、最終ビルドで再検査した。初回結果を公開可の証拠として流用していない。
- checkは114ファイルでerror/warning/hint 0。buildは51ページ、npm test成功（reader-navigation17テスト・OGP5テストを含む）。制作見本build/checkも成功。
- 最終公開FULLは3260 passed/error 0/warning 4、GUIDE FULLは60 passed/error 0/warning 4。既存commands/見本の色数警告のみ、しきい値・規則・対象除外なし。manual review 408/8件は自動合格と表現しない。
- 全208画面でaxe/実行エラー/横はみ出し0、全51ページの375px文字200%を確認。320/375/768/1280/1920で4外部リンクの正確な行き先・縦横44px・キーボードフォーカス、記事からプロフィール/利用条件へのEnter遷移、元記事URLとauthor metadata、選択可能な本文を確認。PCの紹介・利用条件、スマホの紹介・記事著者欄・フッターを目視。
- 証拠:creator-final-public-full、creator-final-guide-full、creator-links.json、creator-browser.json、design/previews/creator-rights。

## 2026-10-26 GA4の流入・閲覧・検索語

- ユーザー提供のG-Q83DQP6PS5を共通Shellに1回設置。本番buildかつAstro.siteのorigin/baseに一致するときだけasyncタグを読む。開発/localhost/別origin/制作見本と標準オプトアウトでは通信しない。Googleシグナル・広告パーソナライズ向けシグナルはfalse。検索計測はユーザー指定でONを維持する。
- 実タグで、q付きURLの初期訪問はview_search_resultsが届くが、画面内検索の履歴変更では検索語イベントが届かないことを確認。トップ/一覧の検索ボタン・Enterで確定した非空の語だけを推奨searchイベントで補完。手動page_view/view_search_resultsは重ねず、searchとview_search_resultsは別に集計する。空/型不正/200字上限も検査。
- privacyページとフッター/紹介からのリンクを追加し、目的・Cookie・URL/参照元/検索語/端末情報・Googleでの処理・オプトアウト方法を表示。ユーザーが無効化を望まない検索機能やストリーム設定は変更しない。教材・画像・OGP・ライセンスは維持。
- 最初の型検査でAstro内のprocess参照を検出しimport.meta.envへ修正。初回FULLのprivacyリンク末尾の折り返しを短い表示名へ修正。失敗を除外せず最終ビルドを再検査した。
- checkは116ファイルerror/warning/hint 0。build52ページ、npm test成功（読者導線19・OGP5を含む）、制作見本build/check成功。最終公開FULL3324 passed/error 0/warning 4、GUIDE FULL60 passed/error 0/warning 4。既存色数警告のみ、規則・しきい値・対象除外の変更なし。manual review416/8件は自動合格と表現しない。
- 全212画面でaxe/実行エラー/横はみ出し0、52ページ375px文字200%を確認。解析案内へのキーボード遷移を4幅で確認、スマホ/PCの案内とフッターを目視。
- 本番URLをローカル成果物に結び実Googleタグで検証。初期page_viewは1回、UTM維持、URL訪問の検索語MCP、トップ確定PHP/一覧EnterのAPIキーは各1回。collectは途中で遮断し公開前のテストを実集計へ送らない。local/guide/opt-out通信0、タグ遮断時も本文表示と操作を維持。GA管理画面の受信・レポート表示は未確認で、タグ通信検証と区別する。
- 証拠:ga4-final-public-full、ga4-final-guide-full、ga4-functional.json、ga4-browser.json、design/previews/ga4。

## 2026-10-26 SEO・AI検索への公開情報

- 全52ページの公開DOMで固有メタ情報・canonical/H1・本文SSR・内部リンクを監査。description5ページ共通とtitle1組重複、JSON-LDなし、sitemap404を確認。メタ情報を固有化し、表示中の著者・記事日付・階層をJSON-LDへ。実ルート52件のsitemapに記事の内容更新日だけを出す。特別なAIファイルで掲載を保証せず、root robots404をクロール拒否と扱わない。
- 承認済み58画像へ元WebPより小さいAVIF配信版を追加。PNG/WebP/OGP、構図、全幅フレームは保持。heroのsizesと動的な次記事sourceを整合。派生全体は7,311,110→6,330,536bytes（約13.4%削減、各訪問の総通信量とは異なる）。新依存なし。
- checkは120ファイルerror/warning/hint0、build52ページ、npm test成功（新SEO回帰4・既存読者導線19・OGP5を含む）。制作見本build/check成功。公開FULL3324 passed/error0/warning4、GUIDE FULL60 passed/error0/warning4。既存commands/見本の色数警告を維持、規則・対象・しきい値の変更なし。manual review416/8件を自動合格とは扱わない。
- 全212画面でaxe/実行エラー/横はみ出し0、52ページ375px文字200%、4幅のスキップ後TabとフッターからトップへのEnter、68組の次記事画像・肉球・フルブリードを確認。スマホ/PCのトップ、記事冒頭、カードを目視し構図・余白を維持。検証スクリプトの引用符とビルド中の404は修正/完了後に全対象を再検査し、失敗結果を合格の証拠にしていない。
- 改善前モバイルLighthouseはトップ89/LCP3.8秒、代表教材100/LCP1.0秒。SEO自動点数100でも今回の不足は検出しない。単発ラボと実ユーザーCWVを分け、Search Console/Bingのインデックス・順位・AI引用は未確認。運用規則と所有権確認/サイトマップ送信はdocs/SEO.md。
- 証拠: search-public-full、search-guide-full、search-discovery.json、search-browser.json、search-keyboard.json、search-next-card.json。原本スクリーンショットは制作環境に保存。

## 2026-10-26 セキュリティ更新記事（自動公開基盤と分離）
- 記事・一覧・トップ導線・metadata・sitemapのみ公開。日報取り込み、公開ゲート、台帳処理は別ブランチに保持する。
- 承認済みの表・歩く猫・のぞき猫は保持。先行監査は履歴であり、分離後の成果物を再検証して公開判断する。
- 分離後の現在のビルドでcheck/build53ページ/test・制作見本build/check成功。公開FULL3388 passed/error0/warning4、見本60 passed/error0/warning4。既存色数警告のみ、閾値・対象は維持。全216画面axe/横はみ出し/実行エラー0、53ページ文字200%、4幅の切替・遷移・キーボード・猫と本文の位置を再確認。manual review424/8件は自動合格と区別する。証拠はupdates-public-full/updates-guide-full/updates-browser.json/updates-interactions.json。

## 2026-10-26 全ページ共通のPC山岳背景
- トップ限定だった背景をShellの既定でONにし、ページごとの指定を不要にした。CSS・画像・本文の読み幅は維持。スマホ全幅、1280px未満の画像通信なし、印刷時非表示を維持する。
- check/build53ページ/test（全公開ページの背景回帰を追加）・制作見本build/check成功。公開FULL3388 passed/error0/warning4、GUIDE FULL60 passed/error0/warning4。既存色数警告のみ、規則・閾値・対象除外なし。manual review424/8件は自動合格と区別。
- 全216画面axe/実行エラー/横はみ出し0、53ページ375px文字200%、更新一覧の4幅キーボード導線を再確認。375/768/1279/1280/1920/2560pxの73組で1920px全ページを含め中央1200px、背景のスクロール固定、モバイルの山岳画像リクエスト0、印刷時非表示を実測。PC記事/一覧とスマホの紙面を目視。
- 証拠:shared-mountain-public、shared-mountain-guide、shared-mountain-layout.json、shared-mountain-browser.json。原本スクリーンショットは制作環境に保存。

## 2026-10-26 更新記事と教材の共通骨格
- ArticleFrameへ外枠・ヘッダー・PC目次/スマホ折りたたみ目次・本文位置を抽出。既存教材の本文構造を保持し、更新記事の狭い独自外枠を廃止。タイトル48pxと左端・外枠1120px・本文640pxを既存教材に揃える。更新の修正表→対象→対応・猫・一次資料・日付は保持。
- 初回目視で日付のラベルが分離し、表の上が空きすぎる問題を確認。日付をspanのまとまりにし、操作領域44pxを確保。修正見出しの余白を詰め、猫がのぞく配置を維持。初回の操作領域4エラーを修正し最終成果物で全幅を再検査。
- check/build53ページ/test（更新情報4検査含む）・制作見本build/check成功。最終公開FULL3388 passed/error0/warning4、GUIDE FULL60 passed/error0/warning4。既存色数警告のみ。閾値・対象除外なし、manual review424/8件は自動合格と区別。
- 全216画面axe/横はみ出し/実行エラー0、53ページ375px文字200%。375/768/1280/1920pxの比較で両記事の外枠・ヘッダー・本文位置/幅・タイトル文字サイズ一致、PCとスマホの目次アンカーとキーボード、更新一覧の導線と猫の非重複を確認。PCとスマホを目視。
- 証拠:article-frame-public、article-frame-guide、article-frame-compare.json、article-frame-browser.json。原本スクリーンショットは制作環境に保存。内容更新日や記事の事実、自動公開基盤は変更しない。

## 2026-10-26 承認済み更新記事デザインを反映
- ユーザーがプレビューを承認。ArticleFrameのupdate variantでPCの目次160px/間隔32px/修正表928px、コンパクトな冒頭、発表・最終更新の主表示を実装。掲載・情報確認はネイティブdetailsへ。通常教材の本文640px・タイトル48pxは維持。
- スマホは修正1件ずつを読み、対象系列と説明を確認できる配置。実際のtable/row/columnheader/rowheader/cellを保つ。猫・山・紙色、事実・一次資料・日付は維持。表以外の説明と対応手順を読みやすい幅へ制限。
- 初回診断でスマホの補足が画面左へ出る問題、非表示見出しの折り返しと本文末尾の孤立、広げすぎた説明の行長を検出。補足の左位置、隠し見出しのnowrap、本文折り返しと読む幅を修正。規則や対象を緩めず最終版で全幅を再確認。
- check/build53ページ/test（更新情報5検査含む）・制作見本build/check成功。最終公開FULL3388 passed/error0/warning4、GUIDE FULL60 passed/error0/warning4。既存色数警告のみ。manual review424/8件は自動合格と区別。
- 全216画面axe/横はみ出し/実行エラー0、53ページ375px文字200%、4幅の更新導線・補足・猫の位置を確認。320/375/768/1280/1920pxで表幅、スマホ行の見出し幅、日付補足の画面内配置とEnter操作、通常教材の維持を実測。承認案とPC/スマホを目視比較。
- 証拠:update-reading-public、update-reading-guide、update-reading-layout.json、update-reading-browser.json。スクリーンショット原本は制作環境。自動公開基盤・新素材は変更しない。

## 2026-10-27 Tailworm更新記事

新規記事を共通update枠へ追加。PC1280・スマホ375で機能表、比較図、歩く猫、確認カードを目視。320/375/768/1280でキーボード開閉と文字200%の横はみ出しなしを確認。初回200%検査で条件ラベルが広がり表がはみ出したため、新記事限定の折り返しを追加。初回FULLの320px孤立行も修正対象とし再実行。既存commandsと制作ガイドの色数警告は既知だが今回も検査対象を維持。FULLの最終集計はPR本文へ記録。閾値変更・対象除外なし。

内容は公式10/26調査続報、SSH公式資料、研究者原報、TS-2026-013を照合。修正予定を公開済みにしない。提供元と研究者の指摘、接続先と接続元を区別。PoC・端末の設定変更は実施していない。

## 2026-10-27 歩く猫の配置修正
check-introと直後カードの幅・右端が一致するよう40em上限を共通化。Python/Tailworm各320/375/768/1280/1920の10ケースで猫右端がカード内、足元オフセット20/27px、文字との重なりなし。1280画像でカード上への接地を目視。本文・設定・出典の変更なし。全ページ検査の結果はPR本文へ記録。

## 2026-10-28 Warpログ確認ガイド
共通update枠に独立記事追加。通常仕様と事故の報道を分け、一次照合未完了を冒頭表で明示。3分岐の実テキスト図、機能別確認表、架空ログ例、既存猫think/investigateを配置。320/375/768/1280の文字200%・日付のキーボード開閉は合格。1280全体画像で表・図・説明の配置を確認。全ページFULL/ブラウザとガイドFULLの集計はPR本文へ残す。

追加確認：Markdownのtask listがラベルなしinputへ変換されたため、操作を求めない通常リストへ変更。4幅のtap target/spacing違反の原因を除去。スマホの孤立行は文言と図の分岐見出しを調整して再検査。閾値変更や対象除外なし。

## 2026-10-31 Cursor拡張の確認ガイド
共通update枠、冒頭の対象表、入手経路の比較図、GUI確認と3分岐、既存歩行猫を追加。PC1280とスマホ375で構成・猫の接地・説明を目視。4幅のキーボード開閉と文字200%の横はみ出しなし。操作検査は開閉状態を待機し、非表示のモバイル目次とPC目次を区別して検証。製品側の操作不具合は検出されていない。
初回FULLで375px対応見出し末尾2字、320px対象ラベル末尾1字の孤立を検出。意味を保って文言を短縮し再検査。既存commands/制作見本の色数警告を除外せず記録する。最終の全画面集計・独立QA・CIはPR本文へ残す。事故の再現、端末設定の変更、日報原文の公開は行わない。

## 2026-10-31 Cursor記事の読者案内改善
読者レビューで、対象条件の分散、確認項目の抽象性、不明時の停滞、専門用語を検出。対象4条件/模式図/相談文/用語説明で修正。実画面を模造した画像とは扱わず、概念図と明示。最終の全幅・文字200%・キーボード・目視・独立QAはPR本文へ記録する。

初回FULLで320pxの文末・相談文項目の孤立と、模式図注記の行長を検出。リンク文を独立させ、相談欄の表現を短縮し、注記の読む幅を調整。対象条件の重複行を削り、覗く猫を表へ戻した最終版で再検査する。

## 2026-11-02 外部の手順・モデルコード
事実の紹介を冒頭に置き、対象→流れ図→読むだけの確認→結果と相談→証拠へ。2本で異なる問いを扱い、読み込みの許可を安全保証としない。最終の全幅・文字200%・目視と独立QAはPR本文に記録。

初回の新記事診断では320/375pxの対象ラベル・相談文・出典名と768pxの猫案内に孤立行があった。短いラベル・相談項目に整理し、閾値を変更せず修正。PC1280/スマホ375の表・4段階図・異なる猫ポーズ・確認と相談の順を目視。新記事2本×4幅のキーボード・axe・文字200%を検査し、最終の全画面集計はPRへ残す。

最終FULLで375pxの猫案内に2文字の孤立行が残ったため「許可する処理を先に確認。」へ短縮。判定を緩和せず最新版でFULLとブラウザを再実行する。

## 2026-11-08 セキュリティ更新15本

共通の更新記事枠に発表内容・読者の対象・確認箇所・結果別の対応を追加。月猫Article基準で自己編集レビューを実施。一次資料で公表日、適用範囲、予告と修正済みの区別を照合。初回のブラウザー検査では共通フッターの表示文と読み上げ名の不一致が既存記事でも再現したため、リンクの表示文をそのまま読み上げに使用する。最終の検査結果はPRに記録する。

初回の全幅監査で対象ラベルと表の補足リンクに短い末尾行を検出。対象ラベルを短縮し、出典への移動は共通目次に集約。対応欄の行長も調整して全幅を再確認する。

## MONAI Labelの更新カード（2026-11-22）

- 機械検査は `npm run check`（エラー・警告0件）、ビルド（85ページ）、テストが成功。ビルドとテストは、環境がtsx CLIのIPCソケット作成を拒否したため、同じtsxローダーを `node --import tsx` で読み込んで実行した。
- FULL検査はChromiumが起動直後に終了し、ローカルプレビュー用ポートの確保も環境に拒否された。全画面・全幅の結果は未取得。
- 元の挿絵で黒猫の前脚2本・後ろ脚2本・尾1本、主要部の収まり、文字とロゴがないことを確認。実画面の目視・キーボード操作・文字200%は公開前の確認に残る。
- チェック側（Claude）が別の環境で `design:audit --widths 375,1280`（記事ページ・更新一覧・トップ）を実行：95 passed / 1 failed / error 0。警告1件は1280pxで出典の英題が1行40字超（2026-11-18のClaude Code設定の記事と同じ種類）。375pxの記事ページと960pxのカードを目視し、崩れ・文字・ロゴがないことを確認。キーボード操作・文字200%は未確認。全ルートのFULL検査の結果は取得していない。

## 2026-12-01 backlog publication validation

Validated public artifact SHA `50849f7134ac9c98762e73b65d4656ae16a91636`. Article JSON is unchanged from independently approved editorial content (c7a523b for editor A; 6f97eb6 for editor B including wfx follow-up). Two independent editors cover 22 new articles and three follow-ups. A separate independent CSS code review found no blocking a11y/display issue; the reviewers did not claim independent browser measurement.

Local `npm run check` (0 errors/warnings), `npm run build`, `npm test`, `npm run build:design`, and `npm run check:design-preview` pass. Production build has 107 canonical public pages; authoring guide remains excluded.

FULL `/tmp/playbook-dec01-release-audit`: 107 routes × 320/375/768/1280px = 428 views, 6840 passed, 8 warnings/failed-rule results, **0 errors**, 856 manual-review prompts. No route exclusions or threshold changes. Earlier diagnostic audits overlapped rebuilding and captured transient missing pages; they are not used as release evidence. Final FULL was run with the build frozen.

Remaining warnings, retained without declaring them errors or silently excluding them:
- _learn_commands @ 375px: style.color-count — 375px: 色 14 種類（上限 12）
- _learn_commands @ 320px: style.color-count — 320px: 色 14 種類（上限 12）
- _learn_commands @ 768px: style.color-count — 768px: 色 14 種類（上限 12）
- _learn_commands @ 1280px: style.color-count — 1280px: 色 15 種類（上限 12）
- _updates_claude-code-settings-backdoor-2026-11 @ 768px: rhythm.line-length — 768px: 1行 40 字超 1 か所: 42字「Google Threat Intelligen」
- _updates_claude-code-settings-backdoor-2026-11 @ 1280px: rhythm.line-length — 1280px: 1行 40 字超 1 か所: 57字「Google Threat Intelligen」
- _updates_monai-label-cairn-2026-11 @ 768px: rhythm.line-length — 768px: 1行 40 字超 1 か所: 42字「CJ Moses（AWS Security Bl」
- _updates_monai-label-cairn-2026-11 @ 1280px: rhythm.line-length — 1280px: 1行 40 字超 1 か所: 57字「CJ Moses（AWS Security Bl」

Manual review: all 25 affected articles at 320px and 1280px; initial keyboard Tab reaches a real link; no browser errors or broken images. Text-only 200% at 320px passes for all 25. Header/contact sheets and original card compositions were visually inspected. Wide approved sources were fitted without cropping. Cat anatomy, face, palette, full ears/paws and distinct composition were inspected in the card contact sheet; a repeated workbench composition was replaced. New cards all pass 3:2 dimensions and digest uniqueness at 480×320 / 960×640.

Display corrections: wrap technical paths in action spans and long product names in H1; keep Japanese phrases together in comparison cells/eyebrows. No content shortening to game the audit. Individual-source uncertainties remain explicit, including private Rackspace notifications not obtained and CPython stable-branch fixed release versions not established. CI for the final PR head and Pages/production URL verification are required separately before reporting publication.

## 2026-12-02 React2Keys 更新情報

- `npm run check` はエラー・警告・ヒント各0件。通常の `npm run build` と `npm test` はサンドボックスがtsx CLIのIPCソケットを拒否して中断した。同じ処理を `node --import tsx` で実行し、公開108ページのビルドと全111テストが成功した。
- `npm run design:audit:quick` はChromiumが起動直後にSIGABRTで終了し、測定結果を取得できなかった。ローカルプレビュー用ポートの確保も環境に拒否された。公開前のFULL、実画面の目視、キーボード操作、文字200%は未確認。
- 承認済みの `field-notes-hero` からトリミングなしで配信用画像を作成した。480pxの配信画像で猫と機器群の全景を確認し、480×320と960×640のAVIF・WebPの寸法を計測した。更新一覧の専用画像と重複検査は成功した。
- CloudSEK、React、Next.jsの一次資料に照合した。CloudSEK内の集計単位と数字の対応、活動の帰属、各環境での侵害の有無は未確認。独立レビューは公開前に残る。
- 追記（同日夕方、Mac miniの実ブラウザ）：FULLの `npm run design:audit` はerror 0（既存のwarning 8件のみ、PR #81 のコメント参照）。記事ページでキーボード操作を確認した。320・375・768・1024・1280・1440pxで、最初のTabは「本文へスキップ」、全てのTab停止にフォーカス表示と名前があり、画面内に入る。320・375pxでは目次の中のリンクは、閉じた目次をEnterで開くと順に止まる。
- 文字だけ200%は、ルートの文字サイズ200%と、全要素の文字サイズを2倍にする方法の2通りで測った。全要素2倍の1280pxで、表の確認対象の列（折り返しなし）が長い文（39字）のために本文の幅を33px超え、横スクロールが出た。他の記事の確認対象は最長27字で、同じ検査で崩れない。列の文を版番号だけ（「19.0.1 / 19.1.2 / 19.2.1」）にし、対象の3パッケージ（react-server-dom-webpack・parcel・turbopack）と初回修正であることは同じ行の説明に書いた。「React 19.x」と書くと `react` 本体の版と誤読されるとレビューで指摘され、パッケージ名を列に入れると768pxではみ出したため。320・375・768・1024・1280・1440pxの6幅とも横スクロール・文字の切れ0を確認した。CSSは変えていない。

## 2026-12-03 article release validation

Validated artifact SHA `9d8f448379d8aeac594b0c54a8e0faa8dcf6b600`. Article data unchanged from independent editorial review at 4185783 (Docker first approved at e8d1068, summary-only React revision approved at 4185783). Editor A covers Docker; editor B covers CISA/ARTEX and React2Keys. These are completed-manuscript editorial reviews, separate from display and technical QA.

Local check (0 errors/warnings), production build, full regression suite, authoring-guide build and preview validation pass. Production contains 109 canonical pages, guide-only route excluded. No automation, private reports or environment inventory changes.

FULL `/tmp/playbook-dec03-final-audit`: 109 routes × 320/375/768/1280px = 436 views; 6968 passed, 8 warning/failed-rule results, **0 errors**, 872 manual-review prompts. No threshold relaxation or route exclusions. The earlier run was explicitly stopped after a prose edit and is not release evidence. This final run used the frozen build.

Retained warnings:
- _learn_commands @ 375px: style.color-count — 375px: 色 14 種類（上限 12）
- _learn_commands @ 320px: style.color-count — 320px: 色 14 種類（上限 12）
- _learn_commands @ 768px: style.color-count — 768px: 色 14 種類（上限 12）
- _learn_commands @ 1280px: style.color-count — 1280px: 色 15 種類（上限 12）
- _updates_claude-code-settings-backdoor-2026-11 @ 768px: rhythm.line-length — 768px: 1行 40 字超 1 か所: 42字「Google Threat Intelligen」
- _updates_claude-code-settings-backdoor-2026-11 @ 1280px: rhythm.line-length — 1280px: 1行 40 字超 1 か所: 57字「Google Threat Intelligen」
- _updates_monai-label-cairn-2026-11 @ 768px: rhythm.line-length — 768px: 1行 40 字超 1 か所: 42字「CJ Moses（AWS Security Bl」
- _updates_monai-label-cairn-2026-11 @ 1280px: rhythm.line-length — 1280px: 1行 40 字超 1 か所: 57字「CJ Moses（AWS Security Bl」

Manual checks: all three affected articles at 320px/1280px, no horizontal overflow or broken images/browser errors; text-only 200% at 320px, keyboard link focus and mobile table-of-contents Enter open/close pass. Header and actions screenshots visually inspected; new card inspected at original and 480×320 against canonical GitHub references, including shoulder/paw continuity and one tail. Exact prompt and original saved in illustration-library/dec03-docker-card.json. Card is a conceptual illustration, not a screenshot or proof of exploitation.

Primary-source limitations are explicit in each article. Exact-head CI and merge-SHA Pages/normal production URLs are required before reporting publication.

## DOMPurify の更新情報（2026-12-05）

機械検査・表示の確認は Mac mini の Claude が外で行う（結果は PR に）。
FULL で `/updates/` の 375・320px に横はみ出しを確認。タイトルの冒頭が一つの句として折り返されなかったため、タイトルの文言に区切りを入れた。
記事ページで全要素の文字サイズを2倍にしたとき、320px で概要が横に39pxはみ出したため、概要の設定名を日本語に言い換えた。修正後の表示は Claude が再確認する。
- 追記（同日、Mac miniの実ブラウザ・Claude）：直したあとの版で `npm run check` 0件、`npm run build` 110ページ、`npm test` 全111件成功。FULLの `npm run design:audit` はerror 0（warning 8件はすべて既存の記事・ページで、この記事には無い）。記事ページは320・375・1280pxで最初のTabが「本文へスキップ」、ブラウザーのエラー0。文字だけ200%（ルート200%と全要素2倍の2通り）で320・1280pxとも横スクロール0。一覧 `/updates/` は320・375・1280pxで横スクロール0、カードの画像と見出しの折り返しを目視した。

## ARTEX の続報（2026-12-08）

Codex の sandbox では tsx の IPC と Chromium が使えず、確認は Claude が Mac mini で実施。

- `npm run check` は 0 errors / 0 warnings / 0 hints。
- `npm run build` は110ページを生成し、Complete。
- `npm test` は全111件成功（失敗0）。
- `npm run design:audit` の FULL（320・375・768・1280px）は error 0。この記事の375・1280pxは failed 0。この worktree の `dist` を `127.0.0.1:4397` の `astro preview` で配信し、`DESIGN_PREVIEW_URL` で指定した。4387番ポートでは12月5日の別 worktree の preview が古い記事を返していた。
- FULL の警告は、既存3ページ（`learn/commands` の色数と、`claude-code-settings-backdoor`・`monai-label-cairn` の英語の出典名の行長）と、この記事の FBI の出典名の行長（`rhythm.line-length`、768pxで42字・1280pxで57字）。FBI の出典名を短い日本語に変更した（再測定の結果は下の追記）。
- トップの「新着・更新」と `/updates/` に ARTEX 記事の新しい見出しが出ることを、`dist/index.html` と `dist/updates/index.html` で確認した。一覧のサムネイルは既存の ARTEX 専用画像。
- `og:title` と `og:description` は記事固有。`og:image` は更新情報共通の `ogp/default.png`（1200×630、生成済み）。すべての更新情報で共通の共有カードを使う既存仕様（#69・#80・#81 と同じ）を適用した。記事専用の共有画像は作成していない。
- 追記（同日、Mac mini の実ブラウザ・Claude）：出典名を直したあとの版で再測定。check 0件、build 110ページ、test 全111件成功、FULL の design:audit は 7032 passed / 8 failed（error 0）。この記事の警告は消え、残る警告は既存3ページのみ。この記事の 320・375・1280px は横スクロール0、最初の Tab が「本文へスキップ」、Tab で届く要素（26〜30）すべてにフォーカスの枠、ブラウザーのエラー0。文字だけ200%（ルート200%と全要素2倍）で横スクロール0。トップも同条件で0。`/updates/` は全要素2倍の 320・375px で横に265・210px はみ出すが、本番（変更前）も同じ値で、最大の原因は既存の DOMPurify のカード（この変更では悪化していない。次に一覧を触るときに直す）。記事ページ 375・1280px のファーストビューを目視し、新しい見出し・更新日 2026-12-08 を確認した。

## 2026-12-08 backlog publication validation

Validated artifact SHA `362dda5426c7a5540acc687af539abc237d96089`. Twelve new incident/advisory articles and one Node.js announcement update; private-environment-only reports excluded and already published DOMPurify/ARTEX reconciled. No intake or automatic publishing changes.

Independent 月猫Article editorial reviews cover all thirteen manuscripts at `1fb8b7b884f255a4d1610110ebcae17643a927f9`. Reviewer A covers ReLeak, Perplexity, CyberStrikeAI, both Astro articles and Node.js; reviewer B covers G.SKILL, TeamCity, HashiCorp, websocket-driver, cross-spawn, unzipper and node-tar. No blocking issues. Perplexity exposed-server wording corrected and sources supplemented at `5cb726cbd066a18b021a9e1d17fdc8a9a6f2e0e2`; reviewer A focused rereview confirms the correction and final title/lead/body connection. Reviewer B explicitly allowed the optional source additions without another round. Subsequent article-data change only removes a nonexistent related-lesson ID in ReLeak; the real agent-permissions link remains. No manuscript prose changes after review.

`npm run check`: 0 errors/warnings/hints; `npm run build`: 122 canonical public pages; `npm test`: 111 passed; `npm run build:design` and `npm run check:design-preview`: success.

Final frozen-build FULL `/tmp/playbook-dec08-release-audit`: 122 routes × 4 widths (320/375/768/1280) = 488 views, 7800 passed, 8 failed-rule warnings, 0 measurement errors, 976 manual-review prompts. No route exclusions or threshold changes. This final result supersedes the earlier pre-index-wrap audit, which is not release evidence.

Retained existing public warnings:
- _learn_commands @ 375px: style.color-count — 375px: 色 14 種類（上限 12）
- _learn_commands @ 320px: style.color-count — 320px: 色 14 種類（上限 12）
- _learn_commands @ 768px: style.color-count — 768px: 色 14 種類（上限 12）
- _learn_commands @ 1280px: style.color-count — 1280px: 色 15 種類（上限 12）
- _updates_claude-code-settings-backdoor-2026-11 @ 768px: rhythm.line-length — 768px: 1行 40 字超 1 か所: 42字「Google Threat Intelligen」
- _updates_claude-code-settings-backdoor-2026-11 @ 1280px: rhythm.line-length — 1280px: 1行 40 字超 1 か所: 57字「Google Threat Intelligen」
- _updates_monai-label-cairn-2026-11 @ 768px: rhythm.line-length — 768px: 1行 40 字超 1 か所: 42字「CJ Moses（AWS Security Bl」
- _updates_monai-label-cairn-2026-11 @ 1280px: rhythm.line-length — 1280px: 1行 40 字超 1 か所: 57字「CJ Moses（AWS Security Bl」

Current GUIDE FULL `/tmp/playbook-dec08-final-guide-audit`: 60 passed, 4 failed-rule results, 0 errors. The four retained results are style.color-count, 14 colors versus 12, one per width on the existing authoring color/example page. The guide, shared stylesheet and thresholds are unchanged in this patch. Do not report the guide as warning-free or use the public-page result to replace it. It is a non-public authoring-page warning, not a newly introduced article failure.

Manual measurement: all 13 changed article pages at 320/1280px, keyboard first real link and mobile table-of-contents Enter open/close; no horizontal overflow, broken images or browser page errors. Text-only 200% at 320px has no overflow. Independent visual reviewer actually inspected all 13 top/actions/text200 screenshots. Astro image-XSS and unzipper long fullPage captures had repeated-header capture corruption; focused recapture `/tmp/dec08-segmented` (17 overlapping viewport segments per page with scroll positions and one H1) showed continuous title/body/actions/sources/footer. Reviewer verified all segments and resolved both holds. Do not reuse the corrupted fullPage captures as evidence.

Update index: a pre-existing long identifier overflow at text200 was fixed with min-width:0 and overflow-wrap:anywhere on the card-copy container, keeping the arrow with the final short title fragment; no clipping or shortened text. Current 320/375/1280 × normal/text200 (6 views), keyboard activation of all three filter buttons, count and visibility state pass; no overflow. Main agent visually inspected normal mobile index and the formerly overflowing long-title card at text200.

Cards: main agent inspected 12 original PNGs and all at 480×320 in a contact sheet against canonical maintenance-lookout/API-key face and approved expressions. Two forelegs/two hindlegs/one tail traced, naturally hidden far legs documented. Palette, face, ears/paws inside frame and distinct compositions checked. 480×320/960×640 WebP/AVIF and digest uniqueness pass tests. Exact prompts, reference roles and individual anatomy notes are in illustration-library/dec08-cards.json; these derived scenes are not asserted to be newly user-approved character masters.

Remaining steps: same final HEAD CI, merge-SHA Pages deployment and all 13 normal production URLs/index/cards must succeed before reporting publication.

Independent focused index review at 362dda5 confirms long identifiers wrap at 320/375px text200 and arrow follows the title. PC captures were repeated after explicit img.decode(); both ARTEX and DOMPurify illustrations then displayed correctly and the reviewer resolved that capture hold. All six index views record complete images with positive natural dimensions. Earlier captures before decode are not used to approve PC image display.

## HashiCorp CIの続報の追記（掲載 12/8、更新 12/9）

- `npm run check` は138ファイルでエラー・警告・ヒント各0件。
- `npm run build` はサンドボックスが `tsx` の通信用ソケットを拒否したため停止。画像最適化は完了し、OGP生成を `node --import tsx` で実行した後、`astro build` で122ページの生成に成功した。
- 再ビルド後の `npm test` は `tsx` の起動まで成功し、同じソケット制限で停止。更新記事テストを `node --import tsx --test` で実行して11件、後続の日報下書きテストは18件すべて成功した。
- 独立レビュー、FULL検査、キーボード、文字200%、画面の目視は今回未実施。

### Claude（チェック担当）が worktree の外の環境で回した検証（2026-12-09）

- `npm run check` 0 error / 0 warning / 0 hint、`npm run build` 122ページ、`npm test` 全通過（サンドボックス外。ラッパーなし）。
- `npm run design:audit`（CUSTOM：記事・新着一覧・トップ × 375/1280）：初回 error 1（トップの新着カードの要約が375pxで最終行2字＝rhythm.orphans）→ 要約の文言を短くして 96 passed / 0 failed。
- `npm run design:audit`（FULL：122ページ×4幅＝488画面）：7800 passed / error 0 / 警告8件（#85 時点と同じ既存の8件。今回の記事は含まない）。閾値・除外の変更なし。
- 文字だけ200%（全要素の計算済み文字サイズを2倍。本文 12px→24px）：記事 320/375、新着一覧 375、トップ 375 で横はみ出し0。
- キーボード：記事・一覧・トップで Tab 順にスキップリンク→ロゴ→ナビ→本文の操作部品へ進み、フォーカス枠が見える（solid 3px／details・button は既定の枠）。
- 目視：記事の 375/1280、新着一覧 1280（先頭に 2026-12-09・専用カード）、トップの新着（先頭に表示）。
- 共有カード（OGP）：更新情報は全件が共通カード `ogp/default.png`（1200×630、サイト名と標語のみ）を使う作り。生成を確認し、記事の内容と食い違う文言は無い。og:title・og:description・og:image:alt は今回の題・要約と一致。

## GitHub の偽ダウンロードと偽スキル（2026-12-09）

- 作成時の確認（Codex）: `npm run check` は138ファイルでエラー・警告・ヒント各0件。記事スキーマ、日付、関連教材、表示ルート、画像の寸法とハッシュを確認した。カードの原寸と480pxで、手足と尾、荷札の見え方を確認した。
- 一次資料の照合（2026-12-09）: Socket（https://socket.dev/blog/github-mops-stealer、datePublished 2026-12-07T22:38Z）と AIR Security（https://www.air.security/blog-posts/trojanpony、2026-11-26）を Codex（codex exec --search）と Claude（curl、HTTP 200）の両方が本文で読んだ。チェックで3点を直した（Socket の公開時点で GitHub がキャンペーンのアカウントを削除し ZIP が落とせなくなった記載、盗む対象に AI コーディングツールの設定フォルダー、正規リポジトリへの仕込みを別の項に分離）。
- 機械検査（Claude）: `npm run check` 0/0/0、`npm run build` 123ページ、`npm test` 全通過。`npm run design:audit` CUSTOM（記事・新着一覧・トップ × 375/1280）96 passed / 0 failed。FULL（123ページ×4幅＝492画面）7864 passed / 8 failed（error 0）。8件は既存の learn/commands の色数と、claude-code-settings-backdoor・monai-label-cairn などの行長で、今回の記事は含まない。この worktree の `dist` を `127.0.0.1:4398` の `astro preview` で配信し、`DESIGN_PREVIEW_URL` で指定した（確認後に PID で停止）。
- 画面確認（Claude）: 記事・新着一覧・トップ × 320/375/1280 で横スクロール0、最初の Tab は「本文へスキップ」、40回の Tab で枠の無い要素は無し（最後の要素の後に body へ戻る1回のみ）、ブラウザーのエラー0。文字200%（html の font-size 200%）で横スクロール0。目視：記事 375/1280 のファーストビュー、新着一覧 1280 の先頭に 2026-12-09・専用カード（荷札を調べる猫。記事の「入手元を確かめる」と合う）。
- 共有カード（OGP）: 更新情報は全件が共通カード `ogp/default.png`（1200×630）を使う作り。生成を確認し、og:title・og:description・og:image:alt は今回の題・要約と一致。

## ARTEX の続報（2026-12-09）

Codex が追記し、確認は Claude が Mac mini で実施。初回の追記は fixes 9件・actions 5件で schema の上限（8件・4件）を超えて build が落ちたため、Codex が FBI FLASH の2項目を1つにまとめ、認証基盤の確認を既存の行動項目に統合した。

- 機械検査（Claude）: `npm run check` 0/0/0、`npm run build` 123ページ、`npm test` 全通過。`npm run design:audit` CUSTOM（記事・新着一覧・トップ × 375/1280）96 passed / 0 failed。FULL（123ページ×4幅＝492画面）7864 passed / 8 failed（error 0）。8件は既存の learn/commands の色数と、claude-code-settings-backdoor・monai-label-cairn の行長で、今回の記事は含まない。この worktree の `dist` を `127.0.0.1:4399` の `astro preview` で配信し、`DESIGN_PREVIEW_URL` で指定した（確認後に PID で停止）。
- 画面確認（Claude）: 記事・新着一覧・トップ × 320/375/1280 で横スクロール0、最初の Tab は「本文へスキップ」、40回の Tab で枠の無い要素は無し、ブラウザーのエラー0。文字200%（html の font-size 200%）で横スクロール0。目視：新着一覧 1280 の先頭に 2026-12-09 の ARTEX 続報（既存の画像）、記事 375 で最終更新 2026-12-09。
- 共有カード（OGP）: 更新情報は全件が共通カード `ogp/default.png`（1200×630）を使う作り。og:title は今回の題と一致。

## 2026-12-10 article publication

Validated artifact SHA `3848bbb24283e950c56a6230642afb91f019cffd`. Four new individual incidents/advisories (ws, Kubio, Apereo CAS, Fortra), Node.js release update, and restoration of ARTEX-specific coverage. Mops was already published and reconciled without duplicate. No intake, automatic publication, operational configuration or main checkout changes.

Independent 月猫Article reviews: initial `3786709b3880b52e5af1d734ede96634504caf62`; final `e36dd6e6e4410dfcde61a9e761c7f8fa5c05ab3e`. Editor A approved Node.js, focused ws date/old-series fixes, full new CAS manuscript and ARTEX restoration (equal to 808ab55 except review/update dates). Editor B approved focused Kubio administrator-condition and residue/recovery fixes plus full standalone Fortra manuscript. Facts, affected usage, conditional actions and unknown/solo-operator next steps reviewed separately from technical and UI QA. Article JSON after final editorial review differs only in publication/update metadata set to actual December 10; source/editorial reviewed date remains December 9. No later prose edits.

`npm run check`: zero errors/warnings/hints. Build: 127 canonical public pages. `npm test`: 111 passed. `npm run build:design` and `npm run check:design-preview` succeeded.

Frozen-build FULL `/tmp/playbook-dec09-audit`: 127 routes × 320/375/768/1280 = 508 views; 8120 passed, 8 retained failed-rule warnings, 0 measurement errors, 1016 manual-review prompts. No thresholds relaxed, routes excluded, or earlier results substituted. Retained existing warnings:
- _learn_commands @ 375px: style.color-count — 375px: 色 14 種類（上限 12）
- _learn_commands @ 320px: style.color-count — 320px: 色 14 種類（上限 12）
- _learn_commands @ 768px: style.color-count — 768px: 色 14 種類（上限 12）
- _learn_commands @ 1280px: style.color-count — 1280px: 色 15 種類（上限 12）
- _updates_claude-code-settings-backdoor-2026-11 @ 768px: rhythm.line-length — 768px: 1行 40 字超 1 か所: 42字「Google Threat Intelligen」
- _updates_claude-code-settings-backdoor-2026-11 @ 1280px: rhythm.line-length — 1280px: 1行 40 字超 1 か所: 57字「Google Threat Intelligen」
- _updates_monai-label-cairn-2026-11 @ 768px: rhythm.line-length — 768px: 1行 40 字超 1 か所: 42字「CJ Moses（AWS Security Bl」
- _updates_monai-label-cairn-2026-11 @ 1280px: rhythm.line-length — 1280px: 1行 40 字超 1 か所: 57字「CJ Moses（AWS Security Bl」

Current GUIDE FULL `/tmp/playbook-dec09-guide-audit`: 60 passed / 4 failed-rule results / 0 errors. Four retained results are the existing authoring page's 14 colors versus 12 at each width. Guide sources, shared stylesheet and rules unchanged. It is not reported as warning-free and is not replaced by public FULL results.

Manual measurements: all six affected article pages at 320/1280; first keyboard Tab reaches a real link, mobile contents toggles with Enter; no broken images, page errors or horizontal overflow. Text-only 200% at 320 has no overflow. Index at 320/375/1280 normal/text200 (six views) has no overflow; all three filter buttons activate with keyboard, counts/visibility match. Images are decoded before index screenshots and have positive natural dimensions. Independent visual review of actual current screenshots is recorded separately below.

Main agent compared four original PNGs and 480x320 contact sheet against GitHub canonical maintenance-lookout, API-key scene and approved A/F facial proportions. Individual shoulder/hip-to-paw trace, two forelegs/two hindlegs/one tail, naturally hidden far legs, crop and palette recorded in illustration-library/dec09-cards.json. Distinct scenes, 480x320/960x640 WebP/AVIF and digest uniqueness pass tests. Derived scenes are not claimed to be newly approved canonical character masters.

Same final HEAD CI, matching merge tree, merge-SHA Pages deployment and all six normal production URLs/index/cards must succeed before reporting publication.

Independent visual review at 3848bbb: all six top/actions and text200 page views, plus index six width/zoom conditions, have no blocking overlap/crop/readability issue. ARTEX and Kubio long fullPage captures showed repeated headers; these images are not approval evidence. Focused viewport recapture at /tmp/dec09-segmented produced 36 ARTEX and 24 Kubio segments. Reviewer actually inspected all 60 segments, confirmed continuous content from lead to footer with no repeated header, clipping or overlap, and resolved both holds. Each segment records one H1 and no horizontal overflow. Earlier fullPage repetition is capture corruption, not application rendering. Article/data/UI unchanged during recapture.

## 2026-12-10 アップロード教材の残件

対象原稿: 94f1dc3f909a02c72e2c7aefb57f8b06aaa06a9f。独立編集レビューはdabeeb6、図の矢印修正と冒頭短文化の独立表示再確認は32d5d801。最後の対象読者段落の短文化は主担当が意味の同一性を確認。

- check/build/test成功。図・署名URL表・比較details、320/1280、文字200%の実viewport、JS無効、キーボードを独立検品。表右列へ到達可能。fullPage撮影の反復は実表示で再現せず、実viewportで確認。
- 公開FULL:128経路×4幅、8184 passed / 8 failed / errors0 / review1024。新教材のfailed0。既存8件はcommandsの色数4幅、Claude設定とMONAIの長い英語出典各2幅。しきい値・対象は変更していない。
- GUIDE FULL:60 passed / 4 failed / errors0。既存の色数4幅。全合格とは扱わない。
- 証拠はmini /tmp/playbook-remaining-release、/tmp/playbook-remaining-guide-final、/tmp/remaining-independent-live。公開教材の確認項目と私的ハーネス本体は分離。

## 2026-12-10 残件の脆弱性5記事

本文の独立編集レビュー:27fa9f552e8d569f0ac9b4dbc49d67a7bf41d67e。最終実装05c6b61。Zodのメソッド連結を日本語で区切った変更は主担当が意味と文字200%を再確認。

- Vite、Zod、Next.js、Satori、globを個別の記事にし、既出と区別。5カードを原寸と480×320で顔・手足・尾・配色・切れを検品。独立表示レビューでも別絵と解剖に重大問題なし。
- 独立表示レビュー2回でPC表の狭窄を修正。最後のmobile見出し幅は指摘どおり局所修正し、主担当が全5表を実測・目視。10表の検証でmobile全幅、PC説明200px以上。
- 320/1280、文字200%、キーボード、目次、画像読み込み、一覧6条件のフィルターを確認。独立の200%実viewport78枚に本文欠落なし。最終機械確認は全5記事overflow0・keyboard失敗0・pageerror0、一覧6条件overflow0・filter失敗0。
- check/build/test、build:design/check:design-preview成功。
- 公開FULL:133経路×4幅、8504 passed / 8 failed / errors0 / review1064。既存8件はcommands色数4幅とClaude設定/MONAI英語出典各2幅。今回5記事failed0。
- 全頁JPEG撮影は長い更新一覧でChromiumのencode上限に達し停止。ハーネス既存の--no-screenshotsで同じ全経路・4幅・全判定を完走。ルールやしきい値の緩和、ページ除外はなし。目視は実viewportの分割画像と別検査で実施。
- GUIDE FULL:60 passed / 4 failed / errors0（既存色数）。全合格とは扱わない。
- 証拠はmini /tmp/playbook-advisories-complete、/tmp/playbook-advisories-guide-final、/tmp/advisories-table-final、/tmp/advisories-manual、/tmp/advisories-index。NIKKE/Vercel DBSCは公式現状の確認待ちで保留。

## 2026-12-10 ClickFix・暗号解析ポリシー・HCP Terraform続報

- 機械検査。 `npm run check` は142ファイルでエラー・警告・ヒント各0。 `npm run build` と `npm test` は `tsx` のIPCソケットで `EPERM`。該当する呼び出しを `node --import tsx` に置き換えて同じ処理を実行し、135ページのビルドと全テスト群（テスト114件、失敗0）が完了。更新カードのサイズ・重複およびAVIF配信の検査を含む。
- 素材確認。 `agent-field-tools` と `keys-and-records` の原本SHAを台帳と照合し、台帳に登録された既存更新カードの原本と重複なし。480×320のWebP単体で構図と主要な小物の収まりを目視した。
- 公開FULL。 `npm run design:audit -- --no-screenshots --out /tmp/kage154-full` はChromium起動時にSIGABRTで停止。プレビューも起動せず、全画面・4幅の測定、実ページの目視、キーボード、文字200%は未検証。独立編集レビューはチェック担当へ引き継ぐ。
- チェック担当の指摘1・2を修正
- チェック担当（Claude）の検証（Mac mini、preview 127.0.0.1:4541）。`npm run check` 0/0/0、`npm run build` 135ページ、`npm test` 全通過（tsx の IPC 制約は作る担当のサンドボックスだけで、通常の実行では発生しない）。
- design:audit 375・1280：トップ・新規2件・HashiCorp の詳細は各 32 passed / error 0。更新一覧は全頁撮影が 375 幅で高さ 65,550px になり Chromium の上限（65,535px）で停止（本番の一覧は 64,200px で通る）。一覧は FULL `--no-screenshots` で確認。
- FULL `--no-screenshots`（全経路・4幅）：8632 passed / 8 failed（error 0、既存の警告）/ 1080 review。
- 更新一覧 375・1280：横はみ出し 0、新規2件と HashiCorp のカード画像が読み込まれる。トップの新着（最新1件）は Anthropic の記事。文字200%（320・375、詳細3件）横はみ出し 0。キーボードのフォーカス枠 3px。カードの目視（1280）で構図・余白に崩れなし。
- OGP：更新情報は共通の `ogp/default.png`（1200×630）。og:title は記事の題と一致。
- 残る課題：更新一覧が長く、375 幅の全頁撮影が Chromium の上限を超える。一覧の分割か撮影方法の見直しが要る（この変更では扱わない）。

## 2026-12-11 minimatch 続報（GHSA-c859、escape()）

- 変更は `src/data/security-updates/minimatch-glob-2026-11.json` の1ファイル（文言・日付・出典）。画像・部品・スタイルは変えていない。
- 機械検査（チェック担当 Claude、Mac mini）：`npm run check` 0/0/0、`npm run build` 135ページ、`npm test` 114件全通過。
- design:audit 375・1280（preview 127.0.0.1:4559）：トップと記事 64 passed / 0 failed / error 0。更新一覧は全頁撮影が Chromium の上限を超えるため `--no-screenshots` で 32 passed / 0 failed / error 0。
- FULL `--no-screenshots`（全経路・4幅）：8632 passed / 8 failed（error 0、既存の learn/commands の色数と2記事の行長。今回の記事は4幅とも failed 0）/ 1080 review。
- 実ページ（記事・更新一覧・トップ × 320/375/1280、通常と文字200%）：横はみ出し 0、壊れた画像 0、ページエラー 0、最初の Tab は「本文へスキップ」。記事 375・1280 を目視し、表・注記・出典に崩れなし。
- OGP：共通の `ogp/default.png`（1200×630）。og:title は新しい題と一致。

## 2026-12-12 Python http.client の更新記事

- 内容照合: Python公式告知とCVE ProgramのPSF発行レコードで、応答の長さの扱い、CPython 3.16.0未満、MEDIUM（CVSS v4.0 6.9）を確認。修正PR #163346のマージは12月11日21:37:58 JST。GitHubのPRメタデータで3.11〜3.15向けの5件はOpen・未マージ。Python公式の一覧では各系列の最新版は修正マージ前の公開。3.11〜3.15の修正版は公式安定版で未公開（確認時点）。
- 機械検査: `npm run check` は142ファイルで指摘0。ビルドとテストでtsx CLIのIPCがEPERMになったため、OGP生成と更新記事テストを `node --import tsx` で実行。画像修正後に再実行し、画像最適化、OGP生成、Astroの136ページのビルド、テスト114件が成功した。新規記事ルートを全幅確認対象に登録した。
- 画像目視: ImageGenで修正。PNG原寸（1536×1024）と480幅のWebPで、APIキー挿絵・修正版表情D・GitHub Mopsカードの猫と顔を並べて比較した。成猫らしい細めの輪郭、白目が目立たない細い目、彫刻調の黒い毛並み、朱色のリュックを確認。両サイズで前脚2本・後ろ脚2本・尾1本・耳2つが枠内に収まり、長さの異なる紙片に文字はない。480×320と960×640のWebP・AVIFを再生成し、配信マニフェストを更新した。
- 公開前の残課題: `npm run design:audit`（FULL）はPlaywrightのChromiumが起動時にSIGABRTで終了し、全画面・全幅の計測は未検証。修正版のブラウザー上でのキーボード操作、文字200%、画面目視、および独立レビューは未実施。

## 2026-12-12 unzipper勧告の対象・修正版更新

対象SHA597c72ded4be94c0e071e6770d94ec2f085f307e。独立編集レビューで日付の混同を指摘、開発元公開7/17・DB初掲載12/8（日本時間）と12/12更新を区別し再確認済み。独立表示レビューで320/1280・文字200%の修正行、対応、出典、日付説明、一覧の更新日とリンクを実viewportで確認。既存カードは変更なし。

- check/build/test成功、build:design/check:design-preview成功。
- 公開FULLは136経路×320/375/768/1280、8696 passed / 8 failed / errors0 / review1088。今回の記事failed0。既存8件はcommands色数4幅、Claude設定/MONAI英語出典各2幅。
- 既存の--no-screenshotsで全経路・全判定を再測定。長い更新一覧の一括撮影上限に対して実viewportで別に目視し、対象除外・しきい値緩和・過去結果流用なし。
- GUIDE FULL60 passed / 4 failed / errors0（既存色数4幅）。全合格とは扱わない。
- キーボード・目次操作成功、320/1280・文字200%横はみ出し0、画像破損0、pageerror0。
- 証拠はmini /tmp/playbook-dec12-release、/tmp/playbook-dec12-guide-release、/tmp/dec12-manual。

日報候補は既出との重複を照合。Python/minimatch/cross-spawnは本番HTTP200を確認。新規記事を水増しせずunzipperの差分を既存URLへ反映し、非公開の日報や個別環境は転載しない。
