本「アニメーション全体制御」機能群は下記で定義されています。  
クラス名: Script_SpriteStudio_Root  
スクリプトファイル: SpriteStudio/Script/Script_SpriteStudio_Root.cs  
  
本機能群は、原則下記の呼び出し方法になります。  
本クラスのインスタンス名.関数名(....);  
本クラスのインスタンス名.変数名  
本クラスのインスタンス名.プロパティ名  
  
--
注釈:  
本リファレンス中で、「インスタンス」（かぎ括弧なし）と書かれている場合は「クラスの実体（プログラム用語）」を指し、「「インスタンス」アニメーション」（かぎ括弧あり）と書かれている場合は「SpriteStudio5」のインスタンス機能を使用して作られたデータ群（及びそのデータをインポートしたSS5Player for Unityのデータ）を指します。  

--
## ▼アニメーション再生制御関数群
アニメーション再生のための関数群は、下記のものが提供されています。  

--
### アニメーション番号の取得  
public int IndexGetAnimation(  
    　　　　　　　　　　　　　string Name  
    　　　　　　　　　　　　　)  
  
__引数:__
- Name  : アニメーション名  

__返値:__
- アニメーション番号  
-1 ... 失敗（エラー）  

__機能解説:__  
アニメーション名からアニメーション番号を取得します。  
アニメーション名が発見できなかった場合、本関数はエラーを返します。  

--
### アニメーションの再生開始  
public bool AnimationPlay(  
    　　　　　　　　　　　　　int No,  
    　　　　　　　　　　　　　int PlayTimes,  
    　　　　　　　　　　　　　int FrameInitial,  
    　　　　　　　　　　　　　float RateSpeedTimeProgress,  
    　　　　　　　　　　　　　PlayStyle KindStylePlay,  
    　　　　　　　　　　　　　string LabelRangeStart,  
    　　　　　　　　　　　　　int FrameRangeOffsetStart,  
    　　　　　　　　　　　　　string LabelRangeEnd,  
    　　　　　　　　　　　　　int FrameRangeOffsetEnd  
    　　　　　　　　　　　　　)  
  
__引数:__
- No: アニメーション番号（省略時: -1...現状設定を変更しない）  
- PlayTimes: 再生回数（省略時: -1...現状設定を変更しない）  
- FrameInitial: 再生開始時オフセットフレーム（省略時: -1...現状設定を変更しない）  
- RateSpeedTimeProgress: 再生速度係数（省略時: 0.0f...現状設定を変更しない）  
- KindStylePlay: 再生方式（省略時: PlayStyle.NO_CHANGE...現状設定を変更しない）  
- LabelRangeStart: 再生区間先頭基準ラベル（省略時: ""...現状設定を変更しない）  
- FrameRangeOffsetStart: 再生区間先頭オフセット（省略時: int.MinValue...現状設定を変更しない）  
- LabelRangeEnd: 再生区間終端基準ラベル（省略時: ""...現状設定を変更しない）  
- FrameRangeOffsetEnd  : 再生区間終端オフセット（省略時: int.MaxValue...現状設定を変更しない）  

__返値:__
- true ... 成功 / false ... 失敗（エラー）  

__機能解説:__  
アニメーションの再生を開始します。  

再生区間は「LabelRangeStartが示すフレーム+FrameRangeOffsetStart」～「LabelRangeEndが示すフレーム+FrameRangeOffsetEnd」で、ループ時も本区間が適用されます。  
FrameStartがアニメーション中に発見できない場合、再生区間の先頭基準位置は指定アニメーションの先頭になります。  
FrameEndがアニメーション中に発見できない場合、再生区間の終端基準位置は指定アニメーションの末尾になります。  
FrameInitialは、再生区間の先頭からのオフセットフレーム数です。  

RateTimeは再生速度の係数（倍率）で、2.0fなら倍速、0.5fなら半分速になります。  
また、本値に負数を設定すると逆再生を行います。  

PlayCountは「再生回数」で、1を指定するとループしない・0を指定すると無限ループ指定となります。  
指定された再生回数を再生終了すると、再生終了時のコールバック（後述）が行われます。  

KindStyleは、(Script_SpriteStudio_PartsRoot.)PlayStyleに定義される再生方法種別で、「NORMAL」なら単方向再生・「PINGPONG」なら往復再生を行います。  
本値にPINGPONGを指定した場合、「区間を1往復したら、再生回数1回」とカウントされます。  

本関数は再生できないようなパラメータを与えられた場合（アニメーション番号が不正など）にエラーを返します。  

また、注意点として、逆再生または往復再生を指定した場合で、「エフェクト」パーツが含まれている場合、「エフェクト」パーツが使用している「エフェクト」については逆再生は行われません（当該パーツの非表示状態がエフェクトの正方向再生のトリガになるだけの挙動となります）。  

--
### アニメーションの再生停止  
public void AnimationStop()  
  
__引数:__  
  
__返値:__  
  
__機能解説:__  
現在再生しているアニメーションを停止します。  

--
### アニメーションの再生一時停止状態の設定  
public bool AnimationPause(  
    　　　　　　　　　　　　　bool FlagSwitch  
    　　　　　　　　　　　　　)  
  
__引数:__
- FlagSwitch : true...一時停止 / false...一時停止解除  
  
__返値:__
- true...成功 / false...失敗（エラー）  
  
__機能解説:__  
現在再生しているアニメーションの一時停止状態を設定します。  
※後の機能変更のため本関数は処理成否の返値を持っていますが、現状falseを返すことはありません。  

--
### アニメーションが再生中かのチェック  
public bool AnimationCheckPlay()  
  
__引数:__  
  
__返値:__
- true...再生中 / false...再生していない  

__機能解説:__  
現在、アニメーションを再生中かをチェックします。  

--
### アニメーションが一時停止中かのチェック  
public bool AnimationCheckPause()  
  
__引数:__  
  
__返値:__
- true...一時停止中 / false...一時停止していない  

__機能解説:__  
現在、アニメーションが一時停止中かをチェックします。  
アニメーションが再生中でない場合、本関数は必ずfalseを返します。  

--
## ▼アニメーション再生コールバック機能群
アニメーション再生時に発生するコールバック機能群は、下記のものが提供されています。  
いずれも、（関数ではなく）プロパティでコールバック処理関数を設定します。  

