==============================================================================

# SS5Player For Unity　v1.3.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## はじめに

本ソフトウェアは OPTPiX SpriteStudio 5 で作成したアニメーションを Unity 上で
再生するためのプレイヤープログラムのパッケージです。  
  
__SS5Player for Unityの本バージョン「Ver.1.3.x」は、先までの「Ver.1.2.x（Ver.1.2系）」とは互換性がありませんので、特に既存プロジェクトへの適用時には注意してください。__  
  
本ドキュメントは、原則「Ver.1.3.0」を対象に記載されております。  

## バージョン1.3.x概要

SS5Player for Unityの本バージョンは、先までのVer.1.2.系と比較して下記の点の仕様が変更されております。  
- SpriteStudio5.5以降で搭載した、「エフェクト」機能に対応しています。  
- 今後の機能拡張や改良などを勘案し、「SS5Player for Unity」の仕様を再設計し・プログラムのほぼ全てを新造しなおしました。  
- プレーヤーの動作速度を向上させ、MonoBehaviourの使用を最低限にしました。そのためVer.1.2系と比較して、（動作プラットフォームやアニメーションデータによって効果は上下しますが）約1.5倍～5倍程度の高速化が期待できる場合があります。  
- データサイズを縮小・プレーヤーの動的ワークエリア（都度newされるワークエリアなど）の極力廃止で、使用メモリ量やガベージコレクト回数の減少などが期待できます。特に静的アニメーションデータ量は「圧縮しておく方が都合の良い一部アトリビュート」などについては圧縮オプションの有無に関わらず常に圧縮された状態になるため、全体的にデータサイズは縮小しています。  
- セルマップのデータを保持するようにしました。Ver.1.2系まではセルマップのデータはアニメーションデータに変換され・未使用のセル情報などは消失していましたが、Ver.1.3系ではSpriteStudio5上で設定されている全セルのデータがランタイム用に保持される仕様になっております。  
- シーンデータ構築の際の柔軟性を改善しました。特にカメラ・ビュー（描画マネージャ）・再生アニメーションが親子関係になっていなくても、シーンを構築できるようになりました。  
- シーンデータ構築の柔軟性向上に伴い、描画マネージャに存在した「RenderQueue」の動作を廃止しました（RenderQueue機能を使用せず、カメラのレイヤー及びDepthや描画マネージャのTransformのZ値などで管理する形に変更になりました）。  

__Ver.1.2系を使用している既存プロジェクトへVer.1.3を適用する場合は、組み込みの改修（全データの再インポートやスクリプトの変更など）などプロジェクト全体の動作検証も行う時間が発生すると思われますので、その点も考慮いただきますようお願いいたします。__  
何らかの都合によってprefabファイルのフォーマットや制御側のプログラム（スクリプト）を変更できない場合は、Ver.1.2系（現行最終バージョン1.2.29）からアップデートを行わずに・Ver.1.2系のまま使用することをも検討してくださいますようお願い申し上げます。  

## バージョン1.2系からの移行時の基礎手順について
既存プロジェクトをVer.1.3に移行する際の基本的な手順は下記になります。  
- 旧来のSS5Player For Unityのスクリプトを消す  
Unity上のProjectツリーの以下のフォルダの内容を消去します。  
 - Assets/SpriteStudio
 - Assets/Editor/SpriteStudio
- SS5Player For UnityのVer.1.3をインポートします。  
- スクリプトのコンパイルエラーを修正します。  
旧来のSS5Player For Unityの機能を使用しているスクリプトがコンパイルエラーを起こしますので、該当箇所をVer.1.3用に修正します。  
- SS5Player For Unity用のデータを再インポートします。  
データの再インポートと同時に、Hierarchy（シーン）上などで個別に再生設定などが行われているデータ群の設定を修正します。  
- プロジェクトの動作を確認します。  

以上でプロジェクトのコンパイルエラーがなくなり・動作が復元ができましたら、Ver.1.3への移行は（原則）終了になります。

## バージョン1.2系との同等機能の対応について
Ver.1.3では、各種スクリプトファイルやプリセットのプレハブのファイル名がVer.1.2系とは異なっています。  
下記に、代表的な対応を記載します。  
※「Ver.1.2.xのスクリプト名」→「Ver.1.3.xのスクリプト名」  
- 「Script_SpriteStudio_PartsRoot」→「Script_SpriteStudio_Root」  
- 「Script_SpriteStudio_LinkPrefab」→「Script_SpriteStudio_ControlPrefab」（※1）  
- 「Script_SpriteStudio_DrawManagerView」→「Script_SpriteStudio_ManagerDraw」（※2）  
- 「Script_SpriteStudio_PartsNULL」→（廃止）  
- 「Script_SpriteStudio_Triangle2」→（廃止）  
- 「Script_SpriteStudio_Triangle4」→（廃止）  
- 「Script_SpriteStudio_PartsInstance」→（廃止）  

主に旧「Script_SpriteStudio_Parts～」「Script_SpriteStudio_Triangle～」については、「Script_SpriteStudio_Root」に機能集約された関係から廃止されています。  
スクリプトから操作する場合のクラス等の各種対応は[こちらを参照ください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-Ver.1.3.x%E7%94%A8)  

（※1）機能スクリプトとしては引き継いでいますが、根本的な制御構造の変更から、その役割は大きく変わっております。特に展開オプションなどについては、廃止機能となっております。  
（※2）機能スクリプトとしては引き継いでいますが、Ver.1.3.0からは「Rendering Setting」の機能は廃止機能となっており、（値は設定できるものの）効果しません。  

## <a name="different-SSPU">SSPlayer for Unity との主な違い  
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/SSPlayer-for-Unity-%E3%81%A8%E3%81%AE%E4%B8%BB%E3%81%AA%E9%81%95%E3%81%84)

## <a name="Process-To-Import">データのインポート手順
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E6%89%8B%E9%A0%86)

## <a name="Process-To-Play">アニメーションの再生
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%86%8D%E7%94%9F%EF%BC%88Ver.1.3.x%E7%94%A8%EF%BC%89)

[スクリプトの解説はこちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-Ver.1.3.x%E7%94%A8)

## ご注意
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%81%94%E6%B3%A8%E6%84%8F)

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SS5PlayerForUnity]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

### 旧バージョンのドキュメントについて
[SpriteStudioArchiveをご参照ください。](https://github.com/SpriteStudioArchive)  

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。
