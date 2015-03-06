==============================================================================

# SS5Player for Unity　v1.2.0(Alpha-2)

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## はじめに

本ソフトウェアは OPTPiX SpriteStudio 5 で作成したアニメーションを Unity 上で
再生するためのプレイヤープログラムのパッケージです。  
  
※本ドキュメントは、原則「Ver.1.2.x」を対象に記載されております。

## バージョン1.2.0について（重要）

v1.2.0は1.1.18からアニメーションファイルの形式が大きく変わっているため、プレイヤーを更新した場合アニメーションの再コンバートが必要となりますのでご注意ください。  
その他の変更点、注意点についてはこちらを参照してください。  
[v1.1 から v1.2 への移行マニュアル](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/v1.1--%E3%81%8B%E3%82%89--v1.2-%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB)

## <a name="different-SSPU">SSPlayer for Unity との主な違い  
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/SSPlayer-for-Unity-%E3%81%A8%E3%81%AE%E4%B8%BB%E3%81%AA%E9%81%95%E3%81%84)

## <a name="Process-To-Import">データのインポート手順
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E6%89%8B%E9%A0%86)

### ご注意

#### <a name="Caution-Script-Order">Unity上で必要な設定について

 - プロジェクトのウィンドウ上で、SpriteSrtudio/Scriptのフォルダ内にある、どれか一つスクリプトを選択状態にします。
 - スクリプトのインスペクタの上の方にある「Execution Order」のボタンを押します。
 - インスペクタに「MonoManager」のインスペクタが開きますので、「＋」ボタンを押して、スクリプトを順次加えて・下記の設定を行ってください。
 ```
 Script_SpriteStudio_PartsRoot       : 1
 Script_SpriteStudio_PartsInstance   : 2
 Script_SpriteStudio_PartsNULL       : 3
 Script_SpriteStudio_PartsTriangle2  : 4
 Script_SpriteStudio_PartsTirangle4  : 5
 Script_SpriteStudio_DrawManagerView : 6
 ```

 - 設定が終わったら「Apply」ボタンを押す

Unityの仕様として、「スクリプト」及び「シーン上の各ゲームオブジェクト」の実行順序については「親→子」の順序が保障されているわけではなく、「各スクリプトコンポーネント・各ゲームオブジェクトで、ランダム（正確にはUnity起動毎などでロードされたオブジェクト順）」となります。そのため、スクリプトの実行順序をMono（.NET Frameworks）に対して設定を行う必要があります。
Unityリファレンス：http://docs-jp.unity3d.com/Documentation/Components/class-ScriptExecution.html

ただし、アプリケーションの動作実装や仕様によっては、上記の優先順位を調整する必要が出てくる場合があります。
それは主に「Script_SpriteStudio_DrawManagerView」や「Script_SpriteStudio_PartsInstance」の実行順序が対象である場合が多く、表示などに予期しない誤動作などが起こる場合、本スクリプトの実行順位を0ないし（アプリケーションで使用している他のスクリプトより）大きな値に設定したりして、適正な動作順序になるように調整してみてください。

#### <a name="Caution-Script-ReturnCode">プロジェクトのスクリプト改行設定について

Unity上で本プレーヤーを使用している際に、「プレーヤーの使用方法やアプリケーションのスクリプト記述が間違っていない」にも関わらず、（本プレーヤーのバグ以外で）下記の要因が揃った場合にアプリケーションの表示等が誤動作する症状が起こる可能性があります。

- アプリケーションのスクリプトで、注釈を「//」を使用して記載している。
- アプリケーションのスクリプトで、注釈などに全角文字（漢字など）を使用している。
- アプリケーションのスクリプトの改行コードの設定が「Microsoft Windows」以外に設定されている。

この場合に、下記の設定を行うことで、アプリケーションの誤動作を回避できる場合があります。

- MonoDevelop上でプロジェクトのスクリプトの記載ルールの改行コードを「Microsoft Windows」に設定する。
- その上でアプリケーションのスクリプト群を読み込み、保存しなおす（本プレーヤー及び、アセットストアなどで配布されているアセットのスクリプト等は、原則全角文字の使用が禁止されているため、恐らく保存しなおさなくても大丈夫だと思います）。
- （これはできればの範囲ですが）全角文字を使用した注釈を「//」ではなく「/\*～\*/」で記載する。

