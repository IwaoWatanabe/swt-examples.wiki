SWT3.xxx がMavenセントラル・リポジトリに登録されています。

https://repo1.maven.org/maven2/org/eclipse/platform/org.eclipse.swt/

SWT バージョン | Eclipse 世代 | 推定 JRE 対応 | 備考
-- | -- | -- | --
3.105 | Eclipse 4.2 (Juno) | JRE 7 | Java 7   正式対応。tools.jar 依存あり。
3.108 | Eclipse 4.4 (Luna) | JRE 8 | Java 8 対応開始。互換性は限定的。
3.112 | Eclipse 4.6 (Neon) | JRE 8–9 | Java 9 モジュール対応は未完備。
3.115 | Eclipse 4.7 (Oxygen) | JRE 9–10 | Java 9/10 で動作可能。JPMS   非対応。
3.118 | Eclipse 4.8 (Photon) | JRE 10–11 | Java 11 で安定動作。
3.122 | Eclipse 4.10   (2018-12) | JRE 11 | Java 11 正式対応。
3.126 | Eclipse 4.14   (2019-12) | JRE 13 | Java 13 での動作確認あり。
3.130 | Eclipse 4.21   (2021-09) | JRE 17 | Java 17 対応。JDK.javadoc モジュール対応。

実際には、プラットフォーム固有のアーキテクチャが設定されている側のPOMを指定します。
アーキテクチャによってはサポートしているバージョンは限定されています。以下のリンクを踏んで確認ください。

ArtifactID|対象
------|-----
[org.eclipse.swt.win32.win32.aarch64](https://repo1.maven.org/maven2/org/eclipse/platform/org.eclipse.swt.win32.win32.aarch64/)|windows ARM64
[org.eclipse.swt.win32.win32.x86](https://repo1.maven.org/maven2/org/eclipse/platform/org.eclipse.swt.win32.win32.x86/)|windows 32bit
[org.eclipse.swt.win32.win32.x86_64](https://repo1.maven.org/maven2/org/eclipse/platform/org.eclipse.swt.win32.win32.x86_64/)|windows AMD64
[org.eclipse.swt.gtk.linux.aarch64](https://repo1.maven.org/maven2/org/eclipse/platform/org.eclipse.swt.gtk.linux.aarch64/)|Linux ARM64
[org.eclipse.swt.gtk.linux.x86_64](https://repo1.maven.org/maven2/org/eclipse/platform/org.eclipse.swt.gtk.linux.x86_64/)|Linux Intel 64bit
[org.eclipse.swt.cocoa.macosx.x86_64](https://repo1.maven.org/maven2/org/eclipse/platform/org.eclipse.swt.cocoa.macosx.x86_64/)|macOS  Intel 64
[org.eclipse.swt.cocoa.macosx.aarch64](https://repo1.maven.org/maven2/org/eclipse/platform/org.eclipse.swt.cocoa.macosx.aarch64/)|macOS  ARM64

chrombook は開発者モードにすると Linux 仮想マシンが動作し、その環境でSWTを利用することができます。GTK3をサポートするバージョンであればchrombook本体が提供するIMEを利用して、日本語テキスト入力できることを確認しています。

## Edgeブラウザ(WebView2) 対応

リリース情報によると Windowsプラットフォームにおいては、 3.116 から Edgeブラウザ・コンポーネントである WebView2 に対応しているようです。
ただ 手元の Windows11で確認したところ、3.116 でビルドできるものの、動作したのは 3.117 からでした。このバージョンの動作には JRE11 以後が必要となります。
（3.116 は初期実装ということで、DDLを別に導入する必要があるし、実装が不完全と記載された資料もありました。)
それ以前のバージョンでは IE互換コンポーネントの元で `org.eclipse.swt.browser.Browser` が動作します。


