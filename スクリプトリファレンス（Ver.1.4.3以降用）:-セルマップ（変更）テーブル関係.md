本機能群は下記で定義されています。  
クラス名: Library_SpriteStudio.Utility.TableCellChange  
スクリプトファイル: SpriteStudio/ScriptLibrary/Utility/TableCellChange.cs  

本関数群は、静的（static）関数として提供されているため、（呼出元インスタンスを必要とせず）原則下記の呼び出し方法になります。  
Library_SpriteStudio.Utility.TableCellChange.関数名(....);  
  
--
## ▼セルマップテーブル関係ユーティリティ関数群
  
本分類内で提供されている関数群は、セルマップの動的変更機能を使用するための、「セルマップ（変更）テーブル」の生成などが主な役割となっています。  
特に本関数群で作成した「マテリアルテーブル」は、Script_SpriteStudio_Rootクラスのインスタンス（以降「Rootクラス」と呼称します）のTableMaterialメンバに（マテリアルテーブルの参照を）代入することで、Rootクラスが使用しているマテリアルテーブルを差し替えること等が可能です。  
  
また、セルマップ（変更）テーブルのフォーマットの詳細については、各関数解説の後にある「※付記: セルマップ（変更）テーブルのフォーマットについて」を参照してください。  

--
### セルマップ（変換）テーブルの作成  
public static Library_SpriteStudio.Control.CellChange[][] Create(  
    　　　　　　　　　　　　　Library_SpriteStudio.Script.Root InstanceRoot
    　　　　　　　　　　　　　)  