※上記設定は、「アプリケーションのステップ実行や・ブレークポイントを使用している」時に、「実際に実行している処理と、MonoDevelop上で示される実行行がずれている」場合などの対処としても有効な場合があります。

また、どうしても「//」を使用して、全角文字を注釈で使用しなくてはならない場合、下記の手段でも解消できる場合もあります。
- 注釈の末尾に「.」（半角ピリオド）を追加する


#### <a name="Caution-Usable-Collider">当たり判定について

インポートできるパーツの当たり判定の種類は下記になります。

- なし
- 四角形
- 円形（スケール影響なし）

これ以外の当たり判定種別は「なし」と同等に扱われますのでご注意下さい。  

※「四角形」「円形」は、Unity上ではtransformの影響を受けますので、transformで回転・スケールを変更すると、それらの値に影響を受けますので、ご注意下さい。

- インスタンスパーツの当たり判定について

  SpriteStudio5上でインスタンスパーツに当たり判定を設定する事ができますが、こちらの機能は推奨しておりません。
  当たり判定用のパーツを別途作成し運用してください。
  SpriteStudio5上でインスタンスパーツに当たり判定を設定できないようにする予定です。

#### <a name="Caution-Updating-Control-Prefab">制御用プレハブの更新について

- 制御用プレハブの名称が変更されていた場合、更新対象にはなりません。
- 制御用プレハブの格納場所が変更されていた場合、更新対象にはなりません。
- 制御用プレハブに他のコンポーネントなどが付いていても、それらに影響は与えません（Script_LinkPrefabの内容だけを更新します）
- 制御用プレハブを生成しない設定（インポート時の制御用プレハブ生成のチェックが外れている場合）でも、「（SSアニメーション名）_Control.prefab」が存在した場合、更新処理をかけます。

#### <a name="Caution-Label-Names">アニメーションのラベル名について
  アニメーションのラベルで「_start」「_end」の名称は特別な意味を持っています（それぞれ、アニメーションの先頭と終了フレームを意味します）。
  本ラベル名をユーザーがアニメーションに対して設置してしまった場合、SS5Player for Unityでは、インポート時に警告を出して「その名称がついたフレーム位置にはラベルが付いていない」ことにしてインポートしますので、ご注意ください。

#### <a name="Caution-Label-GetNowFrame">再生フレームの外部からの検知について

これはV1.0にも共通する仕様となりますが、Unityの場合、実際のプラットフォーム上でのアプリケーションの実行フレームレートが可変であるため、  Script_SpriteStudio_PartsRootクラスの再生フレーム番号などを「何かしらの同期処理」などに使用すると、「同じフレームが複数回再生」されたり「フレームがスキップしてしまう」ことが起き、誤動作などの元になるため、アニメーションとの同期処理には、できる限り「ユーザーデータ」をデータに設定し、そのコールバックを受け取る形で同期を行うことを推奨いたします。  

SS5PUのユーザーデータコールバックは、LateUpdateの実行タイミングで発行されるため、  
コールバック関数内では極力「次のUpdateで処理されるべき処理のためのパラメータ設定  
（例えば効果音データの識別名の確定など）」にとどめ、それらの実際の処理は「次に回ってくるUpdateのタイミング」で行うことを推奨いたします。  

#### <a name="Caution-Label-Warning">シーンセーブ時などに出るWarningについて

一部Unityのバージョン（主に4.3以降と思われます）で、エディタ上のプレイモードを停止した後で、シーンをセーブしたりした場合などに、  
「CombineInstanceの配列にnullが混じっている」  
という警告がコンソールに出る場合があります。  
これは描画マネージャとアニメーションオブジェクトの処理が切り離されたため、「プレイモードを終了したタイミング」によって、双方の動作状態の不整合などが原因で出てしまう警告と思われます。  
実際のアプリケーション動作上では問題がないと思われますので、現状、無視していただけますようお願い致します。  

