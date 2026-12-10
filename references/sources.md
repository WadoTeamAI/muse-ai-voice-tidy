# 出典一覧

手順・判断の基準の裏付けに使った物。端末やアプリの画面・設定の名前は版で変わるので、使う前に公式の最新ページで本人が確かめる。
「補助」は比べるため・失敗の例のために読んだ物で、一次情報には数えない。

| ID | 種別 | 名前 | URL・所在 | 取得日 | 使った所 |
|---|---|---|---|---|---|
| S1 | 公式 | iPhoneでテキストを音声入力する（Apple サポート） | https://support.apple.com/ja-jp/guide/iphone/iph2c0651d2/ios | 2026-12-07 | knowledge 自動句読点・記号の名前を言うと記号になる・処理の場所 |
| S2 | 公式 | Gboard での AI 音声入力（Gboard ヘルプ） | https://support.google.com/gboard/answer/17468539?hl=ja | 2026-12-07 | knowledge 端末側でつなぎ言葉が消えていることがある |
| S3 | 公式 | 音声入力（Gboard ヘルプ・Android） | https://support.google.com/gboard/answer/2781851?hl=ja&co=GENIE.Platform%3DAndroid | 2026-12-07 | knowledge 句読点のフレーズ・言語で使えない機能がある |
| S4 | 公式 | 音声で入力、編集する（Google ドキュメント エディタ ヘルプ） | https://support.google.com/docs/answer/4492226?hl=ja | 2026-12-07 | knowledge 「改行」「新しい段落」などの命令が文字のまま残る場合 |
| S5 | 公式 | 音声入力を使用して、PC 上でタイプをする代わりに話す（Microsoft サポート） | https://support.microsoft.com/ja-jp/windows/音声入力を使用して-pc-で話す代わりに入力する-fec94565-c4bd-329d-e59a-af033fa5689f | 2026-12-07 | knowledge 「読点」「句点」の命令・自動句読点の設定 |
| S6 | 公的 | 公用文作成の考え方（建議・文化審議会） | https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf | 2026-12-07 | knowledge 一文を短く・読点の位置で意味が変わる／SKILL Step 3 の長い文の目安（一文の長さの解説で、50〜60字ほどになったら読みにくくないかを意識するとしている所） |
| S7 | 公的 | くぎり符号の使ひ方〔句読法〕（案）（文化庁 国語施策の参考資料） | https://www.bunka.go.jp/kokugo_nihongo/sisaku/joho/joho/kijun/sanko/pdf/kugiri.pdf | 2026-12-07 | knowledge 読点は文の中止と副詞的な語句の前後に打つ |
| S8 | 公的 | 転記テキストの仕様（国立国語研究所・日本語話し言葉コーパスのマニュアル） | https://clrd.ninjal.ac.jp/csj/manu-f/transcription.pdf | 2026-12-07 | knowledge フィラーと言い直しの断片を別物として扱う |
| S9 | 公的 | 個人情報の保護に関する法律についてのガイドラインに関するQ&A（個人情報保護委員会） | https://www.ppc.go.jp/personalinfo/faq/APPI_QA/ | 2026-12-07 | knowledge 名前だけでも個人情報になりうる・不特定多数が見られる状態にする前に確かめる |
| S10 | 公式 | Addressing transcription misspellings（OpenAI Cookbook） | https://developers.openai.com/cookbook/examples/whisper_correct_misspelling | 2026-12-07 | knowledge 指示を凝らすほどAIが直しすぎて無い語を入れた例 |
| S11 | 講義 | スクール講義（要点） | 非公開（要点のみ） | 2026-12-07 | knowledge 現場の要点（音声入力でAIに話しかける習慣・議事録は別の講義） |
| S12 | 講義 | 共通ナレッジ（要点）: 出力は作り直さず具体的に直してもらう | 非公開（要点のみ） | 2026-12-07 | knowledge 現場の要点（整えた後の直し方） |
| S13 | 講義 | 共通ナレッジ（要点）: 本人の言葉と解釈を分けて持つ | 非公開（要点のみ） | 2026-12-07 | knowledge 現場の要点・判断の基準（言い換えない） |
| S14 | 上流 | 上流の原本（比較）: 話した記録から知識を取り出す係の前処理 | 非公開（要点のみ） | 2026-12-07 | benchmark 上流・knowledge 消す物（フィラー・重複の統合・聞き取れない所の印） |
| S15 | 上流 | 上流の共通ナレッジ（要点）: 日本語の最終仕上げの線引き | 非公開（要点のみ）・上流 commit 763e29863e | 2026-12-07 | knowledge 足さない・順序を変えない・根拠の無い見込みを言い切りにしない |
| S16 | 補助 | spoken-draft-cleanup（公開されている Claude のスキル・個人作者） | https://github.com/lyndonkl/claude/tree/HEAD/skills/spoken-draft-cleanup | 2026-12-07 | benchmark 上位の事例・U7 の型 |
| S17 | 補助 | What Does Clean Verbatim Transcription Mean?（Rev） | https://www.rev.com/blog/resources/what-does-clean-verbatim-transcription-mean | 2026-12-07 | benchmark 上位の事例（文字起こし業の「消す物」の定義） |
| S18 | 補助 | 言語資料としての国会会議録（国立国語研究所の発表資料） | https://www2.ninjal.ac.jp/npcmj/wp-content/uploads/2017/03/20170304_Kinjo.pdf | 2026-12-07 | knowledge 会議録の整文は語順まで整える＝この係はそこまでしない |
| S19 | 補助 | transcript-fixer（公開されている Claude のスキル。スキル集の入口のみ確認し、中身はスキル登録サイトの紹介ページで読んだ） | https://github.com/daymade/claude-code-skills | 2026-12-07 | よくある失敗（流れのよい誤りより、見える違和感の方が安全） |
| S20 | 補助 | 文字起こしの整文（文字起こしサービスのブログ） | https://rimo.app/blogs/transcription-arrange | 2026-12-07 | よくある失敗（整えすぎると話し手らしさが消える） |

- 上流ミラー: 候補8件を見て、日本語の最終仕上げの線引き1件（S15）を使った。ほかは動画・ローンチ向けで該当なし
- おさる式: 講座資料の抽出2本と公開情報（本人の記事・X）を見たが、音声入力の清書にあたる役は見つからなかった（benchmark に「未確認」と書いた）
