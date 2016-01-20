本機能群は下記で定義されています。  
クラス名: Library_SpriteStudio.Utility.Parts  
スクリプトファイル: SpriteStudio/ScriptLibrary/Utility/Parts.cs  

本関数群は、静的（static）関数として提供されているため、（呼出元インスタンスを必要とせず）原則下記の呼び出し方法になります。  
Library_SpriteStudio.Utillity.Parts.関数名(....);  
  
--
## ▼マテリアル関係ユーティリティ関数群
  
本分類内で提供されている関数群は、シーン上のSS5Player For Unityの機能コンポーネントを持つGameObjectなどの取得が主な役割となっています。  

--
### カメラの取得（親走査型）  
public static Camera CameraGetParent(  
    　　　　　　　　　　　　　GameObject InstanceGameObject  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceGameObject: 走査を開始するGameObject  

__返値:__
- 発見されたカメラ  
null ... 発見できなかった  

__機能解説:__  
InstanceGameObjectからシーン構成の親をたどり、最初に発見されたCameraコンポーネントのインスタンスを返します。  
シーン構成の最上位までたどりついた段階でCameraコンポーネントを持つGameObjectがみつからなかった場合、本関数はnullを返します。  
また、InstanceGameObjectがCameraコンポーネントを持っていた場合、本関数は「InstanceGameObjectの持つCamera」を返します。  
  
※参考:  
Script_SpriteStudio_ManagerDrawクラスの「Camera」がNone設定（==null: 自動検索）だった場合に、同クラスは本関数を使用してカメラを取得しています。  

--
### 描画マネージャの取得（親走査型）  
public static Script_SpriteStudio_ManagerDraw ManagerDrawGetParent(  
    　　　　　　　　　　　　　GameObject InstanceGameObject  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceGameObject: 走査を開始するGameObject  

__返値:__
- 発見された描画マネージャ  
null ... 発見できなかった  

__機能解説:__  
InstanceGameObjectからシーン構成の親をたどり、最初に発見されたScript_SpriteStudio_ManagerDrawクラスのインスタンスを返します。  
シーン構成の最上位までたどりついた段階でScript_SpriteStudio_ManagerDrawクラスを持つGameObjectがみつからなかった場合、本関数はnullを返します。  
また、InstanceGameObjectがScript_SpriteStudio_ManagerDrawクラスを持っていた場合、本関数は「InstanceGameObjectの持つScript_SpriteStudio_ManagerDrawクラス」を返します。  
  
※参考:  
Script_SpriteStudio_Rootクラスの「View(Manager-Draw)」がNone設定（==null: 自動検索）だった場合に、同クラスは本関数を使用してScript_SpriteStudio_ManagerDrawクラスを取得しています。  

--
### Rootクラスの取得（直接の子のみの検索）  
public static Script_SpriteStudio_Root RootGetChild(  
    　　　　　　　　　　　　　GameObject InstanceGameObject  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceGameObject: 走査を開始するGameObject  

__返値:__
- 発見されたRootクラス  
null ... 発見できなかった  

__機能解説:__  
InstanceGameObjectが持つ直接の子GameObjectを検査し、最初に発見されたScript_SpriteStudio_Rootクラスのインスタンスを返します。  
自身及び直接の子を全てチェックし、Script_SpriteStudio_Rootクラスを持つGameObjectがみつからなかった場合、本関数はnullを返します。  
また、InstanceGameObjectがScript_SpriteStudio_Rootクラスを持っていた場合、本関数は「InstanceGameObjectの持つScript_SpriteStudio_Rootクラス」を返します。  
  
※参考:  
本関数は主に、インポートしたプレハブにスクリプトを付けた場合などに、そのスクリプトからScript_SpriteStudio_Rootクラスを取得する際などに使用します。  

