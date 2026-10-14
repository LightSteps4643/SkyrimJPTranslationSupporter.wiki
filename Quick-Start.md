# クイックスタート（最小限: バニラコーパスのみ）

まずは追加設定なしで、すぐ試せる最小限の流れです。

1. 本体をお好きな場所に展開し、フォルダ直下の **「Skyrim_JP_Translation_Supporter.exe」** から起動します

   ![起動直後のメイン画面](pic/base.png)
   
2. メニューの「設定」から、MO2インスタンスフォルダを指定します

   ![設定ウィンドウ](pic/setting_annotated.png)
   
   MO2でグローバルインスタンスを利用していたり、パス設定を変更している場合は、「MO2パスの個別設定」から直接指定してください。
   
3. 「MO2再読込＆初期化」を押すと、ロードオーダーを読み込み、プラグインごとの翻訳状況（全体件数・未翻訳件数・翻訳率）が一覧表示されます

   ![MO2再読込＆初期化後のプラグイン一覧](pic/MO2_load_and_init_annotated.png)
   
4. （任意・おすすめ）[Skyrim Special Edition Mod データベース](https://skyrimspecialedition.2game.info)等で公開されているxTranslator用の翻訳ファイル（.xml）をお持ちの場合、`import/plugin`フォルダに置いてから「MO2再読込＆初期化」をやり直すと、自動的に取り込まれます。<br>該当MODについて、個別にxTranslatorを起動してインポート作業をする必要はありません。

   `import/plugin`フォルダは、「xTranslator翻訳XMLインポートフォルダを開く」ボタンからも開けます。

   このタイミングでxTranslator用翻訳ファイルを新規に導入した場合、再度「MO2再読込＆初期化」を実行してください。<br>単に投入するだけでは、翻訳状況の再読み込みはされません。
   
5. 翻訳したいプラグインにチェックを入れます

6. 「意味翻訳」「音訳分解」のチェックが入っている場合はひとまず外します（「簡易名前解決」は既定でオフです）。常時有効の「バニラコーパス」＝バニラ本体・DSD・公式ローカライズ由来の完全一致訳だけが適用される、最も確実な最小構成です。<br>※外さなくても基本的には動作します

7. 「翻訳実行」を押します

   翻訳処理が実行され、ビューの翻訳件数などが更新されます。<br>ビューの中の「詳細を確認」ボタンから、翻訳された内容を確認できます（訳文については編集も可能）

   ![詳細を確認ウィンドウ](pic/translation_detail.png)
   
8. 内容に問題なければ「出力ファイル生成」を押すと、`out`フォルダにDSD形式の翻訳データが出力されます

   `out`フォルダは、「出力フォルダを開く」ボタンでもエクスプローラで閲覧できます。<br>
   SkyPatcherの`.ini`を翻訳した場合（[SkyPatcher翻訳](Plugin-Translation#skypatcher翻訳β)）は、同じ`out`フォルダに、SkyPatcher用の`.ini`も出力されます。
   
9. 出力された`out`フォルダの中身を、新規MODとしてMO2に導入してください（最も高い優先度を推奨）

   MO2で「空のMODを作成」→ 作成されたMODを右クリックして「エクスプローラで開く」→ `out`フォルダの中身を、作成されたMODのフォルダにコピー＆ペースト

これだけでも、既存のDSD翻訳・コミュニティ翻訳（`import/plugin`フォルダにxTranslator形式の翻訳ファイルを置いておけば自動で取り込まれます）でカバーされている範囲は、MOD上書き等により英語に戻ってしまったケース等においても日本語翻訳が反映されます。

## 補足: 詳細ウィンドウの「解決方法（Notes）」列について

手順7の「詳細を確認」ウィンドウには、各候補がどの方法で解決されたかを示す「解決方法（Notes）」列があります。

- `SJPTS_AutoCorpus`系（`SJPTS_AutoCorpus` / `SJPTS_AutoCorpusDsd` / `SJPTS_AutoCorpusImported` / `SJPTS_AutoCorpusReferenceTaiyaku` / `SJPTS_AutoCorpusOverride` / `SJPTS_AutoCrossModPrecedent`）: 常時有効の「バニラコーパス」による完全一致
- `SJPTS_AutoCorpusMeaning` / `SJPTS_AutoCorpusMeaningTranslit`: [意味翻訳](Advanced-Usage-Meaning-Translit)
- `SJPTS_AutoCorpusTransliterate`: [音訳分解](Advanced-Usage-Meaning-Translit)
- `SJPTS_TranslationNameFallback`: [簡易名前解決](Advanced-Usage-Meaning-Translit)
- `SJPTS_TranslationLocalLlm`: [ローカルLLM翻訳](Advanced-Usage-Local-LLM)
- `SJPTS_TranslationCloudLlm`: [クラウドLLM翻訳](Advanced-Usage-Cloud-AI)
- `SJPTS_ModifiedByUser`: 詳細ウィンドウで手動編集した

末尾に`NoJapanese`が付く場合（例: `SJPTS_TranslationLocalLlmNoJapanese`）は、そのステージ自体は動作したものの、翻訳不要（元々日本語化する必要がない文字列）と判断されたことを示します。

## 補足: 未翻訳候補から除外されたものを確認する（`excluded_candidates.txt`）

「MO2再読込＆初期化」を実行すると、`PickUpTarget/excluded_candidates.txt`に、翻訳候補として抽出されなかった項目とその理由がまとめて出力されます。<br>
「このアイテム名が翻訳対象に出てこない」といった場合、このファイルを検索すると、除外された理由（バニラ由来／既に翻訳済み／表示文字列と判定できなかった等）を確認できます。

## さらに翻訳を進めたい場合

- [意味翻訳・音訳分解・簡易名前解決](Advanced-Usage-Meaning-Translit) — バニラコーパスの完全一致だけでは訳せない語彙も自動で埋めたい場合
- [ローカルLLM翻訳](Advanced-Usage-Local-LLM)
- [クラウドLLM翻訳](Advanced-Usage-Cloud-AI)
- 〔β〕[SkyPatcher翻訳](Plugin-Translation#skypatcher翻訳β) — SkyPatcherの`.ini`が書き換える名前（アイテム名・NPC名）も翻訳したい場合
