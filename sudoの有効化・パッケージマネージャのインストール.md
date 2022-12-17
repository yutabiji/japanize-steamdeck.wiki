デフォルトではシステムがほとんどいじれない状態になっています。  
このページではシステムを書き換える権限を手に入れ、パッケージマネージャPacman（Ubuntuでいうapt）をインストールする手順について説明します。  
  
1. コンソールの起動  
画面左下のSteamマーク > System > Konsole を起動します。
2. パスワード設定  
デフォルトではユーザーにパスワードが設定されておらずsudoコマンドを使うことができません。  
以下のコマンドを入力しパスワードを設定します。  
  
入力コマンド:
```
$ passwd
```
出力の例:
```
New password:
Retype new password:
passwd: password updated successfully
```
3. パッケージのアップグレード   
Arch Linuxは小規模なアップデートを繰り返す設計となっていることから、パッケージも同期的にアップデートするのが推奨されています。  
以下のコマンドでパッケージが自動的にアップデートされるようにしておきましょう。  
コマンド内のSは--sync(同期)、yは--refresh(リポジトリデータベースと同期)、uは--upgrades(更新)です。  
入力コマンド:
```
$ sudo pacman -Syu
```
出力の例:
```
jupiter is up todate
（一部省略）
:: Starting full system upgrade...
there is nothing to do
```

続いて、日本語入力の設定はこちら[こちら](https://github.com/yutabiji/japanize-steamdeck/wiki/%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%85%A5%E5%8A%9B%E3%81%AE%E8%A8%AD%E5%AE%9A)から