よくあるお問い合わせ
=====

### OPTPiX SpriteStudio Import-SettingsダイアログにImportボタンが表示されない。

- 対応方法

  OPTPiX SpriteStudio Import-SettingsダイアログにImportボタンが表示されない場合があります。
  ボタンはダイアログのしたの方に隠れており、ダイアログの右下をドラッグし広げることで表示されます。

### OPTPiX SpriteStudio 5 と SS5PlayerForUnity で描画結果が異なる
  SS5PlayerForUnityではSpriteStudio本体のVer.4との互換性に対応していません。
  プロジェクト設定の互換性の項目にあります、Ver.4との互換性はすべてチェックを外した状態でデータを作成してください。

### アバターの着せ替のような、パーツの差し替えをしたい

- SS5PU v1.1

  アバターの差し替え可能なパーツをインスタンスパーツとして作成・設定して、
  それを「Script_SpriteStudio_PartsInstanceのPrefabChangeInstance関数」などで差し替えます。

  ・応用テクニック：インスタンスパーツの切り替え

  インスタンスパーツを使い、普段はダミーの透明のアニメーションオブジェクトを呼び出すようにしておきます。
  「実験機能」として提供されているScript_SpriteStudio_PartsInstanceのAnimationChangeInstance/PrefabChangeInstance関数を使用して再生するインスタンスアニメーションオブジェクトを切り替える事ができます。
  例えばアバターの衣装などを変更した場合に、追加のエフェクト等を表示するといった使い方が考えられます。
（望まれる動作仕様によっては、同関数の改造が必要になる場合があります）

- SS5PU v1.0

  A. 着せ替えのある箇所（例えば「髪」「服」など）を別のテクスチャ（セルマップ）で作成する。（その際に、新しいセルマップは、大元のセルと同じ大きさ・同じ配置・同じピボットでセルマップを作成する必要があります）

  B. Unity上で、そのテクスチャを割り当てた新規マテリアルをインスタンスのScript_SpriteStudio_PartsRootの「public Material[] TableMaterial」の該当箇所に設定を行う。

  以上の方法で差し替えが可能です（AとBは同時に行う必要があり、どちらか片方だけでは実現が不可能です）。
  アバターのようなキャラクタを作成する場合、アプリケーション全体でのドローコールの増加の可能性があります。

### スクリプトからのアニメの切替時に再生フレームが０に戻らないようにする方法

  Script_SpriteStudio_PartsRootの「AnimationPlay」関数の引数「FrameInitial」にあらかじめ読み出しておいた（同クラスの）FrameNoNowの値を設定することで可能です。
  （ただし、ラベルなどで再生区間を規定していた場合には、FrameNoStart～FrameNoEndの間になるように配慮して値を与える必要があります）

  制限として再生していたアニメーションと新規に再生するアニメーションとで、フレーム毎の動きが同じである必要があります。
  （最低でも、全フレーム数は同じでなくてはなりません。異なる場合「配列外を参照した」と言う例外エラーが出てしまう場合があります。全フレームの動きが同じでない場合、コマ飛びしたような現象が起こります）

### NGUI 上のコントロールの間に挟みたい

### インスタンスパーツの描画順序が OPTPiX SpriteStudio 5 と異なる

 同じ階層に複数のインスタンスパーツが配置されている場合、SpriteStudio 上では常にパーツの並び順(上が奥)になりますが、
 Unity 上ではその通りにならないケースがあります。
 この場合は、"優先度"アトリビュートのキーを打ち、描画順序を明示的に指定するようにしてください。

### カラーブレンド値・不透明度値などのアトリビュート値の取得方法

	例) 親パーツのカレントフレームの不透明度を得る。

	FrameNo = RootNode.FrameNoNow;
	OpacityRate = ParentNode.SpriteStudioData.AnimationDataOpacityRate[FrameNo];

	・カラーブレンドの場合
	
	ParentNode.AnimationDataColorBlend
	
	・その他、各種アトリビュート
	
	SpriteStudioData メンバが保持しています。
	
	各種アトリビュートの配列名は以下のクラスの定義位置をご覧ください。
	
	Library_SpriteStudio.AnimationData

### 不透明度アニメ(キーフレーム)を持っているか？

	通常パーツ(Script_SpriteStudio_Triangle* クラス) Part に対して
	
	if (Part.SpriteStudioData.AnimationDataOpacityRate.Length > 0)
	{
		// アニメがある
	}

### パーツにアタッチされるスクリプトの違い

	Script_SpriteStudio_PartsRoot	ルートパーツ
	Script_SpriteStudio_PartsNULL	NULLパーツ
	Script_SpriteStudio_Triangle2	通常パーツ(頂点変形なし)
	Script_SpriteStudio_Triangle4	通常パーツ(頂点変形あり)

### ルートパーツの取得方法

	下記メンバがルートパーツを指します。
	public Script_SpriteStudio_PartsRoot ScriptRoot;
	
	ルートパーツ(Script_SpriteStudio_PartsRoot)自身はこのメンバを持っていません

### インポート時に xxxx keyframe is out of range!! Parts:パーツ名 frame:時間 というエラーが出る

- 原因  
これは アニメーションの最終フレームを超える場所にキーフレームが打たれたssaeファイルをインポートした際に出ます。  
xxxx の部分は該当するアトリビュートの型を示します。  
例えば Vector3.Z とある場合は、Z座標か、Z軸回転のキーを示します。  
Float の場合は不透明度や当たり半径、Bool なら反転、非表示フラグなどと推測されます。  
	
- 対処方法  
 1. 問題のssae ファイルを OPTPiX SpriteStudio で開いて該当パーツの該当時間に移動し、カーブエディタを開きます。  
 1. 前述のアトリビュートの型から推測されるアトリビュートに切り替えて、最終フレームを超えた時間に置かれたキーフレームを探します。
 1. (範囲外のキーフレームと１つ前のキーフレームが補間でつながっている場合、フレームコントロール上で、該当アトリビュートの最終フレームにキーを打ちます)
 1. 次に、カーブエディタ上で範囲外のキーフレームを左ドラッグで囲んで選択し、Delete キーか、Ctrl+X を押して削除します。  
 1. ファイルを保存し、再度Unity でプロジェクトファイルをインポートしてください。  

### v1.0 ではマテリアルもテクスチャも１つしか使っていないのにドローコールがアニメの数だけ増える

- **2014/9/24 現在 v1.1 beta2 にて改善済みです。**

- 原因  
 こちらは下記の理由により現在の仕様になっています。  
 1. SS5での「優先度」アトリビュートの再現性の確実性の向上（1オブジェクト内で複数マテリアルを使用した場合の描画の正しさ）
 2. 複数オブジェクトのZ座標での描画優先度を確実性の向上
 3. 複数オブジェクトを同一Z値で配置した際の、Zファイトでの処理速度低下の軽減
 4. Flash パブリッシングへの対応のため

 以上を実現するためにマテリアルをアニメーション毎に複製し、シェーダ内の描画優先度を書き換えるようになっています。

- 対処方法  
現在のところユーザー様側で対処する方法はありません。  
しかしながら前述の理由の幾つかとトレードオフすることでドローコールを増やさない改修作業をv1.1にて予定しております。  
対応状況は[こちら](https://github.com/SpriteStudio/SS5PlayerForUnity/issues/32)で確認できます。  
 