本「NULLパーツ個別制御」機能群は下記で定義されています。  
クラス名: Script_SpriteStudio_PartsNULL  
スクリプトファイル: SpriteStudio/Script/Script_SpriteStudio_PartsNULL.cs  
  
また、関数群以外にも「各種コールバック」「ユーザーが扱うことが可能なメンバ変数」「アニメーション再生時の注意事項」なども記載されています。  
  
本機能群は、原則下記の呼び出し方法になります。  
本クラスのインスタンス名.関数名(....);  

--
## ▼表示状態制御関数群
パーツの表示状態制御のための関数群は、下記のものが提供されています。  

--
### 表示状態の設定  
public void HideSetForce(  
    　　　　　　　　　　　　　bool FlagSwitch,  
    　　　　　　　　　　　　　bool FlagSetChild,  
    　　　　　　　　　　　　　bool FlagSetInstance  
    　　　　　　　　　　　　　)  
  
__引数:__
- FlagSwitch: true...強制非表示 / false...表示（アニメーションデータに従う）  
- FlagSetChild: true...子パーツにも適用 / false...自身にのみ適用（省略時: false）  
- FlagSetInstance: true...「インスタンス」アニメーションの実体にも適用 / false...自身にのみ適用（省略時: false）  

__返値:__
  
__機能解説:__  
パーツの表示状態を設定します。  
ただし、本パーツに本関数で表示状態を設定しても、FlagSetChildがtrueでない限り効果は現れませんので注意してください。  
本関数で非表示状態にしても「表示されない」だけで、「アニメーションの更新」は行われますので、その点はご注意ください。  
  
FlagSetChildをtrueにすると、表示状態を（自身の直下の）子パーツ全てに設定します。  
FlagSetInstanceをtrueにすると、自身が呼び出している「（SpriteStudio5の機能名の）インスタンス」アニメーションの実体にも設定を行います。  
  
FlagSetInstanceは、特殊な設定を行うために付いていますが、実用上省略状態で使用しても殆ど問題ないと思われます。  
特にFlagSetInstanceについては、「インスタンス」アニメーションの実体に対して設定するよりも、呼び出し元の「インスタンス」パーツに対して本関数を呼び出した方が効果的なので、余程特殊な場合を除いてtrueを設定する機会はないと思われます。  
  
また、FlagSetChild・FlagSetInstanceはtrueにすると、子パーツを走査した処理を行うためCPU負荷がかかる場合がありますので、注意してください。  
  
--
## ▼トリガー型コライダ接触コールバック機能群
（SpriteStudio5の「当たり判定」設定で）同じGameObjectに付けられたコライダコンポーネントの「トリガー型のコライダ接触時」に発生するイベントをコールバックする機能群は、下記のものが提供されています。  
いずれも、（関数ではなく）プロパティでコールバック処理関数を設定します。  
また、本コールバックはアニメーション処理とは非同期に行われます（Unity内の物理・接触 処理と同期しています）。  
  
（プロパティ）  
- 接触開始: public FunctionCallBackOnTrigger FunctionOnTriggerEnter  
- 接触中: public FunctionCallBackOnTrigger FunctionOnTriggerStay  
- 接触終了: public FunctionCallBackOnTrigger FunctionOnTriggerEnd  

__機能解説:__  
トリガー型のコライダ接触時に呼び出されるコールバック関数を設定するためのプロパティです。  
本プロパティに直接関数（の参照）を代入することでコールバックが機能します（nullを設定すると、コールバックを行いません）。  
  
※上記プロパティは、いずれもMonoBehaviourクラスの
- OnTriggerEnter
- OnTriggerStay
- OnTriggerExit

に対応しています。  
  
__デリゲート型:__ （共通）  
public delegate void FunctionCallBackOnTrigger(  
    　　　　　　　　　　　　　Collider Self,  
    　　　　　　　　　　　　　Collider Pair  
    　　　　　　　　　　　　　);  
  
__デリゲート関数引数:__
- Self: 自分自身のコライダ
- Pair: 接触したコライダ
  
__デリゲート関数返値:__
  
__デリゲート関数機能解説:__  
接触を判定する際に、トリガーでの検知とコリジョンコンタクトでの検知の2種類がありますが、これらは、コライダに対してリジッドボディの有無や、その他運用状況で使い分ける必要があります。  
それらの使い分けについては、Unityの仕様を参照して下さい。  

--
## ▼コリジョン型コライダ接触コールバック機能群
（SpriteStudio5の「当たり判定」設定で）同じGameObjectに付けられたコライダコンポーネントの「コリジョン型のコライダ接触時」に発生するイベントをコールバックする機能群は、下記のものが提供されています。  
いずれも、（関数ではなく）プロパティでコールバック処理関数を設定します。  
また、本コールバックはアニメーション処理とは非同期に行われます（Unity内の物理・接触 処理と同期しています）。  
  
（プロパティ）  
- 接触開始: public FunctionCallBackOnTrigger FunctionOnTriggerEnter  
- 接触中: public FunctionCallBackOnTrigger FunctionOnTriggerStay  
- 接触終了: public FunctionCallBackOnTrigger FunctionOnTriggerEnd
  
__機能解説:__  
コリジョン型のコライダ接触時に呼び出されるコールバック関数を設定するためのプロパティです。  
本プロパティに直接関数（の参照）を代入することでコールバックが機能します（nullを設定すると、コールバックを行いません）。  
  
※上記プロパティは、いずれもMonoBehaviourクラスの
- OnCollisionEnter
- OnCollisionStay
- OnCollisionExit

に対応しています。  
  
__デリゲート型:__ （共通）  
public delegate void FunctionCallBackOnCollision(  
    　　　　　　　　　　　　　Collider Self,  
    　　　　　　　　　　　　　Collision Contacts  
    　　　　　　　　　　　　　);  
  
__デリゲート関数引数:__  
- Self: 自分自身のコライダ
- Contacts: 接触したコリジョンコンタクト情報
  
__デリゲート関数返値:__  
  
__デリゲート関数機能解説:__  
接触を判定する際に、トリガーでの検知とコリジョンコンタクトでの検知の2種類がありますが、これらは、コライダに対してリジッドボディの有無や、その他運用状況で使い分ける必要があります。  
それらの使い分けについては、Unityの仕様を参照して下さい。  

