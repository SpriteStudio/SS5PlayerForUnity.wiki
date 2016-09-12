本ページでは、「SS5Player for Unity（Ver.1.3.x）」が各スクリプト（クラス）で提供している、ユーザーが使用可能な関数・変数・プロパティ群について解説を行っています。  

--
## ▼ご使用の際の諸注意事項について  
- [UnityやMonoDevelopに対する設定](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9:-Unity%E3%82%84MonoDevelop%E3%81%AB%E5%AF%BE%E3%81%99%E3%82%8B%E8%A8%AD%E5%AE%9A)
- [制御用GameObject等からのScript_SpriteStudio_Rootの取得](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9:-Script_SpriteStudio_PartsRoot%E3%81%AE%E5%8F%96%E5%BE%97)
- [再生終了や特定フレームの検知](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9:-%E5%86%8D%E7%94%9F%E7%B5%82%E4%BA%86%E3%82%84%E7%89%B9%E5%AE%9A%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%81%AE%E6%A4%9C%E7%9F%A5)
- [スクリプトリファレンス: Awake関数とStart関数・Update関数での使用上の注意点](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9:-Awake%E9%96%A2%E6%95%B0%E3%81%A8Start%E9%96%A2%E6%95%B0%E3%83%BBUpdate%E9%96%A2%E6%95%B0%E3%81%A7%E3%81%AE%E4%BD%BF%E7%94%A8%E4%B8%8A%E3%81%AE%E6%B3%A8%E6%84%8F%E7%82%B9)

--
## ▼Ver.1.2.xとの対応クラス概略  
Ver.1.3.xではVer.1.2.xから設計が大きく変更されているため、直接的な互換性はありませんが、大枠下記のようなクラス・構成の対応になっています。  
※「Ver.1.2.xのクラス名」→「Ver.1.3.xのクラス名」  
- 「Library_SpriteStudio.UtilityMaterial」→「Library_SpriteStudio.Utility.TableMaterial」  
- 「Script_SpriteStudio_PartsRoot」→「Script_SpriteStudio_Root」  
- 「Script_SpriteStudio_PartsRoot.ColorBlendOverwrite」→「Library_SpriteStudio.Control.ColorBlendOverwrite」  
- 「Script_SpriteStudio_PartsNULL」→「Script_SpriteStudio_Root」  
- 「Script_SpriteStudio_Triangle2」→「Script_SpriteStudio_Root」  
- 「Script_SpriteStudio_Triangle4」→「Script_SpriteStudio_Root」  
- 「Script_SpriteStudio_PartsInstance」→「Script_SpriteStudio_Root」  

--
## ▼各機能提供クラス  
- アニメーション全体制御: [Script_SpriteStudio_Root](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88Ver.1.3.x%E7%94%A8%EF%BC%89:-%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E5%85%A8%E4%BD%93%E5%88%B6%E5%BE%A1)  
- 関連コンポーネント検索関係: [Library_SpriteStudio.Utility.Parts](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88Ver.1.3.x%E7%94%A8%EF%BC%89:-%E9%96%A2%E9%80%A3%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E6%A4%9C%E7%B4%A2%E9%96%A2%E4%BF%82)
- マテリアルテーブル関係: [Library_SpriteStudio.Utility.TableMaterial](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88Ver.1.3.x%E7%94%A8%EF%BC%89:-%E3%83%9E%E3%83%86%E3%83%AA%E3%82%A2%E3%83%AB%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E9%96%A2%E4%BF%82)
- セルマップ（変更）テーブル関係: [Library_SpriteStudio.Utility.TableCellChange](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88Ver.1.4.3%E4%BB%A5%E9%99%8D%E7%94%A8%EF%BC%89:-%E3%82%BB%E3%83%AB%E3%83%9E%E3%83%83%E3%83%97%EF%BC%88%E5%A4%89%E6%9B%B4%EF%BC%89%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E9%96%A2%E4%BF%82)

--
### 注意点: 使用を禁止している機能群について
原則、本リファレンスに記載されている関数・変数・プロパティ以外については、原則として外部からの使用を禁止します（使用した場合の正常動作は保証いたしません他、基本的にはサポートについてもご遠慮ください）。  
  
特に、下記の条件にあてはまる関数は使用しないでください。  
- スコープがpublic以外である（本リファレンスに記載されているものを除く）。
- 関数の直上に注釈で（doxygen方式での）使用法が記載されていない。
- 関数の使用法に「Don't use this function.」の記載がある。
  
変数・プロパティについても、下記の条件にあてはまるものは使用しないでください。  
- 「CAUTION!」や「～only」などのアクセスに制限がある内容が注釈で記述がしてある。  
  
※できる限り外部から使用不可なものは「protected」「private」などのスコープを使用していますが、一部インスペクタ・インポータとの兼ね合いから「public」で定義されている関数・変数・プロパティが存在しています。そのため「publicスコープであること＝外部から使用可能」ということではありません。    