--
### アニメーションの再生終了時コールバック  
（プロパティ）  
internal Library_SpriteStudio.FunctionCallBackPlayEnd FunctionPlayEnd  
  
__機能解説:__  
アニメーションが再生終了した際に呼び出されるコールバック関数を設定するためのプロパティです。  
本メンバに直接関数（の参照）を代入することでコールバックが機能します（nullを設定すると、コールバックを行いません）。  
  
本コールバックは、「MonoBehaviour.LateUpdate」のタイミングで呼び出されます。  
LateUpdate内での厳密な処理順序は下記の様になります。  
1. 描画  
2. ユーザーデータの検知コールバック処理  
3. 本コールバック処理  
そのため、本メンバに定義されたコールバック処理関数では、「その次のフレームで処理すべき情報を設定する」程度に留め、あまり複雑な処理は行わないことを推奨いたします。  
  
__デリゲート型:__  
public delegate bool FunctionCallBackPlayEnd(  
    　　　　　　　　　　　　　Script_SpriteStudio_Root InstanceRoot,  
    　　　　　　　　　　　　　GameObject ObjectControl  
    　　　　　　　　　　　　　);  
  
__デリゲート関数引数:__
- InstanceRoot: 再生終了したアニメーションを制御しているRootクラス  
- ObjectControl: 再生終了したアニメーションの制御用オブジェクト（解説要参照）  
  
__デリゲート関数返値:__
- true...アニメーションをシーンに残存させる / false...アニメーションをシーンから消去する  
  
__デリゲート関数機能解説:__  
アニメーションが終了した際にコールバックされる関数型です（FunctionPlayEndに代入することができる関数は、本デリゲート型と同じ引数と返値である必要があります）。  
  
ObjectControlに渡ってくるGameObjectは、「どのPrefabを使用したか」で変わってきますので注意してください。  
- 制御用プレハブ（～_Control）をシーンに設置ないしInstantiateした場合: 制御用プレハブのインスタンスのGameObject  
- 制御用プレハブを使用せずに（インポート時に「Prefab」フォルダ内に格納されているプレハブを独自のGameObjectなどの下に付ける等で）シーンに設置ないしInstantiateした場合: null
  
※正確には、「Script_SpriteStudio_Root.csを持つプレハブが、Script_SpriteStudio_ControlPrefabを通してシーン上に設置もしくはInstantiateされたのか否か」で変わります。  
  
また、本関数がfalseを返した場合に削除されるGameObjectの基点も、「ObjectControl != null」の場合はObjectControl・「ObjectControl == null」の場合はInstanceRoot.gameObjectになります。  

--
### アニメーションデータ中のユーザーデータコールバック  
（プロパティ）  
internal Library_SpriteStudio.FunctionCallBackUserData FunctionUserData  
  
__機能解説:__  
アニメーションがユーザーデータを持つフレームを再生した際に呼び出されるコールバック関数を設定するためのプロパティです。  
本メンバに直接関数（の参照）を代入することでコールバックが機能します。  
本値にnullを設定すると、コールバックを行いません。  
  
アニメーション再生中にフレームスキップが起こった場合、パーツ毎でフレームスキップ区間のユーザーデータを再生フレーム順に発行します。  
また、フレームスキップ区間で複数のパーツからコールバックがある場合、下記の優先度でコールバックが発生します。  
1. パーツIDの若い順にコールバックが発生  
2. 同一パーツ内での再生フレーム順にコールバックが発生  

注意すべき点として、パーツIDの方が優先度が高いため、フレームスキップ区間やユーザーデータの配置によっては必ずしもフレーム順でコールバックが発生しない点です。  
そのため、特段の理由がない場合においては、SpriteStudio上のデータにおいてユーザーデータはできるだけ、特定のパーツに設置することを推奨いたします（これは、アニメーション再生時のCPU負荷の低減にも効果があります）。  
  
本コールバックは、「MonoBehaviour.LateUpdate」のタイミングで呼び出されます。  
LateUpdate内での厳密な処理順序は下記の様になります。  
1. 描画  
2. 本コールバック処理  
3. アニメーション再生終了時コールバック処理  

そのため、本メンバに定義されたコールバック処理関数では、「その次のフレームで処理すべき情報を設定する」程度に留め、あまり複雑な処理は行わないことを推奨いたします。  
  
__デリゲート型:__  
public delegate void FunctionCallBackUserData(  
    　　　　　　　　　　　　　Script_SpriteStudio_Root InstanceRoot,  
    　　　　　　　　　　　　　string PartsName,  
    　　　　　　　　　　　　　int PartsID,  
    　　　　　　　　　　　　　int AnimationNo,  
    　　　　　　　　　　　　　int FrameNoDecode,  
    　　　　　　　　　　　　　int FrameNoKeyData,  
    　　　　　　　　　　　　　Library_SpriteStudio.Data.AttributeUserData Data,  
    　　　　　　　　　　　　　bool FlagWayBack  
    　　　　　　　　　　　　　);
  
__デリゲート関数引数:__
- InstanceRoot: コールバックを発生したアニメーションを制御しているRootクラス  
- PartsName: コールバックを発生したパーツ名  
- PartsID: コールバックを発生したパーツID  
- AnimationNo: 再生中のアニメーション番号  
- FrameNoDecode: デコードされた時の再生フレーム番号  
- FrameNoKeyData: ユーザーデータが設置されているフレーム番号  
- Data: 検知されたユーザーデータの内容  
- FlagWayBack: true...往復（ピンポン）再生時の帰り道 / false...通常再生もしくは往復（ピンポン）再生時の行き道  

__デリゲート関数返値:__  
  
__デリゲート関数機能解説:__  
アニメーション再生中にユーザーデータを検知した際にコールバックされる関数型です（FunctionUserDataに代入することができる関数は、本デリゲート型と同じ引数と返値である必要があります）。  

本関数はアニメーションの再生内容更新中に呼ばれるため、**関数内の処理で、本コールバックを発行したアニメーションオブジェクトの再生状態を変更する処理（例えばAnimationPlayやAnimationStop等の関数を使用したり・Transformを操作することなど）を行わないでください。**
  
Dataは、（静的アニメーションデータ内の情報が直接渡されますので）内容を書き換えないように注意してください。  
  