また、同種の要因から、テストモード終了後に画面のアニメーションオブジェクトの表示が崩れる場合がありますが、これについてはシーンをセーブしたり・シーン中のアセット等を選択しなおすと（Unityの内部処理である程度各GameObject間の同期が取り直されるため）、 正常な表示に戻ります。  
一応、アプリケーションの動作状態に障害を起こすものではありませんが、今後のバージョンアップで（可能であれば）解消しようと思っておりますので、ご理解の程お願い致します。  

#### <a name="Caution-Label-Hide">OPTPiX SpriteStudio上での2つの非表示方法の反映の違いについて

これはV1.0以前からの仕様ですが、インポート時の誤解などが少なくないと思われるため、記載させて頂きます。  

OPTPiX SpriteStudio上でパーツを不可視状態にする方法には2種類存在し、  
(1) タイムライン上のアトリビュートの「非表示」を設定する。  
(2) タイムラインのパーツ名の前にある「目のアイコン」をクリックして不可視にする。  

この内、(2)はOPTPiX SpriteStudio上でのデータエディット時のサポート機能となっていますので、インポート時には、この設定は無視されます。  
アニメーションとして「表示しないパーツ」の場合には、(1)のタイムライン上に非表示のアトリビュートを設定して下さいますようお願い致します。  
※この挙動・制限は、バグではなく、仕様となっております）  

#### <a name="Caution-Label-Child">スプライトパーツの子として別のアニメーションオブジェクトをつける場合の注意点

V1.1ではインスタンスオブジェクト呼出に対応しているため、スプライトパーツの子として、別のアニメーションオブジェクトを接続する方法が2種類に増えました。  

[1] Unityのシーン上で該当するパーツの子として、直接インポートしたプレハブを設置する  
[2] インスタンスパーツ機能を使用する  

どちらの方法も、大した違いがないように見受けられますが、仕様として下記の決定的な違いがありますので、目的に合わせて使い分けるようにしてください。  

[1]の方法では、2つのアニメーションオブジェクトは、常に親子関係の影響を受けて（親に子が）追従します。  
また、それぞれ「独立したアニメーションオブジェクト」として（描画マネージャに）処理されますので、「描画の順序」は「それぞれのオブジェクトのPartsRootのカメラからのZ座標（距離）」で決定されます。  

一方[2]の方法では、呼び出されたインスタンスアニメーションは、呼出元のインスタンスパーツの「優先度」アトリビュートの値で描画順序が（呼出元のアニメーションに連動して）決定され、追従も呼出元のインスタンスパーツの「座標」「回転」「スケール」の影響を受けます（インスタンスパーツが何かのパーツの子として付けられていた場合、インスタンスパーツの親の「座標」「回転」「スケール」の値の影響も受けますが、「優先度」は親パーツの影響は受けません）。  


## <a name="Process-To-Play">アニメーションの再生
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%86%8D%E7%94%9F)

### シーン(Hierarchy)へ登録する

#### カメラの配置

Project - SpriteStudio - CameraのCamera2D pixel (720p or 1080p)をHierarchy 上にドロップしてシーンに登録します。  
シーンにデフォルトで登録されている Main Camera は通常、本パッケージでは使いませんので、他オブジェクトの表示に使わない場合は削除して頂いて構いません。

※この「Camera2D pixel (720p or 1080p)」は、カメラの設定サンプルとして用意してあるものですので、実際は「アプリケーションが想定する画面の大きさ（実際に表示される大きさとは異なります）」になるように設定してください。

#### View とは

Camera2D の子にあるView は通常の2D表示を行う場合に、「表示範囲」を定めるためのものです。
Cameraは前述のものでなくともOrthoカメラであれば問題ありませんが、View の設定も適切に行ってください。  

このViewは表示領域をスクロールしたりする場合の2D表示領域の特定に使用されます。  
このViewにスクリプトを設定することで、様々な2D上での表示操作を行うことができます。

#### Viewの原点の変更方法

