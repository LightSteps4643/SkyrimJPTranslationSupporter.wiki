# Skyrim JP Translation Supporter (SJPTS)

Skyrim SEの各種プラグインを、Mod Organizer 2 (MO2) のロードオーダー全体でまとめて日本語化する作業を支援するツールです。<br>
[DSD (Dynamic String Distributor)](https://www.nexusmods.com/skyrimspecialedition/mods/107676) 向けの翻訳ファイルを、ESP/ESMを一切改変せずに生成します。

100を超えるMODを導入していると、「どのMODがどこまで翻訳済みか」を把握するだけでも大変ですし、個別にxTranslatorを実行するのもかなりの手間です。<br>
また、翻訳済みのMODであっても、別のMODの上書きによって、英語に戻ってしまうケースも多々あります。

**本ツールはロードオーダー全体を読み込み、既存のDSD翻訳・コミュニティ翻訳（xTranslator形式）・バニラ公式訳と突き合わせて「最終的に何が未翻訳か」を自動で洗い出し、複数の手法で翻訳を進めます。**

xTranslatorのようなMOD単位の翻訳エディタではなく、ロードオーダー全体を対象にした「接着剤・オーケストレーション層」という位置づけです。<br>
既存の翻訳資産を最大限活かしつつ、足りない部分を自動解決ロジックやLLM翻訳（AI翻訳）で補う、という設計です。

## 主な特長

- **MOD横断でロードオーダー全体の翻訳状況を自動把握**
- 出力はDSD形式で、ESP非改変・非破壊・導入や削除が容易
- **既存のDSD翻訳・xTranslatorコミュニティ翻訳ファイルを自動的に取り込み、MOD上書きにより英語に戻ってしまっているケースも日本語に再翻訳する**
- **[Skyrim Special Edition Mod データベース](https://skyrimspecialedition.2game.info)等で公開されているxTranslator用の翻訳ファイルを`import/plugin`フォルダに置いておくだけで、個別にxTranslatorを実行することなく、一括でDSDファイルとして生成・反映できる**
- 複数の自動解決手法（[意味翻訳・音訳分解・簡易名前解決](Advanced-Usage-Meaning-Translit)）で、一定の翻訳をカバー
- [ローカルLLM翻訳](Advanced-Usage-Local-LLM)・[クラウドLLM翻訳](Advanced-Usage-Cloud-AI)で、自動解決できなかった候補もさらに埋められる
- [Interface翻訳](Interface-Translation)で、MCM設定画面等のUIテキスト（`Interface\Translations`）も翻訳可能
- 〔β〕[SkyPatcher翻訳](Plugin-Translation#skypatcher翻訳β)で、SkyPatcherの`.ini`がゲーム起動時に書き換えるアイテム名・NPC名も日本語にできる

## 注意点

- **対応言語は英語→日本語のみです。**
  - 意味合成・音訳等の内部ロジックが日本語文法・カタカナ表記に強く依存した設計のため、他言語への翻訳は現状サポートしていません。
- **プラグイン翻訳の対応範囲は、Mutagenで読み取れるESP/ESM/ESLプラグイン内のレコード文字列と、SkyPatcherの`.ini`による名前の書き換え（β）です。**
  - 以下は現状サポートしておらず、翻訳の対象になりません。
    - 音声ファイル（ボイス等）
    - Papyrusスクリプト（`.pex`）内の文字列
    - DLLに直接書かれた文字列
- [Interface翻訳](Interface-Translation)は、`Interface\Translations`配下（MCM設定画面等、プラグインレコードの外側で管理されるテキスト）を対象にした、独立した翻訳機能です。対象外のケースは[Interface翻訳](Interface-Translation)のページを参照してください。
- **〔β〕SkyPatcherの`.ini`による名前の書き換えには、一部対応しています。**
  - SkyPatcherは、ESP/ESMを書き換えず、ゲーム起動時にレコードをパッチする仕組みです。このため、DSDで日本語化した名前が、起動時に英語へ戻されてしまうことがあります（例: Sentinel - An Equipment Overhaulの改名、Mark Unique Itemsが付ける`*`付きの名前）。
  - 本ツールは、SkyPatcherの`.ini`の名前の行を翻訳し、元の`.ini`を書き換えずに、翻訳版を別ファイルとして出力します。対象は、名前を書き換えられる14種類のレコードです。詳しくは[SkyPatcher翻訳](Plugin-Translation#skypatcher翻訳β)を参照してください。
  - **SKSEプラグイン自身の`.ini`による文言の設定、Papyrusスクリプトによる名前の設定は、対象外です。** これらの名称は、該当MOD側が日本語化に対応していなければ、原文のまま表示されます。

本ツールは、[Claude Code](https://www.anthropic.com/claude-code)（Anthropic社のAIコーディングエージェント）、および[houseCARL](https://www.nexusmods.com/skyrimspecialedition/mods/181738)（Skyrimロードオーダーのデータ層を扱うMCPツール）を活用した「バイブコーディング」で開発しています。<br>
AIの支援を受けつつも、実データでの動作検証を重ねながら開発を進めています。

## 重要 — 本ツールの目的

本ツールは、「未翻訳の英文を自動的に翻訳することを主目的にしたツール」**ではありません**。<br>
主な目的は以下です。

- ロードオーダー全体を通して、未翻訳の部分・件数・割合を確認すること
  → 大規模な未翻訳プラグインを見つけて、別途翻訳ファイルを探す・独自に翻訳するための手助けにする
- 日本語化済みの部分について、MOD導入による上書き等により再び英語化されてしまった部分を、個別対応せずとも再日本語化すること
- 作成済みのxTranslator用の翻訳ファイルを一箇所に放り込んでおけば、DSDとして一括で翻訳ができること
  → 個別にxTranslator翻訳を実行する手間を減らす
- （ついでに）簡単に対応が可能そうな部分は自動翻訳すること
- （ついでに）ローカルLLMやクラウドLLMでの翻訳にも対応すること
- SkyPatcherの`.ini`によって、ゲーム起動時に英語へ戻されてしまう名前も、日本語のまま保つこと（β）

「ワンボタンで全部翻訳されます！」とか「高品質な翻訳ができます！」といったツールではありません。

「いっぱいMODを導入したけどどれが翻訳済みでどれが未翻訳だったかわからないな～」<br>
「ちまちま日本語化してたけど数が多くてめんどくさいな～」<br>
「せっかく日本語化したのにMOD追加したら英語になっちゃったな～どこからどこまで上書きされちゃったかもわからないな～」<br>
「ローカルLLMとかAI翻訳させたいけど、プロンプト作るの面倒だな～」

といった作者個人の課題を解決するために作成しています。

## 前提となるMOD・環境

- [DSD (Dynamic String Distributor)](https://www.nexusmods.com/skyrimspecialedition/mods/107676) — 必須
- Mod Organizer 2 (MO2) — 他の環境では動作検証していません
- Windows 64bit — .NETランタイムを同梱しているため、個別のインストールは不要です
- Skyrim Special Edition — 動作確認済み: 1.6.1170（本ツール自体はゲーム本体を直接起動・参照しないため、DSDが対応しているバージョンであれば動作するはずです）

### LLM翻訳を使う場合のみ、追加で必要

- ローカルLLM翻訳: [Ollama](https://ollama.com/) ＋ 翻訳モデル（gemma4:26bを推奨。本ツールの開発時点で実機検証済み）
	- 詳細は[ローカルLLM翻訳](Advanced-Usage-Local-LLM)
- クラウドLLM翻訳: 「Claude」のアプリ版（デスクトップアプリ）のインストール・ログインが必要です
	- 詳細は[クラウドLLM翻訳](Advanced-Usage-Cloud-AI)

## マニュアル

- [クイックスタート](Quick-Start) — まずはこちらから
- [MOD（プラグイン）翻訳](Plugin-Translation)
  - [意味翻訳・音訳分解・簡易名前解決](Advanced-Usage-Meaning-Translit)
  - [ローカルLLM翻訳](Advanced-Usage-Local-LLM)
  - [クラウドLLM翻訳](Advanced-Usage-Cloud-AI)
  - 〔β〕[SkyPatcher翻訳](Plugin-Translation#skypatcher翻訳β) — SkyPatcherの`.ini`が書き換える名前を翻訳したい場合
- [Interface翻訳](Interface-Translation) — MCM設定画面等のUIテキストを翻訳したい場合

## Nexusページ・ソースコード・ライセンス

- Nexusページ: [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/189369)
- Nexus側が検疫等で一時的にダウンロードできない場合の代替配布先: [GitHub Releases](https://github.com/LightSteps4643/SkyrimJPTranslationSupporter/releases)
- ソースコード: [GitHubリポジトリ](https://github.com/LightSteps4643/SkyrimJPTranslationSupporter)（[Mutagen](https://github.com/Mutagen-Modding/Mutagen)（GPL-3.0）を利用しているため、本体もGPL-3.0で公開）
- 依拠している技術・データへの謝辞: [CREDITS.md](https://github.com/LightSteps4643/SkyrimJPTranslationSupporter/blob/main/CREDITS.md)
- 変更履歴: [CHANGELOG.md](https://github.com/LightSteps4643/SkyrimJPTranslationSupporter/blob/main/CHANGELOG.md)

## 作者

X (Twitter): [@LightSteps4643](https://x.com/LightSteps4643)

本ツールは、私にとって初めてのSkyrim向けMOD・ツール制作です。<br>
勝手が分かっていない部分も多いかと思いますので、至らない点があればご指摘いただけると助かります。<br>
不慣れゆえにご迷惑・お手間をおかけしてしまうこともあるかもしれませんが、何卒ご容赦いただけますと幸いです。