Dataが内包しているユーザーデータについては、Dataの下記のプロパティで各値が格納されているかどうかを知ることができます。  
- Data.IsNumber : 整数データを所有しているか？
- Data.IsRectangle : 領域データを所有しているか？
- Data.IsCoordinate : 頂点データを所有しているか？
- Data.IsText : テキストデータを所有しているか？

上記の各プロパティ値が「true」である場合に、下記の各値を取得できます。  
- uint型: Data.Number
- Rect型: Data.Rectangle
- Vector2型: Data.Coordinate.Point
- string型: Data.Text

FlagWayBackは往復（ピンポン）再生時の行き帰りを判定するための情報ですが、逆再生などが絡んだ場合に、下記の規則で変化します（往復再生時以外では本値は常にfalseになります）。  
- 正方向再生時: フレーム進行方向が+方向である時にfalse / -方向である場合にtrue
- 逆方向再生時: フレーム進行方向が-方向である時にfalse / +方向である場合にtrue

--
## ▼パーツID管理関数群  
Rootクラスが管理している個別のアニメーションパーツを指定するための「パーツID」を取得するための関数群は、下記のものが提供されています。  

--
### パーツIDの取得  
public int IDGetParts(  
    　　　　　　　　　　　　　string Name  
    　　　　　　　　　　　　　)

__引数:__
- Name: パーツ名  

__返値:__
- パーツID  
-1 ... 失敗（エラー）  
  
__機能解説:__  
パーツの名称からパーツIDを取得します。  
  
IDPartsはRootパーツが管理している個別のパーツを特定するためのインデックスで、正常時0以上の値をとります。  
0はSpriteStudio5上での、当該アニメーションの「Root」を意味します。  
  
この関数で得られた各パーツIDは、同一のプレハブのデータを再生している限り固定の値になります。  

--
## ▼表示状態制御関数群
アニメーションの表示状態制御のための関数群は、下記のものが提供されています。  

--
### 表示状態の設定  
public bool HideSetForce(  
    　　　　　　　　　　　　　int IDParts,  
    　　　　　　　　　　　　　bool FlagSwitch,  
    　　　　　　　　　　　　　bool FlagSetChildren,  
    　　　　　　　　　　　　　)  
  
__引数:__
- IDParts: 指定するパーツID  
- FlagSwitch: true...強制非表示 / false...表示（アニメーションデータに従う）  
- FlagSetChildren: true...子パーツにも適用 / false...自身にのみ適用（省略時: false）  

__返値:__
- true...成功 / false...失敗（エラー）  
  
__機能解説:__  
パーツの表示状態を設定します。  
  
IDPartsはパーツを特定するためのインデックスで、IDGetParts関数を使用して取得してください。  
IDPartsに0を指定した場合、アニメーション全体（呼び出している「インスタンス」アニメーションも含みます）の表示状態を設定します（その場合、FlagSetChildrenは無視されます）。  
  
本関数で非表示状態にしても「表示されない」だけで、「アニメーションの更新」は行われますので、その点はご注意ください。  
  
FlagSetChildをtrueにすると、表示状態を（指定したパーツの）子パーツ全てに設定します。  

--
### 表示不透明度変更（__使用非推奨__）  
（プロパティ）  
internal float RateOpacity  
  
__機能解説:__  
Rootパーツ以下の各パーツの不透明度を制御します（0.0f:完全透明～1.0f:完全不透明）。  
__ただし、本プロパティは、使用を非推奨とします（使用した場合のサポートも原則お断りさせて頂きます）。__  

本値を操作すると、Rootパーツ以下の全ての各パーツに独立して、不透明度が効果します（つまり、パーツの継ぎ目などが透けて多重半透明描画になってしまいますので、アニメーション全体の半透明化と異なります）。  
原則本値については、「インスタンス」アニメーションの不透明度を制御するために設けられている内部機能ですので、正規提供機能とは異なることなることを、予めご理解下さいますようお願い致します。  
※本来アニメーションそのものを、表示状態そのままで半透明化を行うためには、一度（Unity Proの機能で）テクスチャレンダリングを行ってから、そのテクスチャをUnityの機能で表示してやる必要があります。  
  
本機能のスクリプトからの使用については、主に下記の条件を全て満たした場合に、ほぼ正常動作が可能だと思われます。  
- アニメーションが複数パーツが重なる形で作成されていない。
- アニメーションが「インスタンス」アニメーションを保持していない。
- アニメーションが「インスタンス」アニメーションとして呼び出されたものでない。

また、その他についても、諸条件が生じる可能性もありますが、それらについても、本プロパティの使用については「使用者側の自己責任」とさせていただきます。  
（ただ、スクリプトからの半透明制御のご質問が少なくないこともあり、紹介はさせていただきます）

--
## ▼「インスタンス」制御関数・変数群
「インスタンス」パーツが持っている「インスタンス」オブジェクトをスクリプト上から制御するための関数群は、下記のものが提供されています。  

--
### 「インスタンス」パーツが持つ「インスタンス」オブジェクトの変更  
public bool InstanceChange(  
    　　　　　　　　　　　　　int IDParts,  
    　　　　　　　　　　　　　GameObject PrefabNew,  
    　　　　　　　　　　　　　string NameAnimation  
    　　　　　　　　　　　　　)  
    
__引数:__
- IDParts: 「インスタンス」パーツのパーツID  
- PrefabNew: 新しく設定する「インスタンス」オブジェクトのPrefab  
- NameAnimation: 新しく設定する「インスタンス」オブジェクトのアニメーション名  

__返値:__
- true...成功 / false...失敗（エラー）  

__機能解説:__  
指定したパーツが持つ「インスタンス」オブジェクトを変更します。  
IDPartsはパーツを特定するためのインデックスで、IDGetParts関数を使用して取得してください。  
  
また、PrefabNewにnullを与えると、「インスタンス」オブジェクトの変更は行わず、使用アニメーションのみを差し替えます。  
  
この関数で「インスタンス」オブジェクトや使用アニメーションを正常に入れ替えるためには、下記の条件を最低限満たす必要があります。  
- IDPartsで与えるパーツは、正しく「インスタンス」パーツであること。  
- PrefabNewで指定される「インスタンス」オブジェクトや使用アニメーションは、指定した「インスタンス」パーツが持つ再生指定を満たすものでなくてはならない。  
  