デフォルトでは、表示範囲の中央が0, 0 になるよう、View のPositionは0, 0に配置されています。  
この値を変更することで原点位置を調整できます。  
```
例) 
 1080pのカメラの場合を例にすると、
 「-960, 540」で、左上が原点になり、
 「-960, -540」だと左下が原点になります。
```

#### アニメーションの登録と再生

シーンに登録したCamera2Dの子にあるViewの下に、インポートしたアニメーションPrefabをドロップします。  

再生ボタンを押してアニメーションが再生されることを確認してください。

#### 何も表示されない場合

何も表示されない場合は、Viewの表示領域外にドロップされている可能性があります。
ドロップしたオブジェクトのPosition をX=0, Y=0, Z=0 に移動してみて下さい。  

また、Sceneビューで表示されても、Gameビューでは表示されない場合、
シーンに存在する別のカメラと干渉している可能性があります。
もしデフォルトの Main Camera が存在している場合、不要なら削除するか、適切に設定を変更してください。

## <a name="Setting-Animation">アニメーションの設定

## <a name="Setting-Animation-Root">ルートパーツ用Inspector の情報

アニメーションPrefab の子オブジェクト(ルートパーツに相当)にはScript_SpriteStudio_PartsRootというスクリプトが付加されます。  
このオブジェクトはインスペクタによって下記の設定項目を参照・変更することができます。  

#### <a name="based_material_table"> Based-Material Table

アニメーションの表示に必要なマテリアルへの参照配列を示します。  
マテリアルはアニメーション内の全パーツが参照するセルマップの参照先イメージの数ｘ４シェーダ分だけ存在しています。

SpriteStudio 5 が持つ４種類のカラーブレンド方法を再現するために１つのイメージにつき常に４つのマテリアルが生成されます。

各マテリアルには下記４つのシェーダが割り当てられます。

- Mix（ミックス）
- Add（加算）
- Sub（減算）
- Mul（乗算）

※Unity 上で参照先のイメージを別のイメージへ置き換える場合は、上記4種のマテリアルを一度に入れ替えるようにします。

#### Animation Infomation

１つのssaeファイルに含まれる全アニメーションが列挙されています。

各項目の意味は下記の通りです。

- Start Frame-No    [開始フレーム]
- End Frame-No      [終了フレーム]
- Base FPS          [単位時間]:(１フレーム当たりの表示秒数)

各アニメーションは１つのタイムライン上に連結されて保存されます。  
そのため、アニメーション毎にタイムライン上のどの区間に割り当てられているかを示す「開始・終了フレーム」が存在します。

#### Initial/Preview Play Setting

- [Animation Name]

	再生するアニメーション名を指定します。  
	アニメーションが複数含まれる場合は、ここで別のアニメーションを選択し切り替えることができます。

- [Range Start Label]

	再生するアニメーションの再生範囲の先頭の基準ラベルを選択します。  
	※「Animation Name」で選択されているアニメーション中にラベルが設定されていると、本項目が現れます。  
	選択されているアニメーション中にラベルが設定されていない場合、再生範囲の先頭の基準位置は「選択されているアニメーションの先頭」に固定されます。  

- [Range Start Offset]

	再生するアニメーションの再生範囲の先頭を「Range Start Label + 本値」の位置にします。  
	「Range Start Label」のフレーム位置を0とした場合の値になります。  
	「Range Start Label + 本値」の結果は、「Range Start Label未満のフレーム数になる」「再生範囲の終端位置を超える値」「選択されているアニメーションの終端フレームを超える」ような設定を行うことはできません。  

- [Range End Label]

	再生するアニメーションの再生範囲の終端の基準ラベルを選択します。  
	※「Animation Name」で選択されているアニメーション中にラベルが設定されていると、本項目が現れます。  
	選択されているアニメーション中にラベルが設定されていない場合、再生範囲の終端の基準位置は「選択されているアニメーションの終端」に固定されます。  

- [Range End Offset]

	再生するアニメーションの再生範囲の終端を「Range End Label + 本値」の位置にします。  
	「Range End Label」のフレーム位置を0とした場合の値になります。  
	「Range End Label + 本値」の結果は、「Range Start Label未満のフレーム数になる」「再生範囲の終端位置を超える値」「選択されているアニメーションの終端フレームを超える」ような設定を行うことはできません。  
	