public static Library_SpriteStudio.Control.CellChange[][] Create(  
    　　　　　　　　　　　　　Library_SpriteStudio.Data.CellMap[] ListCellMap  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceRoot: 元になるセルマップ群を持っているアニメーション  
- ListCellMap: 元になるセルマップ群  

__返値:__
- 生成されたセルマップ（変換）テーブル（の参照）  
null ... 失敗（エラー）  

__機能解説:__  
この上記の2関数は、引数が異なるだけで、同じ役割をします。  
※「Create(InstanceRoot)」は「Create(InstanceRoot.DataCellMap.ListDataCellMap)」と等価です。  
  
指定されたセルマップ群（もしくはアニメーションが元々持っているセルマップ群）を元に、そのセルマップ群と同じ働きをするセルマップ（変更）テーブルを作成します。  
※つまり、本関数で作成されたセルマップテーブルを、そのまま（例えば）InstanceRoot.CellMapChange関数に与えても、表示されるアニメーションの動作結果は変わりません。  
  
主に、元にあるセルマップ群を元にして、一部だけデータを書き変えたりしたい場合などに使用します。  
  
作成されるセルマップ（変更）テーブルは、[セルデータ群の持つセルマップ数][各セルマップの持つセル数]のジャグ配列となっています。  
似たような機能を持っているCopy関数・CopyFull関数とは、本関数の返すテーブルは返ってくる配列の要素「Library_SpriteStudio.Data.CellMap」構造体の各メンバに入る値の特性が異なります。  
IndexTexture : 使用するテクスチャのインデックス（元になっているセルマップ群のセルマップのインデックスと同値になります）  
DataCellMap : 元になっているセルマップ群のセルマップデータへの参照  
DataCell : 元になっているセルマップ群のセルデータへの参照  
使用するメモリ量はCopy関数・CopyFull関数と比べて最小で済みますが、上記の値のIndexTexture以外の値（DataCellMapやDataCellの各メンバ）を書き変えてしまうと、元のセルマップ群の情報を書き変えてしまうので注意してください。  
※DataCellMapとDataCell自体はそれぞれLibrary_SpriteStudio.Data.CellMapとLibrary_SpriteStudio.Data.Cellクラスへの参照なので、変更しても問題はありません。  

--
### セルマップ（変換）テーブルの作成（部分コピー）  
public static Library_SpriteStudio.Control.CellChange[][] Copy(  
    　　　　　　　　　　　　　Library_SpriteStudio.Script.Root InstanceRoot
    　　　　　　　　　　　　　)  
public static Library_SpriteStudio.Control.CellChange[][] Copy(  
    　　　　　　　　　　　　　Library_SpriteStudio.Data.CellMap[] ListCellMap  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceRoot: 元になるセルマップ群を持っているアニメーション  
- ListCellMap: 元になるセルマップ群  

__返値:__
- 生成されたセルマップ（変換）テーブル（の参照）  
null ... 失敗（エラー）  

__機能解説:__  
この上記の2関数は、引数が異なるだけで、同じ役割をします。  
※「Copy(InstanceRoot)」は「Copy(InstanceRoot.DataCellMap.ListDataCellMap)」と等価です。  
  
指定されたセルマップ群（もしくはアニメーションが元々持っているセルマップ群）を元に、そのセルマップ群と同じ働きをするセルマップ（変更）テーブルを作成します。  
※つまり、本関数で作成されたセルマップテーブルを、そのまま（例えば）InstanceRoot.CellMapChange関数に与えても、表示されるアニメーションの動作結果は変わりません。  
  
主に、元にあるセルマップ群を元にして、一部だけデータを書き変えたりしたい場合などに使用します。  
  
作成されるセルマップ（変更）テーブルは、[セルデータ群の持つセルマップ数][各セルマップの持つセル数]のジャグ配列となっています。  
似たような機能を持っているCreate関数・CopyFull関数とは、本関数の返すテーブルは返ってくる配列の要素「Library_SpriteStudio.Data.CellMap」構造体の各メンバに入る値の特性が異なります。  
IndexTexture : 使用するテクスチャのインデックス（元になっているセルマップ群のセルマップのインデックスと同値になります）  
DataCellMap : 元になっているセルマップ群のセルマップデータの内容を複製した情報  
DataCell : 元になっているセルマップ群のセルデータへの参照  
使用するメモリ量はCreate関数とCopyFull関数の中間で、上記の値の内DataCellの持つメンバの値をを書き変えてしまうと、元のセルマップ群の情報を書き変えてしまうので注意してください。  
※DataCell自体はLibrary_SpriteStudio.Data.Cellクラスへの参照なので、変更しても問題はありません。  

--
### セルマップ（変換）テーブルの作成（全コピー）  
public static Library_SpriteStudio.Control.CellChange[][] CopyFull(  
    　　　　　　　　　　　　　Library_SpriteStudio.Script.Root InstanceRoot
    　　　　　　　　　　　　　)  
public static Library_SpriteStudio.Control.CellChange[][] CopyFull(  
    　　　　　　　　　　　　　Library_SpriteStudio.Data.CellMap[] ListCellMap  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceRoot: 元になるセルマップ群を持っているアニメーション  
- ListCellMap: 元になるセルマップ群  

__返値:__
- 生成されたセルマップ（変換）テーブル（の参照）  
null ... 失敗（エラー）  

__機能解説:__  
この上記の2関数は、引数が異なるだけで、同じ役割をします。  
※「CopyFull(InstanceRoot)」は「CopyFull(InstanceRoot.DataCellMap.ListDataCellMap)」と等価です。  
  
指定されたセルマップ群（もしくはアニメーションが元々持っているセルマップ群）を元に、そのセルマップ群と同じ働きをするセルマップ（変更）テーブルを作成します。  
※つまり、本関数で作成されたセルマップテーブルを、そのまま（例えば）InstanceRoot.CellMapChange関数に与えても、表示されるアニメーションの動作結果は変わりません。  
  
主に、元にあるセルマップ群を元にして、一部だけデータを書き変えたりしたい場合などに使用します。  
  
作成されるセルマップ（変更）テーブルは、[セルデータ群の持つセルマップ数][各セルマップの持つセル数]のジャグ配列となっています。  
似たような機能を持っているCreate関数・Copy関数とは、本関数の返すテーブルは返ってくる配列の要素「Library_SpriteStudio.Data.CellMap」構造体の各メンバに入る値の特性が異なります。  
IndexTexture : 使用するテクスチャのインデックス（元になっているセルマップ群のセルマップのインデックスと同値になります）  
DataCellMap : 元になっているセルマップ群のセルマップデータの内容を複製した情報  
DataCell : 元になっているセルマップ群のセルデータの内容を複製した情報  
使用するメモリ量はCreate関数・Copy関数よりも大きいですが、内容を複製して保持していますので、値を変更しても元になったセルマップ群のデータには影響を与えません。  

--
--
--
--
--
--
--
--
--
### マテリアルテーブルの複製  
・通常アニメーション/エフェクトアニメーション共用  
public static Material[] Copy(  
    　　　　　　　　　　　　　Material[] TableDataMaterial  
    　　　　　　　　　　　　　)  
  
__引数:__
- TableDataMaterial: 複製元のマテリアルテーブル  

__返値:__
- 複製されたマテリアルテーブル（の参照）  
null ... 失敗（エラー）  

__機能解説:__  
TableDataMaterialを複製したマテリアルテーブルを新規に作成します。  
TableDataMaterialにnullを与えたり・TableDataMaterialの配列長が0である場合に、本関数はエラーを返します。  
  
注意点として、本関数はTableDataMaterialを「複製した新規のマテリアルテーブルを作成」する機能のため、取得したマテリアルテーブルは「設定内容が同じだけの、インスタンスは別々のマテリアルテーブル」になります。  
そしてそれらを、別々のRootクラスに与える（TableMaterialに代入する）と、ドローコールの増大を招くことになります（内容は同じでも別々のマテリアルになるため、同一のマテリアルとみなされずにドローコールの最適化を阻害します）。  
本件については、後述の「付記: ドローコール最適化の阻害について」を参照してください。  

--
### マテリアルテーブ中に格納可能なテクスチャ数の取得  
・通常アニメーション用  
public static int CountGetTexture(  
    　　　　　　　　　　　　　Material[] TableDataMaterial  
    　　　　　　　　　　　　　)  
・エフェクトアニメーション用  
public static int CountGetTextureEffect(  
    　　　　　　　　　　　　　Material[] TableDataMaterial  
    　　　　　　　　　　　　　)  
  
__引数:__
- TableDataMaterial: マテリアルテーブル  

__返値:__
- 格納可能なテクスチャ数  
0 ... 失敗（エラー）  

__機能解説:__  
TableDataMaterialに格納可能なテクスチャ数を取得します。  
TableDataMaterialにnullを与えたり・TableDataMaterialの配列長が0である場合に、本関数はエラーを返します。  
  
注意点として、本関数はTableDataMaterialの内容をチェックしているわけではありませんので、TableDataMaterialで与えるマテリアルテーブルは、確実に（後述の）マテリアルテーブルのフォーマットに遵守している必要があり、それに則っていない場合間違った値を返します（TableCreateMaterial関数で作成したり・インポートしたデータのRootクラスのTableMaterialなどは、生成後に間違った内容改変を行っていない限りフォーマットに則っております）。  

--
### マテリアルテーブルの格納先頭インデックスの取得  
・通常アニメーション用  
public static int IndexGetMaterial(  
    　　　　　　　　　　　　　int IndexTexture  
    　　　　　　　　　　　　　)  
・エフェクトアニメーション用  
public static int IndexGetMaterialEffect(  
    　　　　　　　　　　　　　int IndexTexture  
    　　　　　　　　　　　　　)  
  
__引数:__
- IndexTexture: テクスチャのインデックス  

__返値:__
- 対応したマテリアルテーブルの格納先頭インデックス  
-1 ... 失敗（エラー）  

__機能解説:__  
IndexTextureに対応したマテリアルテーブル内の配列添字を取得します。  
IndexTextureは、「マテリアルテーブル中に定義されている、何番目のテクスチャか」を表し、0を開始値とした正数になります。  
IndexTextureに負数を与えた場合、本関数はエラーを返します。  
  
本関数の返値を基準に下記の方法でテクスチャに対応した各個別のマテリアルのインスタンスにアクセス可能です（マテリアルテーブルを「Mt」・本関数の返値を「Rv」として記載してあります）。  
・通常アニメーション用  
- Mt[Rv + (int)Library_SpriteStudio.KindColorOperation.MIX]  
    　　　　ターゲットへの合成方法が「通常（MIX）」時に使用されるマテリアル  
- Mt[Rv + (int)Library_SpriteStudio.KindColorOperation.ADD]  
    　　　　ターゲットへの合成方法が「加算（ADD）」時に使用されるマテリアル  
- Mt[Rv + (int)Library_SpriteStudio.KindColorOperation.SUB]  
    　　　　ターゲットへの合成方法が「減算（SUB）」時に使用されるマテリアル  
- Mt[Rv + (int)Library_SpriteStudio.KindColorOperation.MUL]  
    　　　　ターゲットへの合成方法が「乗算（MUL）」時に使用されるマテリアル  
  
・エフェクトアニメーション用  
- Mt[Rv + (int)Library_SpriteStudio.KindColorOperationEffect.MIX]  
    　　　　ターゲットへの合成方法が「通常（MIX）」時に使用されるマテリアル  
- Mt[Rv + (int)Library_SpriteStudio.KindColorOperationEffect.ADD]  
    　　　　ターゲットへの合成方法が「加算:プリマルチプライド（ADD）」時に使用されるマテリアル  
- Mt[Rv + (int)Library_SpriteStudio.KindColorOperationEffect.ADD2]  
    　　　　ターゲットへの合成方法が「加算:ストレート（ADD2）」時に使用されるマテリアル  
  
注意点として、本関数は実際に格納対象となるマテリアルテーブルの長さを考慮していませんので、格納（ないし変更）先のマテリアルテーブルが格納可能な最大テクスチャ数を（CountGetTexture関数で）事前にチェックしておくことを推奨いたします。  

--
### マテリアルテーブル中の1つのテクスチャの差し替え  
・通常アニメーション用  
public static bool TextureChange(  
    　　　　　　　　　　　　　int Index,  
    　　　　　　　　　　　　　Texture2D DataTexture,  
    　　　　　　　　　　　　　Material[] TableDataMaterial  
    　　　　　　　　　　　　　)  
・エフェクトアニメーション用  
public static bool TextureChangeEffect(  
    　　　　　　　　　　　　　int Index,  
    　　　　　　　　　　　　　Texture2D DataTexture,  
    　　　　　　　　　　　　　Material[] TableDataMaterial  
    　　　　　　　　　　　　　)  
  
__引数:__
- Index: テクスチャのインデックス  
- DataTexture: テクスチャ（の参照）  
- TableDataMaterial: 差替対象のマテリアルテーブル  

__返値:__
- true ... 成功 / false ... 失敗（エラー）  

__機能解説:__  
マテリアルテーブル内のテクスチャ格納番号に該当するマテリアル群のテクスチャをDataTextureで指定されるテクスチャに置き換えます。  
TableDataMaterialにnullを与えたり・TableDataMaterialの配列長が0である場合に、本関数はエラーを返します。  
  
注意点として、本関数はマテリアルテーブルに設定されているマテリアルの内容を直接書き換えますので、TableDataMaterialがProject内に含まれていたりする（TableCreateMaterial関数などでランタイムで生成されていないマテリアルの）場合、Project内のマテリアルを書き換えてしまうため、十分に注意してください（特にRootクラスのTableMaterialを本関数に直接与えたりすると、その状態が起こり、Project内の元データの破壊につながります）。  
Rootクラスのテクスチャを直接変更する場合、Rootクラスの（Script_SpriteStudio_Rootの）TextureChange関数を使用するか・後述の「付記: ドローコール最適化の阻害について」で紹介している方法で書き換えるようにしてください。  

--
### マテリアルテーブル中の複数テクスチャの差し替え  
・通常アニメーション用  
public static bool TextureChange(  
    　　　　　　　　　　　　　Texture2D[] TableDataTexture,  
    　　　　　　　　　　　　　Material[] TableDataMaterial  
    　　　　　　　　　　　　　)  
・エフェクトアニメーション用  
public static bool TextureChangeEffect(  
    　　　　　　　　　　　　　Texture2D[] TableDataTexture,  
    　　　　　　　　　　　　　Material[] TableDataMaterial  
    　　　　　　　　　　　　　)  
  
__引数:__
- TableDataTexture: テクスチャのテーブル  
- TableDataMaterial: 差替対象のマテリアルテーブル  

__返値:__
- true ... 成功 / false ... 失敗（エラー）  

__機能解説:__  
マテリアルテーブル内の先頭からマテリアルのテクスチャをTableDataTextureで指定されるテクスチャ群に置き換えます。  
TableDataTextureの要素数は、原則書き換えるマテリアルテーブルのTextureGetCountの値と同じであることが必要です（もしTableDataTextureの要素数が少ない場合は要素数分に該当するマテリアルのみを書き換え、TextureDataTextureの要素数が多い場合はオーバーしている分のテクスチャはマテリアルテーブルには反映されません）。  
TableDataMaterial・TableDataTextureにnullを与えたり・TableDataMaterial・TableDataTextureの配列長が0である場合に、本関数はエラーを返します。  
  
注意点として、本関数はマテリアルテーブルに設定されているマテリアルの内容を直接書き換えますので、TableDataMaterialがProject内に含まれていたりする（TableCreateMaterial関数などでランタイムで生成されていないマテリアルの）場合、Project内のマテリアルを書き換えてしまうため、十分に注意してください（特にRootクラスのTableMaterialを本関数に直接与えたりすると、その状態が起こり、Project内の元データの破壊につながります）。  
Rootクラスのテクスチャを直接変更する場合、Rootクラスの（Script_SpriteStudio_Rootの）TextureChange関数を使用するか・後述の「付記: ドローコール最適化の阻害について」で紹介している方法で書き換えるようにしてください。  

--
### ※付記: マテリアルテーブルのフォーマットについて  
RootクラスのTableMaterialで使用しているマテリアルテーブルは、下記のフォーマットである必要があります（Mtはマテリアルの配列です）。  
Mt[0]: テクスチャ0番・ターゲット合成「通常（MIX）」用  
Mt[1]: テクスチャ0番・ターゲット合成「加算（ADD）」用  
Mt[2]: テクスチャ0番・ターゲット合成「減算（SUB）」用  
Mt[3]: テクスチャ0番・ターゲット合成「乗算（MUL）」用  
Mt[4]: テクスチャ1番・ターゲット合成「通常（MIX）」用  
Mt[5]: テクスチャ1番・ターゲット合成「加算（ADD）」用  
Mt[6]: テクスチャ1番・ターゲット合成「減算（SUB）」用  
Mt[7]: テクスチャ1番・ターゲット合成「乗算（MUL）」用  
Mt[8]: テクスチャ2番・ターゲット合成「通常（MIX）」用  
……  
また、RootEffect（「エフェクト」アニメーション用）クラスのTableMaterialで使用しているマテリアルテーブルは、下記のフォーマットである必要があります（Mtはマテリアルの配列です）。  
Mt[0]: テクスチャ0番・ターゲット合成「通常（MIX）」用  
Mt[1]: テクスチャ0番・ターゲット合成「加算:プリマルチプライドアルファ（ADD）」用  
Mt[2]: テクスチャ0番・ターゲット合成「加算:ストレート（ADD2）」用  
Mt[2]: テクスチャ1番・ターゲット合成「通常（MIX）」用  
Mt[3]: テクスチャ1番・ターゲット合成「加算:プリマルチプライドアルファ（ADD）」用  
Mt[4]: テクスチャ1番・ターゲット合成「加算:ストレート（ADD2）」用  
……  
※上記は、格納順序が解りやすいように配列の添字を直値で記載していますが、（今後格納順列などが変わる可能性が0ではないため）直接アクセスする場合にはIndexGetMaterial/IndexGetMaterialEffect関数の解説にあるように「基準位置 + (int)Library_SpriteStudio.KindColorOperation.XXX」・エフェクト用は「基準位置 + (int)Library_SpriteStudio.KindColorOperationEffect.XXX」……で位置を特定していただくことを推奨いたします。  
  
マテリアルテーブルは、上記のように「テクスチャと使用するシェーダの組み合わせ」が全て定義されていますが、「定義されている全てのマテリアルが描画に使用されるわけではない」ことに注意してください（この中からアニメーションの各クラスで使用されているマテリアルが抽出されて描画に使用されます）。  
  
また、定義されているテクスチャ数と順番は、インポートした際の「sspjファイル内にcellmapNamesタグで記録されている、ssceファイルの順序・数と同一」です。  
つまり、「同じテクスチャを使用したセルマップ（ssce）が複数存在している」場合などは、同じ内容のマテリアルがマテリアルテーブルの複数位置に定義されている点にご注意ください。  
※そのようなケースの場合、Ver.1.1.18以前ではデータの構造によっては同一のテクスチャを使用していても異なるマテリアルがインポート時に生成される場合がありましたが、Ver.1.2.0以降のバージョンではそういったケースではマテリアルの実体は共有して・マテリアルテーブル上に同じマテリアルへの参照が複数定義される形にインポート時に最適化されるように変更されています。  
  
--
### ※付記: ドローコール最適化の阻害について  
SS5Player for Unityでは、使用しているマテリアルと描画順序を考慮してドローコールを最小限にする機構が存在しています（この機能を本リファレンス・本Wiki内では「描画マネージャ」と呼称している場合があります）。  
その際に、「同じマテリアルである」と判断しているのは「マテリアルへの参照が同一である」場合になっています（「マテリアルの設定内容が同一」ではないことに注意してください）。  
つまり、「同じ設定内容のマテリアル」であっても、「インスタンスが異なる（参照が同一ではない）」場合には「異なるマテリアルである」と判断され、ドローコールが増加してしまいます。  
これを「ドローコール最適化の阻害」と本リファレンス中では呼称しています。  
  
特に、本関数群を使用して動的に作成したマテリアルを複数のRootクラスに割り当てる場合、それぞれのRootクラスに対してそれぞれ別々にTableCreateMaterial関数などを使用して作成したマテリアルテーブルを割り当てると、それぞれのマテリアルとマテリアルテーブルのインスタンスが異なり、ドローコール最適化の阻害が起こります。  
  
その症状は、  
「複数のRootクラスで共用されるマテリアルテーブルなら、1回のTableCreateMaterial関数で作成したマテリアルテーブルを各Rootクラスに設定する」  
ことで解消することができます。  
  
また、テクスチャを動的に差し替える場合でも、複数のRootクラスで同一のテクスチャに差し替える場合などについては、ちょっとした工夫が必要になります。  
RootクラスのTextureChange（Script_SpriteStudio_Rootの提供関数）を使用すると「そのインスタンスのみの影響にとどめる（プロジェクト内のデータを破損しない）」ために、「差し替え部分のマテリアルを新しく生成してTableMaterialに設定しなおす」という処理をします。  
これを複数のRootクラスについて、同じテクスチャを指定してTextureChangeを使用しても、それぞれのRootクラスで異なるマテリアルの実体が生成されてしまい、結果ドローコール最適化の阻害を起こします。  
そのような場合、以下のサンプルリストのような方法をとることで、ドローコール最適化の阻害を抑制することが可能です。  

		/* MEMO: MaterialTableChangeは「Material[]」型で、静的に確保されている必要があります。                    */
		/*       変数がstaticである必要はありませんが、関数内ローカル変数であってはなりません。                   */
		/*       クラスのメンバ変数などとして確保してください。                                                   */
		/* MEMO: TextureChangeは差替先のテクスチャです（Texture2D型である必要があります）。                       */
		/* MEMO: InstancePartsRootXは差替先のRootクラス群です（Script_SpriteStudio_Root型である必要があります）。 */
	
		Material[] MaterialTableRootParts = null;
		int IndexTableMaterial;
	
		/* 差替マテリアルテーブルを作成 */
		/* MEMO: マテリアルテーブルが作成されていない場合の初期値がnullである場合を想定しています */
		if(null == MaterialTableChange)
		{
			/* MEMO: 仮にここでは1つのテクスチャのみを差し替える場合で決め打ちしています */
			Texture2D[] TableTextureChange = new Texture2D[1];
			TableTextureChange[0] = TextureChange;
			MaterialTableChange = Library_SpriteStudio.Utility.TableMaterial.TableCreateMaterial(TableTextureChange);
		}
	
		/* 差し替え先のRootクラス（0番）のTableMaterialを書き換える */
		/* MEMO: ここではテクスチャ番号1番を差し替えています */
		IndexTableMaterial = Library_SpriteStudio.Utility.TableMaterial.IndexGetMaterial(1);
		MaterialTableRootParts = InstancePartsRoot0.TableMaterial;
		for(int i=0; i<Library_SpriteStudio.Utility.TableMaterial.CountTextureBlock; i++)
		{
			MaterialTableRootParts[IndexTableMaterial + i] = MaterialTableChange[i];
		}
	
		/* 差し替え先のRootクラス（1番）のTableMaterialを書き換える */
		/* MEMO: ここではテクスチャ番号3番を差し替えています */
		IndexTableMaterial = Library_SpriteStudio.Utility.TableMaterial.IndexGetMaterial(3);
		MaterialTableRootParts = InstancePartsRoot1.TableMaterial;
		for(int i=0; i<Library_SpriteStudio.Utility.TableMaterial.CountTextureBlock; i++)
		{
			MaterialTableRootParts[IndexTableMaterial + i] = MaterialTableChange[i];
		}

これらの処理については、アプリケーションの各種都合などで実装が変わると思われるため、上記例を応用して仕様等に最適な方法を採っていただけますようお願いいたします。  