※Ver.1.3.xまでは、上記条件に「アニメーション再生が停止中であること（再生中や一時停止中ではなく、AnimationStopで停止されている状態であること）」が存在しましたが、Ver.1.4.x以降ではその制限は撤廃されております。  

--
## ▼マテリアルテーブル制御関数・変数群
マテリアルテーブルは、本クラスのインスタンスが持っている「描画に使用される可能性のあるマテリアルの配列」のことで、インスペクタ上では「Based-Material Table」と記載されています。  
マテリアルテーブルについては、その格納規則が決まっているのと、ドローコール最適化機能とも密接な関係にあるため、取り扱う際には「Library_SpriteStudio」のリファレンスを一度通読くださいますようお願い致します（特に同リファレンスで「付記」とついている項目記述は重要です）。  
  
マテリアルテーブル制御のための関数・変数群は、下記のものが提供されています。  

--
### マテリアルテーブルの実体の取得・設定  
（変数）  
public Material[] TableMaterial  
  
__機能解説:__  
アニメーションで使用しているマテリアルテーブル（の参照）です。  
本値を代入・取得することで、マテリアルテーブルを入れ替えたりすることが可能です。  
  
※Ver.1.4.3以降では、マテリアルテーブルの変更時には「TableMaterialChange」関数を使用することを推奨しています（本値のみの変更ではアニメーション中で使用している「インスタンス」「エフェクト」などに対してテーブルの変更を影響させることができません）。
  
本マテリアルテーブルと称される「マテリアルの参照の配列」自体は、本クラスのインスタンス毎で持っていますので、本配列の内容（マテリアルの参照値）を書き換えたりしても影響は「単一のインスタンス」の範囲となりますが、本配列に定義されている参照の実体（マテリアルそのもの）を操作してしまうと、対象がProjectなどに格納されていたり・複数のインスタンスで共有されている場合複数のインスタンスに影響が及びますので注意してください。
また、マテリアルテーブルには格納規則やドローコール最適化機能などとの関連が存在しますので、操作する際には注意が必要です。  
マテリアルテーブルの各種規則や扱い方についてはLibrary_SpriteStudio.Utility.TableMaterialのリファレンスの内容を参照・ご理解の上行うようにしてください。  

--
### 個別マテリアルの取得  
public Material MaterialGet(  
    　　　　　　　　　　　　　int IndexCellMap,  
    　　　　　　　　　　　　　Library_SpriteStudio.KindColorOperation Operation  
    　　　　　　　　　　　　　)  
  
__引数:__
- IndexCellMap: 格納テクスチャ番号（セルマップ番号）  
- Operation: ターゲットへの合成方法  

__返値:__
- マテリアル（の参照）  
null ... 失敗（エラー）  

__機能解説:__  
TableMaterialに格納されている、指定したテクスチャ格納番号（0が先頭でセルマップの管理インデックスと同一）の指定ターゲット合成方法用のマテリアルを取得します。  

--
### マテリアルテーブルの複製  
public Material[] TableMaterialCopy()  
  
__引数:__  
  
__返値:__
TableMaterialの複製（の参照）  
null ... 失敗（エラー）  

__機能解説:__  
TableMaterialの複製を新規に作成します。  
TableMaterialそのものではないため、「TableMaterialに格納されているマテリアル群」と「本関数の返値に格納されているマテリアル群」は別々のインスタンスになります。  

--
### マテリアルテーブルに格納可能なテクスチャ数の取得  
public int CountGetTextureTableMaterial()  
  
__引数:__

__返値:__
- TabelMaterialに格納可能なテクスチャ数  
-1 ... 失敗（エラー）  

__機能解説:__  
現在設定されているTableMaterialに格納可能なテクスチャ数を取得します。  

--
### テクスチャの直接変更  
public bool TextureChangeTableMaterial(  
    　　　　　　　　　　　　　int Index,  
    　　　　　　　　　　　　　Texture2D DataTexture  
    　　　　　　　　　　　　　)  
  
__引数:__
- Index: テクスチャ格納番号  
- DataTexture: テクスチャ（の参照）  

__返値:__
- true...成功 / false...失敗（エラー）  

__機能解説:__  
TableTextureに内包されるIndex番目のテクスチャをDataTextureに差し替えます。  
Indexは「0 ～ (CountGetTextureTableMaterial() - 1)」の間である必要があり、その範囲外の値を与えると本関数はエラーを返します。  
  
本関数は、Projectに含まれるマテリアルの元データを書き換えたり、同じマテリアルを使用している他のアニメーションに影響を与えたりしないよう、TableMaterialの該当する箇所のマテリアル（各ターゲット合成方法用の合計4つ）を新規に作成（new）し・TableMaterialの内容を変更します。  
  
そのため、複数の本クラスのインスタンスに同じテクスチャを差替指定を行っても「同じ内容の別のマテリアル」が適用されてしまうため、「ドローコール最適化の阻害」が起こる可能性があります。  
その対策については、Libray_SpriteStudio.Utility.TableMaterialの解説の「付記: ドローコール最適化の阻害について」などをご参照ください。  

--
### マテリアルテーブルの変更  
public bool TableMaterialChange(  
    　　　　　　　　　　　　　Material[] TableMaterialChange,  
    　　　　　　　　　　　　　bool FlagChangeInstance = false,  
    　　　　　　　　　　　　　Material[] TableMaterialChangeInstance = null,  
    　　　　　　　　　　　　　bool FlagChangeEffect = false,  
    　　　　　　　　　　　　　Material[] TableMaterialChangeEffect = null  
    　　　　　　　　　　　　　)  
  
__引数:__
- TableMaterialChange: 適用するマテリアルテーブル  
- FlagChangeInstance : 「インスタンス」アニメーションに変更を行うか（true: 行う/false: 行わない）  
- TableMaterialChangeInstance : 「インスタンス」アニメーションに適用するマテリアルテーブル  
- FlagChangeEffect : 「エフェクト」アニメーションに変更を行うか（true: 行う/false: 行わない）  
- TableMaterialChangeEffect : 「エフェクト」アニメーションに適用するマテリアルテーブル  

__返値:__
- true...成功 / false...失敗（エラー）  