- [Initial Start Offset]

	再生するアニメーションの「再生開始時」のフレーム位置を設定します。  
	設定されている再生設定範囲の先頭を0とした場合の値になります。  
	本値はループ時などには考慮されず、あくまで「再生開始時のフレーム位置」という設定にとどまります。  

- [Play-Pingpong]

	チェックされていると、再生区間を往復（ピンポン）再生します。  
	チェックされていない場合、再生区間を単方向再生します。  

- [Rate Time-Progress]

	再生スピードを倍率で指定します。  
	値は「アニメーションの経過時間に対する係数」であるため、  
	1.0fで等速・2.0fで倍速・0.5fで半分速になります。  
	また、マイナスの値を設定すると、逆再生を行います。  
	※ただし、Ver1.0より前のバージョンでは、マイナスの値を設定して逆再生を行うことはできませんので注意してください。  

- [Number of Plays]

	再生回数の指定を行います。  
	1でループしない（1回のみの再生）・0で無限回数ループになります。  

- [Reset(Reinitialize)]ボタン

	インポート直後の設定に戻します。  

#### その他

- [Hide-Force]

	チェックされていると、そのアニメーションを強制的に非表示状態にします。  

## <a name="Setting-Animation-Sprite">スプライトパーツ用Inspector の情報

ルートパーツの子に存在している個別オブジェクト（各スプライトパーツに相当）には、「Script_SpriteStudio_Triangle2」もしくは「Script_SpriteStudio_Triangle4」というスクリプトが付加されます。  
このオブジェクトはインスペクタによって下記の設定項目を参照・変更することができます。  

- [Hide-Force]

	チェックされていると、そのスプライトパーツを強制的に非表示状態にします。  

## <a name="Setting-Animation-View">View用Inspector の情報

SS5からインポートしたデータを表示する画面全体の表示制御を行うためのViewオブジェクトにはScript_SpriteStudio_DrawManagerViewというスクリプトが付加されます。  
このオブジェクトはインスペクタによって下記の設定項目を参照・変更することができます。  
※Ver.1.0以前のバージョンでは、本項目はルートパーツ用のオブジェクトのインスペクタで設定可能です。  

#### Rendering Setting

Unity上でレンダリングが行われる際に、複数マテリアルの描画順序によって想定した画像が出ないことを調整するためのパラメータ群です。  
非常に特殊な設定になりますので、本項目の内容とUnityの仕様をご理解頂いた上で使用するようにして下さい。

- [Render-Queue Base]  

	描画順序の最も大きな区分での順序を指定するものです。  
	シェーダに記載される"Queue"タグでの指定と同じものとなります。  
	"Queue"タグにないパラメータとしては
	- Shader Setting : デフォルトの値で、使用するシェーダのTag"Queue"で義される値を使用します(本パッケージに内包される全シェーダは「Transparent」に設定されています)。

	- User Setting : 非常に特殊な設定で、次の[Render-Queue Offset]の値を「絶対値」として、描画順序指定とします。  
	※余程のことがない限り、本設定は「Shader Setting」のままで構いません。

- [Render-Queue Offset]

	[Render-Queue Base]に対するオフセット値で、本値が大きい程後から描画
	されます。  
	主に、「同じZ値を持つスプライト同士が重なってチラつく場合」などの
	調整用途で使用して下さい。  
	シェーダで"Queue"タグを"～ + x"と書いた場合と同様の効果となります。
	本値には負数を設定しないで下さい。

- [Rate Z Effect]

	__※この設定は、Ver1.1以降では廃止されました__（Ver.1.1以降では自動でZソートを行います）__。__

	スプライトのtransformのPosition.zを参考に、描画するカメラのClipPlaneの「Near」と「Far」の区間を「1.0f～0.0f」とし・スプライトがこの区間の中に入っている時のCameraからの距離（最遠:0.0f～最近:1.0f）とした値に、本値を乗算したものを描画順序の考慮に入れます。  
	本値に0を指定すると、各アニメーション間でのZ値の違いは描画順序には考慮されません。  
	本値には負数を設定しないで下さい。

	具体的な描画順序値は  
	[Render-Queue Base] + [Render-Queue Offset] + (nZ * [Rate Z Effect])  
	になります（「nZ」は1.0f～0.0fの間に変換されたNear PlaneからのZ距離）。  
	さらに、この値に各アニメーション内での優先度などから割り出された描画順序が足されることになります。  
	そしてこの値が大きい程、後から描画が行われることになります。  

