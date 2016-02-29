（いささかSS5Player for Unityの本筋解説から外れる部分も多いですが）Unityではオブジェクトの動作を制御するために、MonoBehaviourクラスを継承したクラスで行いますが、その際にSS5Player for UnityのアニメーションオブジェクトをMonoBehaviour派生クラスで使用する際の注意点について下記致します。  

MonoBehaviourのライフサイクルや各関数の基本的な仕様については、
[「Unityマニュアル/スクリプト/スクリプティング概要/イベント関数の実行順」](http://docs.unity3d.com/ja/current/Manual/ExecutionOrder.html)
に解説が存在します。  
その上で、下記の注意点があります

- Awake関数:  
原則、Awake関数の中では、SS5Player for Unityのアニメーションオブジェクトへの操作を行わないことを推奨します。  

- Start関数:  
特にプログラムからアニメーションオブジェクトのprefabをinstantiateしていたりする場合、それらの実行時点でアニメーションオブジェクトのGameObjectが安定した状態で操作できない場合があります。  
そういった場合、アニメーションオブジェクトの「Rootパーツ（Script_SpriteStudio_Rootクラス）の取得」などについては（処理の安全性を考慮して）Update関数内で行う方法を推奨いたします。  

- Update関数:  
原則、アニメーションオブジェクトに対する操作処理などについては、本関数内から行うのが安全です。  
上記している「制御用オブジェクトからのRootパーツの取得」についても、本関数内の処理で行うとより安全かと思われます。  
具体的な取得方法については、本リファレンス内「[制御用GameObject等からのScript_SpriteStudio_PartsRootの取得](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9:-Script_SpriteStudio_PartsRoot%E3%81%AE%E5%8F%96%E5%BE%97)」をご参照ください。

※付記:  
Unityの各GameObjectは、Unityの仕様上「各GameObjectの実行順序はランダム（正確にはUnityの内部処理でシーン内に実体化された順序に依存し、実行時毎で異なる可能性がある）」となっております。  
そのため、「親子関係で連結しているから・アルファベット順でソートされて並んでいるから、このオブジェクトは実体化ないし実行されているはず」等の前提で処理を記載することは、思わぬ誤動作を生む場合があることに注意してください。