__機能解説:__  
現状使用しているマテリアルテーブルを、新しくTableMaterialChangeに変更します。  
TableMaterialChangeにnullを設定すると、マテリアルテーブルの変更を行いません。  
FlagChangeInstanceにtrueを指定すると、アニメーションが持っている全ての「インスタンス」アニメーションに対してTableMaterialChangeInstanceを設定します（「インスタンス」が持つ「インスタンス」以下の階層にも設定します）。  
FlagChangeEffectにtrueを指定すると、アニメーションが持っている全ての「インスタンス」アニメーションに対してTableMaterialChangeEffectを設定します（「インスタンス」が持つ「エフェクト」以下の階層にも設定します）。  
※TableMaterialChangeEffectは、TableMaterialChange/TableMaterialChangeInstanceと異なり、エフェクト機能専用のマテリアルテーブルの形式となりますのでご注意ください。  
  
本関数は、Ver.1.4.3以降で使用可能です。  

--
## ▼セルマップ・セル操作関数群  
Rootクラスが管理しているセルマップの基本情報を取得したり、実行時にアニメーションが参照しているセルマップやセルの情報を差し替えたりする（動的セル変更・動的セルマップテーブル変更）ための関数群は、下記のものが提供されています。  

--
### セルマップ数の取得  
public int CountGetCellMap(  
    　　　　　　　　　　　　　bool FlagConsideringChanged=false  
    　　　　　　　　　　　　　)  

__引数:__
- FlagConsideringChanged: セルマップテーブル変更を考慮するか？（true: 考慮する/false: 考慮しない）  

__返値:__
- アニメーションが使用しているセルマップ数  
-1 ... 失敗（エラー）  
  
__機能解説:__  
現在のアニメーションが参照しているセルマップ数を取得します。  
  
FlagConsideringChangedにfalseを設定すると、必ずアニメーションの初期状態（インポート状態で設定されているセルマップ情報）に設定されているセルマップ数を返します（Script_SpriteStudio_Root.DataCellMap.CountGetCellMapと等価です）。  
一方trueを設定すると、CellMapChange関数を使用して「動的セルマップテーブル変更」が行われている場合には変更されているセルマップテーブルのセルマップ数を返し・変更されていない場合にはfalseと同じ動作をします。  
  
本関数は、Ver.1.4.3以降で使用可能です。  

--
### セルマップのインデックス取得  
public int IndexGetCellMap(  
    　　　　　　　　　　　　　string Name  
    　　　　　　　　　　　　　)  

__引数:__
- Name: インデックスを取得するセルマップの名前  

__返値:__
- セルマップのインデックス  
-1 ... 失敗（エラー）  
  
__機能解説:__  
現在のアニメーションが参照しているセルマップの中から、インデックスで指定されたセルマップが持っているセル数を取得します。  
  
Script_SpriteStudio_Root.DataCellMap.IndexGetCellMapと等価です。  
注意点として、CellMapChange関数を使用して「動的セルマップテーブル変更」を行っている場合に、その変更されているもの検索対象ではないということがあります。  
これは、動的セルマップテーブルのセルマップは、原則的に名称を持っていないために、名称による特定が行えないためです。  
  
本関数は、Ver.1.4.3以降で使用可能です。  

--
### セルマップが持つセル数の取得  
public int CountGetCell(  
    　　　　　　　　　　　　　int IndexCellMap,  
    　　　　　　　　　　　　　bool FlagConsideringChanged=false  
    　　　　　　　　　　　　　)  

__引数:__
- IndexCellMap: セルマップのインデックス  
- FlagConsideringChanged: セルマップテーブル変更を考慮するか？（true: 考慮する/false: 考慮しない）  

__返値:__
- セルマップが持つセル数  
-1 ... 失敗（エラー）  
  
__機能解説:__  
現在のアニメーションが参照しているセルマップの中から、インデックスで指定されたセルマップが持つセル数を取得します。  
  
FlagConsideringChangedにfalseを設定すると、必ずアニメーションの初期状態（インポート状態で設定されているセルマップ情報）に設定されているセルマップの持つセル数を返します。  
一方trueを設定すると、CellMapChange関数を使用して「動的セルマップテーブル変更」が行われている場合には変更されているセルマップテーブルのセルマップが持つセル数を返し・変更されていない場合にはfalseと同じ動作をします。  
  
本関数は、Ver.1.4.3以降で使用可能です。  
 
--
### セルのインデックスの取得  
public int IndexGetCell(  
    　　　　　　　　　　　　　int IndexCellMap,  
    　　　　　　　　　　　　　string NameCell,  
    　　　　　　　　　　　　　bool FlagConsideringChanged=false  
    　　　　　　　　　　　　　)  

__引数:__
- IndexCellMap: セルマップのインデックス  
- NameCell: セルの名称  
- FlagConsideringChanged: セルマップテーブル変更を考慮するか？（true: 考慮する/false: 考慮しない）  

__返値:__
- セルマップ中のセルのインデックス  
-1 ... 失敗（エラー）  
  
__機能解説:__  
現在のアニメーションが参照しているセルマップの中から、インデックスで指定されたセルマップが持つセルの中からNameCellの名前のセルのインデックスを取得します。  
  
FlagConsideringChangedにfalseを設定すると、必ずアニメーションの初期状態（インポート状態で設定されているセルマップ情報）に設定されているセルマップの持つセルを検索します。  
一方trueを設定すると、CellMapChange関数を使用して「動的セルマップテーブル変更」が行われている場合には変更されているセルマップテーブルのセルマップが持つセルを検索し・変更されていない場合にはfalseと同じ動作をします。  
動的セルマップテーブルを検索した際の注意点として、動的セルマップテーブルに定義されるセルの名前が設定されていない（nullもしくは空文字）場合には、検索対象から除外されます（検索に引っかかりません）。  
  
本関数は、Ver.1.4.3以降で使用可能です。  
 
--
### パーツの参照セルの変更（動的セル変更機能）  
public bool CellChange(  
    　　　　　　　　　　　　　int IDParts,  
    　　　　　　　　　　　　　int IndexCellMap,  
    　　　　　　　　　　　　　int IndexCell,  
    　　　　　　　　　　　　　bool FlagIgnoreAttributeCell=false  
    　　　　　　　　　　　　　)  