-	__注意__:  
	最終的な描画順序値が、[Render-Queue Base]で指定されている値の範囲を超えないような設定にするようにして下さい（範囲外の値になった場合の正常動作については保証いたしません）。  
	（[Render-Queue Base]の選択を切り替えると、そのキューの持つ値範囲がその下に表示されるようになっています）。  
	これらの値の詳細については、UnityのReference Manualの「ShaderLab syntax: SubShader Tags」内の「Queue」タグの解説に記載がありますので、そちらを参照して下さい。  

## <a name="Control-Animation">アニメーションの操作

インポートしたアニメーションをスクリプトから制御するための専用のゲームパーツ
（以降これを「コントロール用パーツ」と呼称します）が、rootパーツの親として付加
されています。  
原則として、スプライトの動きなどの制御は、このコントロール用パーツにスクリプト
を付加して行う前提です。

- 制御用PrefabのスクリプトからScript_SpriteStudio_PartsRootを取得するサンプルコード  
こちらのコードは_Controlが付加されたのPrefab用のスクリプトとなります。  
Prefabフォルダに出力されたPrefabでは Script_SpriteStudio_PartsRoot の取得に失敗しますのでご注意ください。  

 ```
private Script_SpriteStudio_PartsRoot ScriptRoot;
void Update () 
{
		if(null == ScriptRoot)
		{
			int Count = transform.childCount;
			Transform InstanceTransformChild = null;
			for(int i=0; i<Count; i++)
			{
				InstanceTransformChild = transform.GetChild(i);
				ScriptRoot = InstanceTransformChild.gameObject.GetComponent<Script_SpriteStudio_PartsRoot>();
				if(null != ScriptRoot)
				{
					break;
				}
			}
		}
}
```

一方、rootパーツに付加されているスクリプトは、インポートしたアニメーションの
各種設定を参照・変更したり、初期状態を設定するためにあります。  
コントロール用パーツからアニメーションの再生状態を制御する場合、本rootパーツ
のスクリプト内にある関数を使用して行います。  
  
__※注意:  
上記サンプルでupdate関数内で処理している理由は、Awake関数やSatrt関数で処理を行った場合「制御ノードの子として展開されるPrefabが、実際に実体化している保証がない」ためです__（Unityでの各オブジェクトや各コンポーネントの実行順序の仕様の問題からです）__。__  

アニメーションの操作は、各アニメーションに紐づいている
Script_SpriteStudio_PartsRootを通して行います。  
詳しい引数等はScript_SpriteStudio_PartsRoot.csへ記載しておりますのでそちらを
ご参照ください。

ここでは、現在publicとして公開している関数のみ列記します。  
下記関数以外についても、publicとして定義してあるものがありますが、それらは
主に子パーツ群との連絡用に使用される関数ですので、使用しないで下さい。

- アニメーション名から再生用インデックスを取得  
public int AnimationGetIndexNo(string AnimationName)

- アニメーションの再生開始  
public bool AnimationPlay(  
    　　　　　　　　　　　　　int No = -1,  
    　　　　　　　　　　　　　int TimesPlay = -1,  
    　　　　　　　　　　　　　int FrameInitial = -1,  
    　　　　　　　　　　　　　float RateTime = 0.0f,  
    　　　　　　　　　　　　　PlayStyle KindStylePlay = PlayStyle.NO_CHANGE,  
    　　　　　　　　　　　　　string LabelStart = "",  
    　　　　　　　　　　　　　int FrameOffsetStart = int.MinValue,  
    　　　　　　　　　　　　　string LabelEnd = "",  
    　　　　　　　　　　　　　int FrameOffsetEnd = int.MaxValue  
    　　　　　　　　　　　　　)

