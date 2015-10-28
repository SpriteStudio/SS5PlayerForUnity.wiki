==============================================================================

# SS5Player For Unity　v1.2.29

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## はじめに

本ソフトウェアは OPTPiX SpriteStudio 5 で作成したアニメーションを Unity 上で
再生するためのプレイヤープログラムのパッケージです。  
  
※本ドキュメントは、原則「Ver.1.2.3」を対象に記載されております（近日中に1.2.16での拡張機能について追記致します）。  
ご使用する前に右側のメニューにありますご注意の項目をお読みください。  

## バージョン1.2.16概要

SS5Player for Unityの本バージョンは、先までの正式公開（Masterブランチ）版の「1.2.3」と比較して下記の点が変更されております。  
- Ver.1.2.3からの累積バグ修正（更新内容詳細については、[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/issues/132)）  
- Viewに付いている描画マネージャに対して、描画に使用するRenderQueueの初期値をスクリプトからランタイムで指定可能な機能追加（例えばNGUIなどとの表示プライオリティ共有などに使用可能な機能です）  
- 静的アニメーションデータの圧縮機能追加  
本圧縮機能は、現在インポート時に直接行えるようにはなっておりません。本件は今月中をめどにインポート時に行えるよう対応する予定です（Ver.1.2.17以降のバージョンで対応を予定しています）。  
- (重要)SpriteStudio5.5のデータ形式のインポートに対応  
SpriteStudio5.5の対応についてを参照してください。  
    
- Ver.1.2.3の機能概要については下記をご参照ください。  
[こちらをご参照ください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/v1.2.3%E3%81%AE%E6%A6%82%E8%A6%81)


## （重要）SpriteStudio5.5の対応について
SpriteStudio5.5では機能追加に伴いアニメーションファイルのフォーマットが変更（新機能分の情報が追加）となります。  
  
SS5Player For Unity　v1.2.16では新機能エフェクト機能を使用したアニメーションを使用した場合に、NULLパーツへ変換し出力する事でprefabファイルの互換性を維持します。  
SS5Player For Unity　v1.2.15以前のバージョンでは、インポート時に行われるアニメーションデータのバージョンチェックによってエラーが出力され、SpriteStudio5.5のアニメーションをインポートする事ができませんのでv1.2.x系のプレイヤーをお使いの方は、事故を防ぐためにもv1.2.16へ更新していただきますようにお願いいたします。
  
SpriteStudio5.5の新機能に対応したSS5Player For Unityをv1.3.0としてprefabファイルの互換性のない形で作成する予定です。  
プロジェクトの都合などでprefabファイルのフォーマットを変更できない場合はSS5Player For Unity　v1.2.16（以降のv1.2.x）を継続して使用する事を検討してください。  
  
また、様々な要因から、v.1.2.16への更新もできない場合、[こちら](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/v1.2.x%E3%81%AESS5.5%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E5%AF%BE%E5%BF%9C%E3%83%91%E3%83%83%E3%83%81%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)にv.1.2.16と同等のインポートを行うためのパッチを紹介させて頂いております。  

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

### <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/question" target="_blank">投稿する前にこちらのFAQをご確認ください。</a>
- (重要)投稿した内容について  
投稿した内容は全て一版に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
各プレイヤー、各ツールにはそれぞれのIssueへ投稿してください。

- 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちら](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/bug" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にプレイヤーのバージョン番号をvX.X.Xとつけて概要を Title に記入します。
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
 - 先頭にプレイヤーのバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/request" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にプレイヤーのバージョン番号をvX.X.Xとつけて概要を Title に記入し、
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