__引数:__
- IDParts: 指定するパーツID  
- IndexCellMap: セルマップのインデックス  
- IndexCell: セルのインデックス  
- FlagIgnoreAttributeCell: アニメーションのセル参照変更を無視するか？（true: 無視する/false: 無視しない）  

__返値:__
- true...成功 / false...失敗（エラー）  
  
__機能解説:__  
現在のアニメーションの指定パーツで使用しているセルを変更します。  
  
IDPartsはパーツを特定するためのインデックスで、IDGetParts関数を使用して取得してください。  
FlagIgnoreAttributeCellにtrueを設定すると、当該パーツのアニメーションデータ中で出現した「参照セル」を無視します。  
一方falseに設定すると、当該パーツでセルを変更した後、アニメーションデータに「参照セル」のデータが出現するとアニメーションデータで指定されたセルに再変更します。  
IndexCellMapとIndexCellは「動的セルマップテーブル変更」機能を併用している場合、変更後のセルマップテーブルが対象になります。  
  
この関数で指定したパーツのセルを正常に入れ替えるためには、下記の条件を最低限満たす必要があります。  
- SS5Player for UnityがVer.1.4.3以降であること。  
- データのインポート時に「Calcurate In Advance」のオプションがチェックされていないこと（このオプションが設定されていると、インポート時にセルのUV情報等が確定されてしまうため、本関数での差し替えが不可能になります）。  
- IDPartsで与えるパーツは、正しく「通常」パーツ（スプライトパーツ）であること。  
- IndexCellMap/IndexCellで指定されるセルマップとセルが有効なものであること。  
- 本関数の実行タイミングで、指定するアニメーションが正常に初期化された状態であること（スクリプトやGameObjectの実行順序で、本関数の実行がScript_SpriteStudio_Rootを持つGameObjectのStart関数の実行後でない場合、本関数は正常に動作しません。特にinstantiate直後などのタイミングはご注意ください）。  
  
--
### セルマップテーブルの変更（動的セルマップテーブル変更機能）  
public bool CellMapChange(  
    　　Library_SpriteStudio.Control.CellChange[][] InstanceTableCellChange,  
    　　bool FlagChangeInstance = false,  
    　　Library_SpriteStudio.Control.CellChange[][] InstanceTableCellChangeInstance = null,  
    　　bool FlagChangeEffect = false,  
    　　Library_SpriteStudio.Control.CellChange[][] InstanceTableCellChangeEffect = null  
    　　)  

__引数:__
- InstanceTableCellChange: セルマップテーブル  
- FlagChangeInstance : 「インスタンス」のセルマップテーブルを変更するか？（true:変更する/false:変更しない）  
- InstanceTableCellChangeInstance : 「インスタンス」用セルマップテーブル  
- FlagChangeEffect : 「エフェクト」のセルマップテーブルを変更するか？（true:変更する/false:変更しない）  
- InstanceTableCellChangeEffect : 「エフェクト」用セルマップテーブル  

__返値:__
- true...成功 / false...失敗（エラー）  
  
__機能解説:__  
現在のアニメーションの指定パーツで使用しているセルマップを変更します。  
  
動的セル変更（CellChange）と異なるのは、パーツ単位（アニメーションの一部）ではなく、「そのアニメーションが使用しているセルマップを全て入れ替える」という点です。  
  
InstanceTableCellChange/InstanceTableCellChangeInstance/InstanceTableCellChangeEffectは[セルマップ数][各セルマップのセル数]のジャグ配列で、アニメーションが使用しているセル分の情報を不足なく内包（最低限、Script_SpriteStudio_Root.DataCellMapが持つセルマップ数・各セルマップのセル数分の情報を保持）している必要があります。  
様々な用途の点から、インスタンスとエフェクト用に別個設定ができるようになっていますが、下位のそれらのデータを一斉に入れ替える場合、これらの値は同じ値（同じ配列への参照）で構いません。  
これらの値にnullを与えると、アニメーションに元々設定されていたセルマップ（Script_SpriteStudio_Root.DataCellMap）の情報を使用する設定に戻ります。  
  
Library_SpriteStudio.Control.CellChangeの内容はそれぞれ下記の意味を持ちます。  
- IndexTexture : 参照するマテリアルテーブル中のテクスチャ番号。  
- DataCellMap : セルマップ情報への参照。動的に生成する場合セルマップ名は定義する必要はありません。  
- DataCell : セル情報への参照。動的に生成する場合でセル名での検索を行わない場合、セル名は定義する必要はありません。  

基本的に、マテリアルテーブル上のIndexTextureの番号のテクスチャ上の、DataCellで指定される領域がパーツとして使用されます（DataCellの内包するRectangle・Pivotの情報の単位は「ピクセル」です）。  
DataCellMapの情報は、IndexTextureで示されているテクスチャがどのような外形（テクスチャサイズ）をしているのか？が必要情報となります。DataCellMap.ListCellと.Nameについては、現在無視されます（値は双方nullのままで構いません）。  
また、このテーブルの構築次第では、他のセルマップの持つセル情報群を適用したり・異なるSSPJに含まれているテクスチャなどをランタイムで利用できるようになります。  
ただし、その場合、マテリアルテーブルの変更も併用する必要がある他、ドローコールの増大やドローコールの最適化の阻害・別途に追加で使用するテクスチャなどのリソースの別途管理なども必要になります点については、ご留意ください。  
また、このセルマップテーブルは、動作中に書き変えることも可能ですが、その時に変更する情報の先がScriptableObject（例えば最初にアニメーションデータに設定してあったScript_SpriteStudio_Root.DataCellMap中に含まれるセルマップやセルデータ群など）であった場合、Unityのプロジェクト内のデータを直接書き変えてしまうので、ご注意ください。  
  
この関数で指定したセルマップテーブルが正常に反映されるためには、下記の条件を最低限満たす必要があります。  
- SS5Player for UnityがVer.1.4.3以降であること。  
- データのインポート時に「Calcurate In Advance」のオプションがチェックされていないこと（このオプションが設定されていると、インポート時にセルのUV情報等が確定されてしまうため、本関数での差し替えが不可能になります）。  
- 与えられているセルマップテーブルが、最初に設定されているセルマップデータ分の情報を確実に内包していること。  
- 与えられているセルマップテーブル内のセルで指定されている、使用テクスチャがマテリアルテーブルに正しく設定されていること。  
  
