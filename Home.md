==============================================================================

# SS5Player For Unity　v1.2.16(SS5.3.5対応)

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## はじめに

本ソフトウェアは OPTPiX SpriteStudio 5 で作成したアニメーションを Unity 上で
再生するためのプレイヤープログラムのパッケージです。  
  
※本ドキュメントは、原則「Ver.1.2.3」を対象に記載されております。  
ご使用する前に右側のメニューにありますご注意の項目をお読みください。  

## バージョン1.2.3概要
[こちらをご参照ください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/v1.2.3%E3%81%AE%E6%A6%82%E8%A6%81)

## バージョン1.2.0～1.2.2について（重要）

以下の理由から、特にVer.1.2.0～Ver.1.2.2（Rel.2を除く）をご利用の方におかれましては、Ver.1.2.3へのアップデートを推奨いたします（また公式リリース前ではありますが、DevelopブランチにはVer.1.2.3のバージョンアップ版であるVer.1.2.15も正式リリース前公開されております）。  
また、MasterブランチとDevelopブランチの違いについては、MasterブランチはUnityのAssetStoreにあるものとバージョンをあわせてあり、Developブランチは次のAssetStoreでの公開までの間に発見されたバグなどが解消されているバージョンとなります。  
  
v1.2.2以降は1.1.18・1.2.0及び1.2.1からアニメーションファイルの形式が変わっているため、プレイヤーを更新した場合アニメーションの再インポートが必要となりますのでご注意ください。  
その他の変更点、注意点についてはこちらを参照してください。  
[v1.1 から v1.2 への移行マニュアル](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/v1.1--%E3%81%8B%E3%82%89--v1.2-%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB)

Ver.1.2.0(Alpha-2)については下記の重篤なバグが発見されております（本症状は、データの格納形式が大幅に変更された際の実装更新が原因となっていますので、Ver.1.1.18では起こりません）。
- 一定条件下でのインスタンス再生の不良が起こる場合がある
- 一部アトリビュートを使用した場合に静的アニメーションデータを破壊するケースがある  

Ver.1.2.1については1.2.3と比較して下記の点が異なります。
- アニメーションの再生に要するランタイム時のCPU占有率が（1.2.1以前のバージョンと比較して）約3分の1程度のオーダーで軽量化（すなわち3倍程度の高速化）されておりますが、アニメーションデータが増大する問題がある（本件はVer.1.2.2以降では、インポート時にデータサイズ優先か動作速度重視かの形式選択オプションが追加されております）

Ver.1.2.0～Ver.1.2.2については下記のバグが発見されております。
- Ver.1.1.18など以前のバージョンのデータに上書きインポートした場合に、インポータがメモリ参照の例外を出す場合がある。
- 上書きインポート時に、上書き前のデータと上書き後のデータでsspj内で使用しているssce数が異なる場合に、インポータがメモリ参照の例外を出す場合がある。

いずれも、Ver.1.2.2(rel.2)以降では解消されているため、Ver.1.2.2以前のバージョンをお使いの場合、Ver.1.2.3へのバージョンアップを推奨いたします。  
※Ver.1.2.3以降も何度か再インポートが必要な場合が出てくることが想定されるため、できる限りバッチインポータなどを使用して、再インポートの手間を軽減していただくことを推奨いたします。

## <a name="different-SSPU">SSPlayer for Unity との主な違い  
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/SSPlayer-for-Unity-%E3%81%A8%E3%81%AE%E4%B8%BB%E3%81%AA%E9%81%95%E3%81%84)

## <a name="Process-To-Import">データのインポート手順
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E6%89%8B%E9%A0%86)

## <a name="Process-To-Play">アニメーションの再生
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%86%8D%E7%94%9F)

[スクリプトの解説はこちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9)

## ご注意
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%81%94%E6%B3%A8%E6%84%8F)

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/question" target="_blank">FAQ</a>

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/bug" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入します。
  - 同じ欄に、ご利用のSS5Player のバージョンを記載(確認方法:UnityメニューのTools->SpriteStudio->About を選択)
  - 同じ欄に、ご利用のUnity のバージョンを記載(確認方法:UnityメニューのHelp->About Unity...を選択)
 - [Submit new issue] を押して完了です。

1. 再現データの添付が必要な場合
 - メール添付にて送付してください。
 - 宛て先はウェブテクノロジの専用アドレス `github-spritestudio@webtech.co.jp` になります。
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SS5PlayerForUnity]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

### <a name="report_issue_question">質問を投稿する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/question" target="_blank">こちら</a>で既に同じ内容の質問が無いかご確認ください。  

1. 同じ内容の質問があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の質問がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/request" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### 旧バージョンのドキュメントについて
[SpriteStudioArchiveをご参照ください。](https://github.com/SpriteStudioArchive)  

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。