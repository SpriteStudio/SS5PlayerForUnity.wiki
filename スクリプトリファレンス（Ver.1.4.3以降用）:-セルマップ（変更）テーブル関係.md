本機能群は下記で定義されています。  
クラス名: Library_SpriteStudio.Utility.TableCellChange  
スクリプトファイル: SpriteStudio/ScriptLibrary/Utility/TableCellChange.cs  

本関数群は、静的（static）関数として提供されているため、（呼出元インスタンスを必要とせず）原則下記の呼び出し方法になります。  
Library_SpriteStudio.Utility.TableCellChange.関数名(....);  
  
また、本機能群は、SS5Player for UnityのVer.1.4.3以降で使用することが可能です。  
  
--
## ▼セルマップ（変更）テーブル関係ユーティリティ関数群
  
本分類内で提供されている関数群は、セルマップの動的変更機能を使用するための、「セルマップ（変更）テーブル」の生成などが主な役割となっています。  
特に本関数群で作成した「マテリアルテーブル」は、Script_SpriteStudio_Rootクラスのインスタンス（以降「Rootクラス」と呼称します）のCellMapChange関数に与えることで、Rootクラスが使用しているセルマップとセルの内容を差し替えること等が可能です。  
  
また、セルマップ（変更）テーブルのフォーマットの詳細については、各関数解説の後にある「※付記: セルマップ（変更）テーブルのフォーマットについて」を参照してください。  

--
### セルマップ（変更）テーブルの作成  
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
- 生成されたセルマップ（変更）テーブル  
null ... 失敗（エラー）  

__機能解説:__  
この上記の2関数は、引数が異なるだけで、同じ役割をします。  
※「Create(InstanceRoot)」は「Create(InstanceRoot.DataCellMap.ListDataCellMap)」と等価です。  
  
指定されたセルマップ群（もしくはアニメーションが元々持っているセルマップ群）を元に、そのセルマップ群と同じ働きをするセルマップ（変更）テーブルを作成します。  
※つまり、本関数で作成されたセルマップテーブルを、そのまま（例えば）InstanceRoot.CellMapChange関数に与えても、表示されるアニメーションの動作結果は変わりません。  
  
作成されるセルマップ（変更）テーブルは、[セルデータ群の持つセルマップ数][各セルマップの持つセル数]のジャグ配列となっています。  
似たような機能を持っているCopy関数・CopyFull関数とは、本関数の返すテーブルは返ってくる配列の要素「Library_SpriteStudio.Data.CellMap」構造体の各メンバに入る値の特性が異なります。  
- IndexTexture : 使用するテクスチャのインデックス（元になっているセルマップ群のセルマップのインデックスと同値になります）  
- DataCellMap : 元になっているセルマップ群のセルマップデータへの参照  
- DataCell : 元になっているセルマップ群のセルデータへの参照  

使用するメモリ量はCopy関数・CopyFull関数と比べて最小で済みますが、上記の値のIndexTexture以外の値（DataCellMapやDataCellの各メンバ）を書き変えてしまうと、元のセルマップ群の情報を書き変えてしまうので注意してください。  
※DataCellMapとDataCell自体はそれぞれLibrary_SpriteStudio.Data.CellMapとLibrary_SpriteStudio.Data.Cellクラスへの参照なので、変更しても問題はありません。  

--
### セルマップ（変更）テーブルの作成（部分コピー）  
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
- 生成されたセルマップ（変更）テーブル  
null ... 失敗（エラー）  

__機能解説:__  
この上記の2関数は、引数が異なるだけで、同じ役割をします。  
※「Copy(InstanceRoot)」は「Copy(InstanceRoot.DataCellMap.ListDataCellMap)」と等価です。  
  
指定されたセルマップ群（もしくはアニメーションが元々持っているセルマップ群）を元に、そのセルマップ群と同じ働きをするセルマップ（変更）テーブルを作成します。  
※つまり、本関数で作成されたセルマップテーブルを、そのまま（例えば）InstanceRoot.CellMapChange関数に与えても、表示されるアニメーションの動作結果は変わりません。  
  