- アニメーションの再生停止  
public void AnimationStop()

- アニメーションの一時停止設定  
public bool AnimationPause(bool FlagSwitch)

- アニメーションが再生中かの状態取得  
public bool AnimationCheckPlay()

- アニメーションが一時停止中かの状態取得  
public bool AnimationCheckPause()

- アニメーションの強制非表示設定  
public void HideSetForce(  
    　　　　　　　　　　　　　bool FlagSwitch,  
    　　　　　　　　　　　　　bool FlagSetChild=false,  
    　　　　　　　　　　　　　bool FlagSetInstance=false  
    　　　　　　　　　　　　　)  

- 使用マテリアルの取得  
public Material MaterialGet(  
    　　　　　　　　　　　　　int TextureNo,  
    　　　　　　　　　　　　　Library_SpriteStudio.KindColorOperation Operation  
    　　　　　　　　　　　　　)  


### <a name="Control-Animation-CallBacks">コールバックの指定

本アセットでは後述するいくつかの条件を満たした時にユーザーが指定した関数をコールバックさせることができます。  
コールバックの設定・取得を行うにはプロパティを使用します。  
プロパティにnullを指定するとコールバックは行われません。

- アニメーションの再生が終了した時

    プロパティ名: Script_SpriteStudio_PartsRoot.FunctionPlayEnd
    
    デリゲート定義:  
    public delegate bool FunctionCallBackPlayEnd(GameObject ObjectControl);

    引数解説:  
    ObjectControl : コントロール用パーツのゲームオブジェクト

    返値解説:  
    true : 当該スプライトオブジェクトをヒエラルキー内に残存させる  
    false : 当該スプライトオブジェクトをヒエラルキー内から削除する

    注記:  
    本コールバックは、アニメーションのデコード最中に行われると様々な面で
    不都合が生じるため、最終フレームの検知と同じ処理フレームで呼ばれますが、
    （全子パーツのUpdate処理が終了した後で呼ばれる）rootパーツのスクリプトの
    「MonoBehaviour.LateUpdate」の処理内から呼び出されます。

    LateUpdate内での厳密な処理順序は下記の様になります。
    1. 描画
    2. 検知されたユーザーデータのコールバック
    3. 本コールバックの処理

- アニメーションを再生中、ユーザーデータのキーが設定されたフレームに来た時

    プロパティ名: Script_SpriteStudio_PartsRoot.FunctionUserData
    
    デリゲート定義:  

    public delegate void FunctionCallBackUserData(  
    　　　　　　　　　　　　　GameObject ObjectControl,   
    　　　　　　　　　　　　　string PartsName,  
    　　　　　　　　　　　　　Library_SpriteStudio.AnimationData AnimationDataParts,  
    　　　　　　　　　　　　　int AnimationNo,  
    　　　　　　　　　　　　　int FrameNoDecode,  
    　　　　　　　　　　　　　int FrameNoKeyData,  
    　　　　　　　　　　　　　Library_SpriteStudio.KeyFrame.ValueUser.Data Data,  
    　　　　　　　　　　　　　bool FlagWayBack  
    　　　　　　　　　　　　　);
    
    引数解説:  
    ObjectControl: コントロール用パーツのゲームオブジェクト  
    PartsName: ユーザーデータが検知されたパーツ名  
    AnimationDataParts: ユーザーデータが検知されたパーツのSpriteStudioアニメーション再生管理情報  
    AnimationNo: ユーザーデータが検知された際のアニメーション番号  
    FrameNoDecode: ユーザーデータが検知された、再生時のフレーム数  
    FrameNoKeyData: 検知されたユーザーデータが定義されている、パーツ内フレーム番号  
    Data: 検知されたユーザーデータ  
    FlagWayBack: 往復（ピンポン）再生時の行き道か帰り道か  
    　　　　true == 帰り道  
    　　　　false == 行き道  

    注記:  
    本コールバックは、フレームスキップが起こった場合、スキップされた区間内にあるユーザーデータを全てコールバックします（コールバック順はパーツ毎にフレーム順を守ります）。  
    また、本コールバックは、アニメーションのデコード最中に行われると様々な面で
    不都合が生じるため、ユーザーデータの検知と同じ処理フレームで呼ばれますが、
    （全子パーツのUpdate処理が終了した後で呼ばれる）rootパーツのスクリプトの
    「MonoBehaviour.LateUpdate」の処理内から呼び出されます。
    
    LateUpdate内での厳密な処理順序は下記の様になります。
    1. 描画
    2. 本コールバックの処理
    3. アニメーション終了時のコールバック

    また下記のプロパティで値が格納されているかどうかを知ることができます。

    - Data.IsNumber : 整数データを所有しているか？
    - Data.IsRectangle : 領域データを所有しているか？
    - Data.IsCoordinate : 頂点データを所有しているか？
    - Data.IsText : テキストデータを所有しているか？
    
    上記の各値が「true」である場合に、下記の各値を取得できます。
    - uint型: Data.Number
    - Rect型: Data.Rectangle
    - Vector2型: Data.Coordinate.Point
    - string型: Data.Text

    ※各プロパティがfalseの場合は値が有効でない（SS上で設定されていない）ことを意味するため、値を取り出そうとしても正常な動作が保証されない事に注意して下さい。