--
## ▼動的オーバーレイ色制御関数群
動的オーバーレイ色とは、OPTPiX SpriteStudio(5)の「カラーブレンド」をスクリプト側から乗っ取り・動的にオーバーレイ色を変更することができる機能です。  
ただし、本機能には下記の制限がついています。  
- 原則、本機能でオーバーレイ色を指定している間、アニメーション側のカラーブレンドアトリビュートでのオーバーレイ色制御は無視されます（排他関係です）。  
- 本機能ではSpriteStudio5のカラーブレンド時に指定できる色成分の内「R」「G」「B」「%」しか制御することができません（「A」については、常に255と同じ状態に固定されます）。  
  
動的オーバーレイ色制御のための関数群は、下記のものが提供されています。  

--
### 動的オーバーレイ色設定バッファの取得  
public Library_SpriteStudio.Control.ColorBlendOverwrite DataGetColorBlendOverwrite()
  
__引数:__  
  
__返値:__
- 動的オーバーレイ色設定バッファ（の参照）  
null ... 失敗（エラー）  

__機能解説:__  
動的オーバーレイ色を操作するための設定バッファを取得します。  
実際のオーバーレイ色の操作は、本関数で取得したバッファのクラス機能を使うことで行います。  
本関数呼出時に設定バッファが存在していない（初回呼出時か一度DataReleaseColorBlendOverwrite関数を実行した後）場合に、本関数の内部処理で設定バッファが作成（new）されます。  
その後は何度呼び出しても（DataReleaseColorBlendOverwrite関数を実行しない限り）設定バッファが別に新規作成されることはありません。  
ただし、原則として設定バッファへの参照の取得は（実行時のコスト面から考えても）本関数を毎回呼び出す必要はなく、1つの本クラスのインスタンスにつき使用開始時の1回のみで、設定バッファへの参照を保存しておいてアクセスする方が効率的です。  

--
### 動的オーバーレイ色設定バッファの廃棄  
public void DataReleaseColorBlendOverwrite()  
  
__引数:__  
  
__返値:__  
  
__機能解説:__  
現在存在している動的オーバーレイ色の設定バッファを廃棄します。  
本関数を実行した後は、動的オーバーレイを使用しないことが確定するため（再度DataGetColorBlendOverwrite関数を実行するまで）、オーバーレイ色の動作はアニメーションデータの内容に即します。  
本関数を実行後は、本関数実行前にDataGetColorBlendOverwrite関数で取得していた、動的オーバーレイ色の設定バッファへの参照は無効になります（使用するとメモリ例外や意図しないバグの原因になります）ので、ご注意ください。  
※本関数実行後は、設定バッファの参照を保管していた場合、その保管変数をnullにすることを推奨いたします。
  
オーバーレイ色を操作しなくなった場合、必ずしも本関数を使用する必要はありません（後述の「Library_SpriteStudio.Control.ColorBlendOverwrite」クラスの提供機能で「動的オーバーレイ色を無効」の設定にしても同様の効果を得ることができます）。  
ただし、本関数を実行して操作バッファを解放することで、メモリとCPUの処理を少し減らすことができます。  
  
現実的に本関数を使うか使わないかの「使い分け」については、
- （実際にオーバーレイ色操作をしている合計時間ではなく）頻繁に操作を行う場合、本関数を使用しないで「動的オーバーレイ色を無効」の設定を行うようにする。  
- （実際にオーバーレイ色操作をしている合計時間ではなく）色換をそんなに行わない（例えばアニメーションが消えるときなどだけに使用する）ような場合、本関数を使用する。

という方法を推奨の一例として提示いたします。  
※頻繁にオーバーレイ色操作を行うScript_SpriteStudio_PartsRootクラスのインスタンスで、DataGetColorBlendOverwriteと本関数を繰り返し使用した場合、都度操作バッファがnewされるため、メモリの断片化やガベージコレクトなどの面でデメリットを負う可能性が高いと思われることからの推奨的使い分けの一案です。  

--
## ▼動的オーバーレイ色設定バッファ提供機能群  
動的オーバーレイ色の実際の設定は、DataGetColorBlendOverwrite関数で取得した「Library_SpriteStudio.Control.ColorBlendOverwrite」クラスの機能を使用して行います。  
  
本クラスのアクセスは、（冒頭にあるScript_SpriteStudio_PartsRootへのアクセス方法ではなく）下記の方法になります。  
取得した動的オーバーレイ用バッファのインスタンス.関数名(....);  

--
### オーバーレイ色の設定（均一色指定型）  
public void SetOverall(  
    　　　　　　　　　　　　　Library_SpriteStudio.KindColorOperation KindOperation,  
    　　　　　　　　　　　　　ref Color DataColor  
    　　　　　　　　　　　　　)  
  
__引数:__
- KindOperation: 適用する動的オーバーレイ色の合成方法  
- DataColor: 適用する動的オーバーレイ色  

__返値:__  
  
__機能解説:__  
適用する動的オーバーレイ色を「単一色」で設定します。  
本関数で設定したオーバーレイ色は、アニメーションの全スプライトパーツ毎に統一して適用されます。  
SpriteStudio5で「カラーブレンド」アトリビュートを「単色」で設定した場合と同じ効果を得るための機能関数です。  
DataColorの各成分は  
- DataColor.r: 「カラーブレンド」アトリビュート指定色の「R」値  
- DataColor.g: 「カラーブレンド」アトリビュート指定色の「G」値  
- DataColor.b: 「カラーブレンド」アトリビュート指定色の「B」値  
- DataColor.a: 「カラーブレンド」アトリビュート指定色の「％」値

となります。  
各値は、SpriteStudio5上では「0～255」の範囲整数で設定する値を、「0.0f～1.0f」の値に変換した値を設定するようにしてください。  
また、(SpriteStudio5の「カラーブレンド」アトリビュートの指定の)「A」値は適用することはできず、必ず1.0f（255）の値を設定した時と同じ動作をします。  
  
KindOperationに「Library_SpriteStudio.KindColorOperation.NON」を設定すると、動的オーバーレイ色の設定適用を一時的にやめて、アニメーションデータのカラーブレンドのデータを使用します。  
それ以外の合成方法を指定した場合、アニメーションデータのカラーブレンドのデータは使用されず、本設定バッファを通して行った設定を使用します。  
（アニメーションデータのカラーブレンドと本クラスでの動的設定機能は、排他関係にあります）  

