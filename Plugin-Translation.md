# MOD（プラグイン）翻訳

Skyrim JP Translation Supporterには、翻訳対象が異なる2つの独立した機能があります。<br>
このページで説明する「MOD（プラグイン）翻訳」は、ESP/ESM/ESLプラグイン内のレコード文字列（アイテム名・説明文・パーク説明・会話文等）を翻訳する機能です。<br>
MCM設定画面等のUIテキストを翻訳したい場合は、代わりに〔Beta〕[Interface翻訳](Interface-Translation)をご覧ください。

[DSD (Dynamic String Distributor)](https://www.nexusmods.com/skyrimspecialedition/mods/107676)向けの翻訳ファイルを、ESP/ESMを一切改変せずに生成します。

## 翻訳の仕組み

以下の優先順位で、候補ごとに解決を試みます。

1. **バニラコーパス**（常時有効）: バニラ本体・DSD・公式ローカライズ・既存のDSD翻訳・xTranslatorコミュニティ翻訳ファイル由来の完全一致訳
2. **意味翻訳・音訳分解・簡易名前解決**（任意）: コーパスの完全一致だけでは訳せない語彙も、複合語の意味分解やカタカナ音訳で機械的に埋める
3. **ローカルLLM翻訳・生成AI翻訳（クラウド）**（任意・β機能）: 上記でも解決しない候補を、AIモデルに翻訳させる

1.のバニラコーパスだけでも、既存の翻訳資産をMOD上書きによる英語化から救い出せます。2.以降は、より多くの候補を埋めたい場合に段階的に有効化する形です。

## 使い方

まずは[クイックスタート](Quick-Start)から始めてください。バニラコーパスのみの最小構成で、一通りの流れ（MO2再読込＆初期化 → 翻訳実行 → DSDファイル生成 → MO2へ導入）を確認できます。

さらに翻訳を進めたい場合は、以下を参照してください。

- [意味翻訳・音訳分解・簡易名前解決](Advanced-Usage-Meaning-Translit) — 追加コスト無しで自動解決の範囲を広げたい場合
- 〔Beta〕[ローカルLLM翻訳](Advanced-Usage-Local-LLM) — お手元のPCでAI翻訳したい場合
- 〔Beta〕[生成AI翻訳（クラウド）](Advanced-Usage-Cloud-AI) — より高品質な翻訳が必要な場合

## 対象外

- 音声ファイル（ボイス等）
- Papyrusスクリプト（`.pex`）内の文字列
- `Interface\Translations`配下のテキスト（MCM設定画面等） — こちらは〔Beta〕[Interface翻訳](Interface-Translation)が対象です
- SkyPatcher等、SKSEプラグインが実行時にアイテム名を書き換える方式のMOD（静的ファイル解析ベースの翻訳ツール全般で原理的に対応不可能です）
