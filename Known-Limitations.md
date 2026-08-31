# 既知の制限事項

SkyPatcher等、SKSEプラグインが実行時にアイテム名を書き換える方式のMOD（ESP/ESMを書き換えず、ゲーム起動時にメモリ上でレコードをパッチする仕組み）については、本ツールおよびDSD・xTranslatorを含む、静的ファイル解析ベースの翻訳ツール全般で、原理的に検知・翻訳できません。
該当MOD側が日本語化に対応していない場合、その名称は原文のまま表示されます。

**例**: Sentinel - An Equipment Overhaul — SkyPatcherでアイテム名を動的に上書きしています。Fur ArmorがFur Coatになるなど。