作成されるセルマップ（変更）テーブルは、[セルデータ群の持つセルマップ数][各セルマップの持つセル数]のジャグ配列となっています。  
似たような機能を持っているCreate関数・CopyFull関数とは、本関数の返すテーブルは返ってくる配列の要素「Library_SpriteStudio.Data.CellMap」構造体の各メンバに入る値の特性が異なります。  
- IndexTexture : 使用するテクスチャのインデックス（元になっているセルマップ群のセルマップのインデックスと同値になります）  
- DataCellMap : 元になっているセルマップ群のセルマップデータの内容を複製した情報  
- DataCell : 元になっているセルマップ群のセルデータへの参照  

使用するメモリ量はCreate関数とCopyFull関数の中間で、上記の値の内DataCellの持つメンバの値をを書き変えてしまうと、元のセルマップ群の情報を書き変えてしまうので注意してください。  
※DataCell自体はLibrary_SpriteStudio.Data.Cellクラスへの参照なので、変更しても問題はありません。  

--
### セルマップ（変更）テーブルの作成（全コピー）  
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
- 生成されたセルマップ（変更）テーブル  
null ... 失敗（エラー）  

__機能解説:__  
この上記の2関数は、引数が異なるだけで、同じ役割をします。  
※「CopyFull(InstanceRoot)」は「CopyFull(InstanceRoot.DataCellMap.ListDataCellMap)」と等価です。  
  
指定されたセルマップ群（もしくはアニメーションが元々持っているセルマップ群）を元に、そのセルマップ群と同じ働きをするセルマップ（変更）テーブルを作成します。  
※つまり、本関数で作成されたセルマップテーブルを、そのまま（例えば）InstanceRoot.CellMapChange関数に与えても、表示されるアニメーションの動作結果は変わりません。  
  
作成されるセルマップ（変更）テーブルは、[セルデータ群の持つセルマップ数][各セルマップの持つセル数]のジャグ配列となっています。  
似たような機能を持っているCreate関数・Copy関数とは、本関数の返すテーブルは返ってくる配列の要素「Library_SpriteStudio.Data.CellMap」構造体の各メンバに入る値の特性が異なります。  
- IndexTexture : 使用するテクスチャのインデックス（元になっているセルマップ群のセルマップのインデックスと同値になります）  
- DataCellMap : 元になっているセルマップ群のセルマップデータの内容を複製した情報  
- DataCell : 元になっているセルマップ群のセルデータの内容を複製した情報  

使用するメモリ量はCreate関数・Copy関数よりも大きいですが、内容を複製して保持していますので、値を変更しても元になったセルマップ群のデータには影響を与えません。  

