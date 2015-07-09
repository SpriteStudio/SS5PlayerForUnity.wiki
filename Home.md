==============================================================================

# SS5Player For Unity　v1.2.16

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## はじめに

本ソフトウェアは OPTPiX SpriteStudio 5 で作成したアニメーションを Unity 上で
再生するためのプレイヤープログラムのパッケージです。  
  
※本ドキュメントは、原則「Ver.1.2.3」を対象に記載されております（近日中に1.2.16での拡張機能について追記致します）。  
ご使用する前に右側のメニューにありますご注意の項目をお読みください。  

## バージョン1.2.16概要

SS5Player for Unityの本バージョンは、先までの正式公開（Masterブランチ）版の「1.2.3」と比較して下記の点が変更されております。  
- Ver.1.2.3からの累積バグ修正  
- Viewに付いている描画マネージャに対して、描画に使用するRenderQueueの初期値をスクリプトからランタイムで指定可能な機能追加（例えばNGUIなどとの表示プライオリティ共有などに使用可能な機能です）  
- 静的アニメーションデータの圧縮機能追加  
本圧縮機能は、現在インポート時に直接行えるようにはなっておりません。本件は今月中をめどにインポート時に行えるよう対応する予定です（Ver.1.2.17以降のバージョンで対応を予定しています）。  
    
- (重要)SpriteStudio5.5のデータ形式のインポートに対応  
7月にバージョンアップを予定しておりますSpriteStudio5.5では機能追加に伴いアニメーションファイルのフォーマットが変更（新機能分の情報が追加）となります。  
SS5Player For Unity　v1.2.15以前のバージョンでは、インポート時に行われるアニメーションデータのバージョンチェックによってエラーが出力されインポートする事ができません。  
v1.2.16はv1.2.3とインポートしたprefabに互換性があり、SpriteStudio5.5で追加される予定のエフェクトパーツをNULLパーツとしてインポートする事でSpriteStudio5.5のアップデート後もv1.2.3で作成した環境をそのままお使いいただく事ができます。  
SpriteStudio5.5で追加される新機能「エフェクト機能」に対応した本ソフトウェアは「Ver.1.3.x」バージョンとして、後日リリース予定となっております。バージョン1.2.xから1.3.xへの移行予定についてを参照してください。    

- Ver.1.2.3の機能概要については下記をご参照ください。  
[こちらをご参照ください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/v1.2.3%E3%81%AE%E6%A6%82%E8%A6%81)

## バージョン1.2.xから1.3.xへの移行予定について（重要）

「SpriteStudio5.5.0」で行われる機能拡張に対応するため、本ソフトウェアも「Ver.1.2.x」から「Ver.1.3.x」へのバージョン移行を下記の概略手順で行うことを予定しております。  

現在公開されている「1.2.x」バージョンの本ソフトウェアは「SprtiteStudio5.3.5までの機能に対応したプレーヤ」としてFixされ・「Ver.1.2.17」（予定）を「SpriteStudio5.3.5対応最終バージョン候補」としてリリースを行います。  
その上で、「SpriteStudio5.3.5対応最終バージョン候補」に対して一定期間内に発見されたバグを修正したものを「SpriteStudio5.3.5対応最終バージョン」としてリリースいたします（明確なバージョン表記は未定ですが、「SpriteStudio5.3.5対応最終バージョン候補」でリリースしたバージョン表記以降の「1.2.x」系バージョン表記になることは決定しております）。  

その後ある程度の期間をおいて、「SpriteStudio5.5」で新規に追加された機能に対応したバージョンとして、「1.3.x」バージョンを新規リリースする予定です（1.1.x系から1.2.x系への移行時と同様に、1.2.x系からの「線形更新ではない」ことにご注意ください）。  

「1.3.x」は新機能に対応する関係から「1.2.x」系とはデータの格納形式や内部処理構造が大幅に書き換わる可能性が低くありません。  
そのため、作成ツールをSpriteStudio5.5以降へと移行する場合、（プロジェクトの開発や運用状態を考慮した上で）「1.2.x」系での格納形式互換性を保つ必要がある場合などについては、Ver.1.3.x系ではなく・「Ver.1.2.16」以降の「Ver.1.2.x」系のプレーヤーへの移行もご検討の範疇に含めて頂けますよう推奨いたします。  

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