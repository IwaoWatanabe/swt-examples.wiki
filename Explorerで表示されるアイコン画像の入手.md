手軽にアプリのアイコン画像を入手する方法は、SWTの中にヒントがありました。

[org.eclipse.swt.program.Program.java](https://eclipse.googlesource.com/gerrit/platform/eclipse.platform.swt.git/+/refs/tags/v4942r9c/bundles/org.eclipse.swt/Eclipse%20SWT%20Program/win32/org/eclipse/swt/program/Program.java) の #getImageData が内部でそれをしているのです。

ということで `org.eclipse.swt.internal.win32.OS` クラスと `org.eclipse.swt.graphics.Image#win32_new` の組み合わせでそれが実現できることがわかりました。

厄介なことは `org.eclipse.swt.graphics.Image#win32_new` のシグネチャが、SWTのバージョンやアーキテクチャによって微妙に異なることです。具体的には Win32ハンドラの型が `int` と `long` がある点と、またパラメータ数が3つのものしかないケースと、4つのケースがあるのです。ビルドに利用した jar と異なる環境で動かせるようにするには、リフレクションを利用しつつ、いくつかの環境で試してみるしかないですね。

他のプラットフォームでも `org.eclipse.swt.internal.gtk` とか `org.eclipse.swt.internal.cocoa` を利用しつつ Windowsのビットマップ的なデータから ImageData を生成している点には違いがありませんでした。
