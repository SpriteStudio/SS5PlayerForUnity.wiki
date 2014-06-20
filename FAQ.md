よくあるお問い合わせ
=====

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

	原因：
	これは アニメーションの最終フレームを超える場所にキーフレームが打たれたssaeファイルをインポートした際に出ます。
	xxxx の部分は該当するアトリビュートの型を示します。
	例えば Vector3.Z とある場合は、Z座標か、Z軸回転のキーを示します。
	Float の場合は不透明度や当たり半径、Bool なら反転、非表示フラグなどと推測されます。
	
	対処方法：
	問題のssae ファイルを OPTPiX SpriteStudio で開いて該当パーツの該当時間に移動し、カーブエディタを開きます。
	前述のアトリビュートの型から推測されるアトリビュートに切り替えて、範囲外に配置されたキーフレームを左ドラッグで囲み選択します。
	次に、Delete キーか、Ctrl+X を押して削除します。
	必要に応じてキーフレームを追加します。
	ファイルを保存し、再度インポートしてください。