--
### 単体のセルマップ（変更）テーブルの作成  
public static Library_SpriteStudio.Control.CellChange[] CellMapCreate(  
    　　　　　　　　　　　　　Library_SpriteStudio.Data.CellMap InstanceCellMap,  
    　　　　　　　　　　　　　int IndexTexture  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceCellMap: 元になるセルマップ（1つ）  
- IndexTexture: 設定するテクスチャ番号  

__返値:__
- 生成された単体のセルマップ（変更）テーブル  
null ... 失敗（エラー）  

__機能解説:__  
指定された1つのセルマップ情報（概念的には1つのSSCEファイル）から、そのセルマップと同じ働きをするセルマップ1つ分の（変更）テーブルを作成します。  
  
作成されるセルマップ（変更）テーブルは、[セルマップの持つセル数]の配列になっています。  
似たような機能を持っているCellMapCopy関数・CellMapCopyFull関数とは、本関数の返すテーブルは返ってくる配列の要素「Library_SpriteStudio.Data.CellMap」構造体の各メンバに入る値の特性が異なります。  
その差異については、Create/Copy/CopyFull関数の違いと同じです（本関数はCreate関数と同じ特性です）。  

--
### 単体のセルマップ（変更）テーブルの作成（一部コピー）  
public static Library_SpriteStudio.Control.CellChange[] CellMapCopy(  
    　　　　　　　　　　　　　Library_SpriteStudio.Data.CellMap InstanceCellMap,  
    　　　　　　　　　　　　　int IndexTexture  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceCellMap: 元になるセルマップ（1つ）  
- IndexTexture: 設定するテクスチャ番号  

__返値:__
- 生成された単体のセルマップ（変更）テーブル  
null ... 失敗（エラー）  

__機能解説:__  
指定された1つのセルマップ情報（概念的には1つのSSCEファイル）から、そのセルマップと同じ働きをするセルマップ1つ分の（変更）テーブルを作成します。  
  
作成されるセルマップ（変更）テーブルは、[セルマップの持つセル数]の配列になっています。  
似たような機能を持っているCellMapCreate関数・CellMapCopyFull関数とは、本関数の返すテーブルは返ってくる配列の要素「Library_SpriteStudio.Data.CellMap」構造体の各メンバに入る値の特性が異なります。  
その差異については、Create/Copy/CopyFull関数の違いと同じです（本関数はCopy関数と同じ特性です）。  

--
### 単体のセルマップ（変更）テーブルの作成（全コピー）  
public static Library_SpriteStudio.Control.CellChange[] CellMapCopyFull(  
    　　　　　　　　　　　　　Library_SpriteStudio.Data.CellMap InstanceCellMap,  
    　　　　　　　　　　　　　int IndexTexture  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceCellMap: 元になるセルマップ（1つ）  
- IndexTexture: 設定するテクスチャ番号  

__返値:__
- 生成された単体のセルマップ（変更）テーブル  
null ... 失敗（エラー）  

__機能解説:__  
指定された1つのセルマップ情報（概念的には1つのSSCEファイル）から、そのセルマップと同じ働きをするセルマップ1つ分の（変更）テーブルを作成します。  
  
作成されるセルマップ（変更）テーブルは、[セルマップの持つセル数]の配列になっています。  
似たような機能を持っているCellMapCreate関数・CellMapCopy関数とは、本関数の返すテーブルは返ってくる配列の要素「Library_SpriteStudio.Data.CellMap」構造体の各メンバに入る値の特性が異なります。  
その差異については、Create/Copy/CopyFull関数の違いと同じです（本関数はCopyFull関数と同じ特性です）。  

--
### セルマップ（変更）テーブルのインデックスが正常かを判定する  
public static bool TableCheckValidIndex(  
    　　　　　　　　　　　　　Library_SpriteStudio.Control.CellChange[][] InstanceTableCellChange,  
    　　　　　　　　　　　　　int IndexCellMap,  
    　　　　　　　　　　　　　int IndexCell  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceTableCellChange: セルマップ（変更）テーブル  
- IndexCellMap: セルマップのインデックス  
- IndexCell  : セルのインデックス  

__返値:__
- true ... 正常 / false ... 不正（エラー）  

__機能解説:__  
指定されたセルマップ（変更）テーブルに、IndexCellMapのセルマップにIndexCellのセルが存在するかを判定します。  
  
ただし、インデックスの妥当性（InstanceTableCellChange[IndexCellMap][IndexCell]が配列的に存在しているか）しか判定せず、その内容についての整合性は問いませんので、ご注意ください。  

--
### セルマップ（変更）テーブル中の指定セルの情報を取得する  
public static bool CellGet(  
    　　　　　　　　　　　　　ref Library_SpriteStudio.Control.CellChange Output,  
    　　　　　　　　　　　　　Library_SpriteStudio.Control.CellChange[][] InstanceTableCellChange,  
    　　　　　　　　　　　　　int IndexCellMap,  
    　　　　　　　　　　　　　int IndexCell  
    　　　　　　　　　　　　　)  
  
__引数:__
- Output: 値の出力先
- InstanceTableCellChange: セルマップ（変更）テーブル  
- IndexCellMap: セルマップのインデックス  
- IndexCell  : セルのインデックス  

__返値:__
- true ... 正常 / false ... 不正（エラー）  

__機能解説:__  
指定されたセルマップ（変更）テーブルの中のIndexCellMapのセルマップ内IndexCellのセルの情報を取得します。  

--
### セルマップ（変更）テーブル中の指定セルの情報を設定する  
public static bool CellSetFull(  
    　　　　　　　　　　　　　Library_SpriteStudio.Control.CellChange[][] InstanceTableCellChange,  
    　　　　　　　　　　　　　int IndexCellMap,  
    　　　　　　　　　　　　　int IndexCell,  
    　　　　　　　　　　　　　int IndexTexture,  
    　　　　　　　　　　　　　Library_SpriteStudio.Data.CellMap InstanceCellMap,  
    　　　　　　　　　　　　　Library_SpriteStudio.Data.Cell InstanceCell  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceTableCellChange: セルマップ（変更）テーブル  
- IndexCellMap: セルマップのインデックス  
- IndexCell  : セルのインデックス  
- IndexTexture: 設定する使用テクスチャのインデックス  
- InstanceCellMap: 設定するセルマップ情報  
- InstanceCell  : 設定するセル情報  

__返値:__
- true ... 正常 / false ... 不正（エラー）  

__機能解説:__  
指定されたセルマップ（変更）テーブルの中のIndexCellMapのセルマップ内IndexCellのセルに情報を内容をコピーして設定します。  
  
内容をコピーして設定するので、本関数実行後にInstanceCellMapの内容やInstanceCellの内容を書き変えても、設定後の値が変わることはありません。  

--
### セルマップ（変更）テーブル中のセルマップ数を取得する  
public static int CountGetCellMap(  
    　　　　　　　　　　　　　Library_SpriteStudio.Control.CellChange[][] InstanceTableCellChange  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceTableCellChange: セルマップ（変更）テーブル  

__返値:__
- セルマップ数  
-1 ... 失敗（エラー）  

__機能解説:__  
指定されたセルマップ（変更）テーブルに存在するセルマップ数を取得します（InstanceTableCellChange.Lengthと等価です）。  

--
### セルマップ（変更）テーブル中のセルマップが持つセル数を取得する  
public static int CountGetCell(  
    　　　　　　　　　　　　　Library_SpriteStudio.Control.CellChange[][] InstanceTableCellChange,  
    　　　　　　　　　　　　　int IndexCellMap  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceTableCellChange: セルマップ（変更）テーブル  
- IndexCellMap: セルマップのインデックス  

__返値:__
- セル数  
-1 ... 失敗（エラー）  

__機能解説:__  
指定されたセルマップ（変更）テーブルに存在する指定セルマップの持つセル数を取得します（InstanceTableCellChange[IndexCellMap].Lengthと等価です）。  

--
### セルマップ（変更）テーブル中のセルマップ内のセルのインデックスを取得する  
public static int IndexGetCell(  
    　　　　　　　　　　　　　Library_SpriteStudio.Control.CellChange[][] InstanceTableCellChange,  
    　　　　　　　　　　　　　int IndexCellMap,  
    　　　　　　　　　　　　　string Name  
    　　　　　　　　　　　　　)  
  
__引数:__
- InstanceTableCellChange: セルマップ（変更）テーブル  
- IndexCellMap: セルマップのインデックス  
- Name: セルの名前  

__返値:__
- セルのインデックス  
-1 ... 失敗（エラー）  

__機能解説:__  
指定されたセルマップ（変更）テーブルに存在する指定セルマップ内（InstanceTableCellChange[IndexCellMap]）の指定名称を持つセルのインデックスを返します。  
同じセル名が同じセルマップ内に同じ名称のセルが存在した場合、一番最初に見つかったもの（一番若いインデックス）を返します。  

--
### ※付記: セルマップ（変更）テーブルのフォーマットについて  
セルマップ（変更）テーブルは、下記のフォーマットである必要があります（CCtはLibrary_SpriteStudio.Control.CellChangeの配列です）。  
CCt[0][0]: セルマップ0番・セル0番の情報  
CCt[0][1]: セルマップ0番・セル1番の情報  
……  
CCt[0][n]: セルマップ0番・セルn番の情報  
CCt[1][0]: セルマップ1番・セル0番の情報  
CCt[1][1]: セルマップ1番・セル1番の情報  
……  
CCt[1][m]: セルマップ1番・セルn番の情報  
……  
CCt[x][0]: セルマップx番・セル0番の情報  
CCt[x][1]: セルマップx番・セル1番の情報  
……  
CCt[x][p]: セルマップx番・セルp番の情報  
……  
このセルマップ（変更）テーブルには、必ず「セルマップ（変更）テーブルが適用されるアニメーションが使用するセルを不足なく含んでいなくてはならない」という規則があります。  
SpriteStudio5ではセルはSSCEファイル名とセルの名前によって特定されますが、SS5Player for Unityではインポート時に「セルマップとセルは、それぞれ名前からインデックス」に変換されるため、使用しているセルだけを搭載すればよいわけではありません。  
原則としては、「そのアニメーションをインポートした際のSSPJが持っていた全てのセルマップとセルを持つ」ことが妥当であり、それは「そのアニメーションにインポート時に定義されたセルマップ情報（Script_SpriteStudio_Root.DataCellMap.ListDataCellMap）が持っている情報を不足なく・同じ順列で持つ」ということに他なりません。  
  
その前提の上で、「過不足なく」ではなく「不足なく」と書いたのは、セルマップ（変更）テーブルを構成する際に、アプリケーション側で独自にセルマップやセルを追加することを許容しているためです。  
このセルやセルマップが拡張可能なことは、その拡張したセルマップやセルをScript_SpriteStudio_Root.CellChange関数などを併用することで使用することが可能になったりするという、アプリケーション実装への拡張性の提供ということを意味します（例えば、アバターなどのキャラクタを扱ったりする場合などに特に有用になるはずです）。  
  
このセルマップ（変更）テーブルの要素である、Library_SpriteStudio.Control.CellChangeの内容はそれぞれ下記の意味を持ちます。  
- IndexTexture : 参照するマテリアルテーブル中のテクスチャ番号。  
- DataCellMap : セルマップ情報への参照。参照先の実体を独自にnewなどで生成する場合、セルマップ名は定義する必要はありません。  
- DataCell : セル情報への参照。参照先の実体を独自にnewなどで生成する場合で・セル名での検索を行わない場合、セル名は定義する必要はありません。  

基本的に、マテリアルテーブル上のIndexTextureの番号のテクスチャ上の、DataCellで指定される領域がパーツとして使用されます（DataCellの内包するRectangle・Pivotの情報の単位は「ピクセル」です）。  
DataCellMapの情報は、IndexTextureで示されているテクスチャがどのような外形（テクスチャサイズ）をしているのか？が必要情報となり（SizeOriginalの情報の単位は「ピクセル」です）、DataCellMap.ListCellと.Nameについては現在無視されます（値は双方nullのままで構いません）。  
  
このセルマップ（変更）テーブルの構築次第では、他のセルマップの持つセル情報群を適用したり・異なるSSPJに含まれているテクスチャなどをランタイムで利用することも可能になります。  
ただし、その場合、マテリアルテーブルの変更も併用する必要がある他、ドローコールの増大やドローコールの最適化の阻害・別途に追加で使用するテクスチャなどのリソースの別途管理なども必要になります点については、ご留意ください。  
  
このセルマップ（変更）テーブルは、内容を動作中に書き変えることも可能ですが、その時に変更する情報の先がScriptableObject（例えば最初にアニメーションデータに設定してあったScript_SpriteStudio_Root.DataCellMap中に含まれるセルマップやセルデータ群など）であった場合、Unityのプロジェクト内のデータを直接書き変えてしまうので、ご注意ください。  
 