--
### オーバーレイ色の設定（各4頂点指定型）  
public void SetVertex(  
    　　　　　　　　　　　　　Library_SpriteStudio.KindColorOperation KindOperation,  
    　　　　　　　　　　　　　ref Color DataColorLU,  
    　　　　　　　　　　　　　ref Color DataColorRU,  
    　　　　　　　　　　　　　ref Color DataColorRD,  
    　　　　　　　　　　　　　ref Color DataColorLD  
    　　　　　　　　　　　　　)  
  
__引数:__
- KindOperation: 適用する動的オーバーレイ色の合成方法  
- DataColorLU: 適用する動的オーバーレイ色（左上頂点用）  
- DataColorRU: 適用する動的オーバーレイ色（右上頂点用）  
- DataColorRD: 適用する動的オーバーレイ色（右下頂点用）  
- DataColorLD: 適用する動的オーバーレイ色（左下頂点用）  

__返値:__  
  
__機能解説:__  
適用する動的オーバーレイ色を「各頂点ごと」で設定します（中心位置の色は自動算出され、指定4色の平均値になります）。  
本関数で設定したオーバーレイ色は、アニメーションの全スプライトパーツ毎に統一して適用されます。  
SpriteStudio5で「カラーブレンド」アトリビュートを「頂点カラー」で設定した場合と同じ効果を得るための機能関数です。  
  
その他の仕様・注意点などについては、SetOverall関数の解説を参照してください。  

--
## ▼トリガー型コライダ接触コールバック機能群
（SpriteStudio5の「当たり判定」設定で）同じGameObjectに付けられたコライダコンポーネントのトリガー型のコライダ接触時に発生するイベントをコールバックする機能群は、下記のものが提供されています。  
いずれも、（関数ではなく）プロパティでコールバック処理関数を設定します。  
また、本コールバックはアニメーション処理とは非同期に行われます（Unity内の物理・接触処理と同期しています）。  
  
（プロパティ）  
- 接触開始: internal Library_SpriteStudio.FunctionCallBackCollider FunctionColliderEnter  
- 接触中: internal Library_SpriteStudio.FunctionCallBackCollider FunctionColliderStay  
- 接触終了: internal Library_SpriteStudio.FunctionCallBackCollider FunctionColliderExit  

__機能解説:__  
トリガー型のコライダ接触時に呼び出されるコールバック関数を設定するためのプロパティです。  
本プロパティに直接関数（の参照）を代入することでコールバックが機能します（nullを設定すると、コールバックを行いません）。  
  
※上記プロパティは、いずれもMonoBehaviourクラスの
- OnTriggerEnter
- OnTriggerStay
- OnTriggerExit

に対応しています。  
  
__デリゲート型:__ （共通）  
public delegate void FunctionCallBackCollider(  
    　　　　　　　　　　　　　Script_SpriteStudio_Root InstanceRoot,  
    　　　　　　　　　　　　　string PartsName,  
    　　　　　　　　　　　　　int PartsID,  
    　　　　　　　　　　　　　Collider Self,  
    　　　　　　　　　　　　　Collider Pair  
    　　　　　　　　　　　　　);  
  
__デリゲート関数引数:__
- InstanceRoot: 接触したコライダを管理しているRootクラス  
- PartsName: 接触したコライダを持つパーツの名称
- PartsID: 接触したコライダを持つパーツのパーツID
- Self: 自分自身のコライダ
- Pair: 接触したコライダ
  
__デリゲート関数返値:__
  
__デリゲート関数機能解説:__  
接触を判定する際に、トリガーでの検知とコリジョンコンタクトでの検知の2種類がありますが、これらは、コライダに対してリジッドボディの有無や、その他運用状況で使い分ける必要があります。  
それらの使い分けについては、Unityの仕様を参照して下さい。  

--
## ▼コリジョン型コライダ接触コールバック機能群
（SpriteStudio5の「当たり判定」設定で）同じGameObjectに付けられたコライダコンポーネントのコリジョン型のコライダ接触時に発生するイベントをコールバックする機能群は、下記のものが提供されています。  
いずれも、（関数ではなく）プロパティでコールバック処理関数を設定します。  
また、本コールバックはアニメーション処理とは非同期に行われます（Unity内の物理・接触処理と同期しています）。  
  
（プロパティ）  
- 接触開始: internal Library_SpriteStudio.FunctionCallBackCollision FunctionCollisionEnter  
- 接触中: internal Library_SpriteStudio.FunctionCallBackCollision FunctionCollisionStay  
- 接触終了: internal Library_SpriteStudio.FunctionCallBackCollision FunctionCollisionExit  

__機能解説:__  
コリジョン型のコライダ接触時に呼び出されるコールバック関数を設定するためのプロパティです。  
本プロパティに直接関数（の参照）を代入することでコールバックが機能します（nullを設定すると、コールバックを行いません）。  
  
※上記プロパティは、いずれもMonoBehaviourクラスの
- OnCollisionEnter
- OnCollisionStay
- OnCollisionExit

に対応しています。  
  
__デリゲート型:__ （共通）  
public delegate void FunctionCallBackCollision(  
    　　　　　　　　　　　　　Script_SpriteStudio_Root InstanceRoot,  
    　　　　　　　　　　　　　string PartsName,  
    　　　　　　　　　　　　　int PartsID,  
    　　　　　　　　　　　　　Collider Self,  
    　　　　　　　　　　　　　Collision Contacts  
    　　　　　　　　　　　　　);  
  
__デリゲート関数引数:__  
- InstanceRoot: 接触したコライダを管理しているRootクラス  
- PartsName: 接触したコライダを持つパーツの名称
- PartsID: 接触したコライダを持つパーツのパーツID
- Self: 自分自身のコライダ
- Contacts: 接触したコリジョンコンタクト情報
  
__デリゲート関数返値:__  
  
__デリゲート関数機能解説:__  
接触を判定する際に、トリガーでの検知とコリジョンコンタクトでの検知の2種類がありますが、これらは、コライダに対してリジッドボディの有無や、その他運用状況で使い分ける必要があります。  
それらの使い分けについては、Unityの仕様を参照して下さい。  


