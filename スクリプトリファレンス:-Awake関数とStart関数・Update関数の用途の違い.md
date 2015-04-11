Unityではオブジェクトの動作を制御するために、MonoBehaviourクラスを継承したクラスで行うことが大半ですが、SS5Player for Unityのアニメーションオブジェクトをそれらのクラスで使用する際の注意点について下記致します。  

- Awake関数:  
Awake関数はMonoBehaviourクラスを継承したクラスが実体化した一番最初に呼び出される関数です。  
原則本関数内の処理では、アニメーションオブジェクトに関する操作を行わないでください。  
本関数はStart関数と非常に似た役割を持っているため、混同する場合がありますが、本関数が呼び出された時点では「そのスクリプトがついているGameObject自体及びそのGameObjectについている他のコンポーネントが実体化や初期化されている保証がありません」。  
そのため、本関数内で「そのスクリプト自身の内容」以外を操作することは非常に危険な行為となりますので、注意してください。  

- Start関数:  
Start関数はMonoBehaviourクラスを継承したクラスが実体化した後に「そのスクリプトがついているGameObject自体及びそのGameObjectについている他のコンポーネントが初期化（Awake関数の実行）が終了した」状態で呼び出されます。  
ですので、本関数内で、初めて「そのGameObjectについている他のコンポーネント等を扱う」ことができるようになる他、自身のGameObjectの子GameObjectについても操作することが可能になります。  
ただし、SS5Player for Unityのアニメーションデータについては、制御用オブジェクトが（Unityの「Prefab in Prefab」問題を解決するために）通常とは異なる方法でRootパーツ以下のGameObjectを実体化する場合がありますので、子GameObjectに設置された「Rootパーツ（Script_SpriteStudio_PartsRootクラス）の取得」などについては（処理の安全性を考慮して）Update関数内で行う方法を推奨いたします（制御パーツを使用せず、独自で設置されたGameObjectをRootパーツの親として用いている場合については、その限りではありません）。  

- Update関数:  
Start関数が呼び出された後、毎ループ呼び出される関数です。  
原則、アニメーションオブジェクトに対する操作処理などについては、本関数内から行うのが安全です。  
上記している「制御用オブジェクトからのRootパーツの取得」についても、本関数から行うことを推奨いたします。  
具体的な取得方法については、本リファレンス内「[制御用GameObject等からのScript_SpriteStudio_PartsRootの取得](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9:-Script_SpriteStudio_PartsRoot%E3%81%AE%E5%8F%96%E5%BE%97)」をご参照ください。






