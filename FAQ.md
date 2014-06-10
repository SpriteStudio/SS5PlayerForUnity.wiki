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
