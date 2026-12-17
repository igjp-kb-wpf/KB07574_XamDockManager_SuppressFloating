# XamDockManager ペインのフローティングを抑止する方法

XamDockManager のペインが、フローティング (ウィンドウとして切り離すこと) されないようにするサンプルです。
`PaneDragStarting` イベントで `e.Cancel = true` とすると、ペインのドラッグ操作が取り消されます。

詳しい解説は、KB 記事「[XamDockManager ペインのフローティングを抑止する方法](https://kb.jp.infragistics.com/?p=7574)」を参照してください。

## ポイント

- [MainWindow.xaml.cs](KB7574_SampleApp1/MainWindow.xaml.cs): `xamDockManager1_PaneDragStarting` で `e.Cancel = true` を設定して、ドラッグを取り消しています。
- [MainWindow.xaml](KB7574_SampleApp1/MainWindow.xaml): `PaneDragStarting` イベントを登録しています。あわせて、`ContentPane` 用の `Style` で、`AllowDockingFloating` などのプロパティを設定しています。

## 実行方法

Visual Studio でソリューション `KB7574_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0-windows で、NuGet パッケージ `Infragistics.WPF.DockManager` 21.2.9 を使います。パッケージの復元には、Infragistics の NuGet フィードが必要です。`dotnet build` でビルドできることを確認しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
