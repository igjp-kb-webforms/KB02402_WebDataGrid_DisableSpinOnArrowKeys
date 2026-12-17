# WebDataGrid で編集可能な数値入力セルを作成した際に、上下矢印キーでの値変更を無効化する

WebDataGrid のセル編集で、NumericEditor の上下矢印キーによる値の変更を無効にするサンプルです。
NumericEditor でスピンボタンを表示すると、既定ではキーボードの上下矢印キーでも値が変わります。
`SpinOnArrowKeys` を `False` にして、これを無効にしています。

詳しい解説は、KB 記事「[WebDataGrid で編集可能な数値入力セルを作成した際に、上下矢印キーでの値変更を無効化する](https://kb.jp.infragistics.com/?p=2402)」を参照してください。

## ポイント

- [WebForm1.aspx](DisabledSpinOnArrowKeys/WebForm1.aspx): `NumericEditorProvider` の `Buttons` に `SpinButtonsDisplay="OnRight" SpinOnArrowKeys="False"` を指定し、`EditingColumnSetting` で UnitsInStock 列にこのエディターを割り当てています。

## 実行方法

Visual Studio でソリューション `DisabledSpinOnArrowKeys.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 です。Infragistics の ASP.NET コントロール (バージョン 19.1) がインストールされている必要があります。

作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
