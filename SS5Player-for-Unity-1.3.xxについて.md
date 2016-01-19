==============================================================================

# SS5Player For Unity　v1.3.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## はじめに

本ソフトウェアは OPTPiX SpriteStudio 5 で作成したアニメーションを Unity 上で
再生するためのプレイヤープログラムのパッケージです。  
  
SS5Player for Unityの本バージョン「Ver.1.3.xx」は、先までの「Ver.1.2.xx（Ver.1.2系）」とは互換性がありませんので、特にバージョンアップ時には注意してください。  
  
本ドキュメントは、原則「Ver.1.3.0」を対象に記載されております。  

## バージョン1.3.xx概要

SS5Player for Unityの本バージョンは、先までのVer.1.2.系と比較して下記の点の仕様が変更されております。  
- SpriteStudio5.5以降で搭載した、「エフェクト」機能に対応しています。  
- プレーヤーの動作速度を向上させました。Ver.1.2系と比較して、（動作プラットフォームによって効果は上下しますが）約1.5倍～5倍程度の高速化が期待できます。  
- データサイズを縮小・プレーヤーの動的ワークエリアの極力廃止で、使用メモリ量やガベージコレクト回数の減少などが期待できます。  
- シーンデータ構築の際の柔軟性を改善しました。特にカメラ・ビュー（描画マネージャ）・プレバブが親子関係になっていなくても、シーンを構築できるようになりました。  
- 今後の機能拡張などを勘案し、プレーヤーのプログラムのほぼ全てを新規に設計・作成しなおしました。  

既存プロジェクトへ新バージョンを反映する場合は、組み込みの改修、動作検証を行う時間が発生すると思われますので、その点を考慮いただきますようお願いいたします。  
何らかの都合によってprefabファイルのフォーマットを変更できない場合は、Ver.1.2系（現行最終バージョン1.2.29）からアップデートを行わずにそのまま使用していただくことを検討してください。  

## バージョン1.2系との同等機能の対応について
Ver.1.3では、各種スクリプトファイルやプリセットのプレハブのファイル名がVer.1.2系とは異なっています。  
下記に、代表的な対応を記載します。  
- 「Script_SpriteStudio_PartsRoot」→「Script_SpriteStudio_Root」  
- 「Script_SpriteStudio_LinkPrefab」→「Script_SpriteStudio_ControlPrefab」  
- 「Script_SpriteStudio_DrawManagerView」→「Script_SpriteStudio_ManagerDraw」  
- 「Script_SpriteStudio_PartsNULL」→（廃止）  
- 「Script_SpriteStudio_Triangle2」→（廃止）  
- 「Script_SpriteStudio_Triangle4」→（廃止）  
- 「Script_SpriteStudio_PartsInstance」→（廃止）  

主に旧「Script_SpriteStudio_Parts～」「Script_SpriteStudio_Triangle～」については、「Script_SpriteStudio_Root」に機能集約された関係から廃止されています。  


