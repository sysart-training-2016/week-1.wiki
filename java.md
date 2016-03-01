# Java

## 最新版 JDK をインストール

1. [Oracle](http://www.oracle.com/technetwork/java/javase/overview/) から JDK 最新版をダウンロード
  1. Installation Instructions, Release Notes の英語版に目を通す
  1. 他にどんなバージョンをダウンロードできるか確認
  1. [日本語版](http://www.oracle.com/technetwork/jp/java/javase/overview/) にも目を通す
  1. JDK と JRE の違いを理解する
1. JDK をインストール
  1. システム全体の環境変数は変更しないこと

## コマンドラインから javac でコンパイルと実行

1. 空のディレクトリを作成し、その中に HelloWorld.java を作成
1. コンパイル

  ```
javac HelloWorld.java
```
  1. class ファイルが生成されている事を確認
1. 実行

  ```
java HelloWorld
```
  1. このコマンドは java ファイルではなく class ファイルを実行している

## 複数 java ファイル、class 用のサブディレクトリ

1. 空のディレクトリを作成し、その中に App.java と Lib.java を作成

1. class ファイル用のサブディレクトリを作成

  ```
mkdir classes
```
1. コンパイル

  ```
javac -d classes App.java Lib.java
```
  1. class ファイルがサブディレクトリに生成されている事を確認
1. 実行

  ```
java -cp classes App
```
  1. このコマンドはカレントディレクトリでなく、サブディレクトリから class ファイルを探している

## JAR ファイル

1. App と Lib を含む JAR ファイルを作成

```
jar cf classes.jar classes
```

1. JAR ファイルの中身を確認

```
jar tf classes.jar
```

1. JAR ファイルから実行

```
java -cp classes.jar App
```

## 課題

1. Java SE 8u73 / 8u74 など 2 個のバージョンが一緒にリリースされるが、これらの違いを述べる