- 自身のコライダが他のコライダと接触した時（トリガー型）

    - 接触開始 プロパティ名: Script_SpriteStudio_PartsRoot.FunctionOnTriggerEnter
    - 接触中   プロパティ名: Script_SpriteStudio_PartsRoot.FunctionOnTriggerStay
    - 接触終了 プロパティ名: Script_SpriteStudio_PartsRoot.FunctionOnTriggerEnd

    ※上記プロパティは、いずれもMonoBehaviourクラスの  
    OnTriggerEnter  
    OnTriggerStay  
    OnTriggerExit  
    に対応しています。
    
    デリゲート定義（共通）:  
    public delegate void FunctionCallBackOnTrigger(Collider Self, Collider Pair);
    
    引数解説:  
    self: 自分自身のコライダ 
    Pair: 自分自身と接触したコライダ
    
    注記:  
    接触を判定する際に、トリガーでの検知とコリジョンコンタクトでの検知の2種類が
    ありますが、これらは、コライダに対してリジッドボディの有無や、その他運用状況
    で使い分ける必要があります。  
    それらの使い分けについては、Unityの仕様を参照して下さい。  
    本、コールバックはアニメーション処理とは非同期に行われます（Unity内の物理・接触
    処理と同期しています）。

- 自身のコライダがコリジョンとの接触した時（コリジョン型）

    - 接触開始　Script_SpriteStudio_PartsRoot.FunctionOnCollisionEnter
    - 接触中  　Script_SpriteStudio_PartsRoot.FunctionOnCollisionStay
    - 接触終了　Script_SpriteStudio_PartsRoot.FunctionOnCollisionEnd
    
    ※上記プロパティは、いずれもMonoBehaviourクラスの  
    OnCollisionEnter  
    OnCollisionStay  
    OnCollisionExit  
    に対応しています。
    
    デリゲート定義（共通）:  
    public delegate void FunctionCallBackOnCollision(Collider Self, Collision Contacts);
    
    引数解説:  
    self: 自分自身のコライダ  
    Contacts: 自分自身のコライダと接触したコリジョンコンタクト情報
    
    注記:  
    接触を判定する際に、トリガーでの検知とコリジョンコンタクトでの検知の2種類が
    ありますが、これらは、コライダに対してリジッドボディの有無や、その他運用状況
    で使い分ける必要があります。  
    それらの使い分けについては、Unityの仕様を参照して下さい。  
    本、コールバックはアニメーション処理とは非同期に行われます（Unity内の物理・接触
    処理と同期しています）。

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/question" target="_blank">FAQ</a>

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/bug" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - ページ右の [Add Labels] で[bug]を選択します。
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
 - ページ右の [Add Labels] で[question]を選択します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnity/labels/request" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - ページ右の [Add Labels] で[request]を選択します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。