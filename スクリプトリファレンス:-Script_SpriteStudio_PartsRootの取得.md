--
## <a name="Caution-Script-Order">▼Script_SpriteStudio_PartsRootクラスの取得  

Script_SpriteStudio_PartsRootクラスは、インポートしたアニメーションデータの再生制御などを行うための機能群を提供しています。  
※Ver.1.3.x以降では、本クラスは「Script_SpriteStudio_Root」クラスに変更になっています。  

SS5Player for Unityは原則インポートしたアニメーションをスクリプトから制御するための専用のGameObject（以降これを「制御用オブジェクト」と呼称します）が、Rootパーツ（インポート時に「Prefab」フォルダ内に出力されるPrefabの最親GameObject）の親として付加されているプレハブを「インポート指定したフォルダのsspj名のフォルダ内（「Prefab」フォルダの親フォルダ）」に出力します。  
※インポート時の設定でこの制御用オブジェクトを出力しない設定を行うこともできます。  
  
本制御オブジェクトを使用せずに独自でGameObjectなどの下にRootパーツを設置しても構いません（ただし、その場合にはUnityの「Prefab in Prefab」問題が存在することにご注意ください）。  
  
原則、RootパーツはSpriteStudio5上でのルートパーツ（タイムラインの最も上に存在しているパーツ）に相当し、アニメーションデータを保持していますので、スクリプトからTransformなどを設定しても、アニメーションデータの更新で上書きされる可能性が高いため、必ず制御用オブジェクト（もしくはそれに相当するGameObjectを設置して）のTransformなどの制御を行うようにしてください。  

制御用オブジェクトの詳細については、[こちら（「制御用プレハブ」解説）](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E6%89%8B%E9%A0%86#Memo-Control-Prefab)をご参照ください。  
※制御用プレハブと制御用オブジェクトはほぼ同等のものとお考えください（制御用プレハブを実体化したものが制御用オブジェクトとご認識ください）。  
  
※Unityの「Prefab in Prefab」問題とは
- プレハブの中にプレハブを格納できない場合がある（これは主にUnityのバージョンによる問題で、現状は解消されているバージョンが殆どです）

- プレハブの中にプレハブ（子プレハブ）を格納すると、格納された子プレハブは元プレハブとのリンクが切れてしまい、元のプレハブを更新しても子プレハブが更新されない

といった事象を指します。

SS5Player for Unityは、「Script_SpriteStudio_LinkPrefab.cs（Ver.1.2.xまで）」「Script_SpriteStudio_ControlPrefab.cs（Ver.1.3.x以降）」を使用して間接的にプレハブを管理することで、これらの問題を解消できるよう考慮してあります。

  
--
### 制御用オブジェクトのスクリプトからScript_SpriteStudio_PartsRootを取得するサンプルコード  
こちらのコードは_Controlが付加されたのPrefab用のスクリプトとなります。  
インポート時にPrefabフォルダに出力されたPrefabでは Script_SpriteStudio_PartsRootの取得に失敗しますのでご注意ください。  

Ver.1.3.x以降
 ```
private Script_SpriteStudio_Root ScriptRoot;
void Update () 
{
		if(null == ScriptRoot)
		{
			ScriptRoot = Library_SpriteStudio.Utility.Parts.RootGetChild(gameObject);
		}
}

Ver.1.2.xまで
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
 
当該処理は、使用機会も少なくないため、「1.2.3」より後の直近の正式バージョンアップで、汎用ユーティリティ関数の一つとして実装する予定となっています。 
 
__※注意:  
上記サンプルでUpdate関数内で処理している理由は、Awake関数やSatrt関数で処理を行った場合「制御ノードの子として展開されるPrefabが、実際に実体化している保証がない」ためです__（Unityでの各オブジェクトや各コンポーネントの実行順序の仕様の問題からです）__。__  
詳細は、[こちら（スクリプトリファレンス内「Awake関数とStart関数・Update関数の用途の違い」）](
https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9:-Awake%E9%96%A2%E6%95%B0%E3%81%A8Start%E9%96%A2%E6%95%B0%E3%83%BBUpdate%E9%96%A2%E6%95%B0%E3%81%AE%E7%94%A8%E9%80%94%E3%81%AE%E9%81%95%E3%81%84)をご参照ください。

