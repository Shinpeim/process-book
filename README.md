## この文書はなんですか？

この文書は*nix系のシステムにおけるプロセスやシグナルなどについて説明することを目的に書かれました。「プロセスとかよくわかってないからちゃんと知りたいな」みたいなひとたちが想定読者です。

## 読むには

[Web 版](https://shinpeim.github.io/process-book/)と[PDF 版](https://github.com/Shinpeim/process-book/releases)を公開しています。

## 手元で試すには

Linux で Bash と Ruby を使います。本文ではプロセスを終了したり、TCP ポートを開いたりするので、実習用の Linux 環境を用意し、一般ユーザーで試してください。

Debian や Ubuntu では、次のコマンドで必要なツールをインストールできます。

```bash
sudo apt update
sudo apt install ruby procps psmisc telnet
```

ターミナルを開き、作業用のディレクトリを作って Ruby が動くことを確かめましょう。

```bash
mkdir -p ~/process-book-examples
cd ~/process-book-examples
ruby -v
ruby -e 'pid = fork { puts "child: #{Process.pid}" }; Process.wait(pid)'
```

子プロセスの PID が表示されたら準備完了です。本文の Ruby コードはこのディレクトリに保存して実行してください。実習には Bundler や書籍のビルド用の gem は不要です。

複数のターミナルを使うときは、同じ Linux 環境でそれぞれ `cd ~/process-book-examples` を実行してください。PID は実行するたびに変わるので、本文の例を自分の環境で確認した値に読み替えてください。

## 目次

[導入](/001.md)

[プロセスの生成](/002.md)

[プロセスとファイル入出力](/003.md)

[ファイルディスクリプタ](/004.md)

[preforkサーバーを作ってみよう](/005.md)

[ゾンビプロセスと孤児プロセス](/006.md)

[シグナルとkill](/007.md)

[プロセスグループとフォアグランドプロセス](/008.md)

## ライセンス
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.ja"><img alt="クリエイティブ・コモンズ・ライセンス" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/88x31.png" /></a>

この 作品 は <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.ja">クリエイティブ・コモンズ 表示 - 継承 3.0 非移植 ライセンスの下に提供されています。</a>

## 更新履歴

### 2025年のアップデート
このプロジェクトは2025年にClaude Codeを使って令和最新版（変更当時）に更新されました。主な改善点：
- GitHub Pagesでの自動公開
- HTML生成の改善
- ビルドプロセスの最適化
- サンプルコードをRubyに統一
- よりわかりやすい内容に変更
- その他の技術的負債の解消

## サポート
この文書が役に立ったら、カンパがわりに[Amazon wishlist](https://www.amazon.co.jp/hz/wishlist/ls/155YU99M1BRGA/)からプレゼントをお待ちしています。
