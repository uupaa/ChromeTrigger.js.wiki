## We will say Goodbye Android Browser!

ChromeTrigger.js は、Android Browser で開いているページを Chrome Browser で開き直す機能を提供します。

![](http://gyazo.com/488a27d994207bd1fb2ea956fa4bd371.png)

## Overview

ChromeTrigger.js は、Mobile Web Application(WebGame) のページに埋め込んで使用する JavaScript ライブラリです。  

1. ChromeTrigger.js を組み込んだページを Android Browser で開くと、Android OS の Intent 画面によく似たダイアログを表示します。
2. Chrome を選択し、`常時(Always)` または `1回のみ(Once)` を選択すると、指定された URL を Chrome で開きます。
    - Chrome が未インストールなら Google Play の Chrome ダウンロード画面を表示します。
    - Chrome が無効化されている場合は Chrome を有効化する画面を表示します。
        - Google Play 上で `有効にする` → `開く` を選択すると URL を Chrome で開きます。
3. Chrome で `常時(Always)` を選択した場合は、次回からダイアログを表示せず、自動的に Chrome にリダイレクトします。
    - `Always` の設定は [クリア](https://github.com/uupaa/ChromeTrigger.js/wiki/ChromeTrigger#chrometriggerresetsettings) できます。
4. Android Browser を選択した場合は、ダイアログを閉じます(特になにもしません)。

![](http://gyazo.com/594e758ac8b3f2315da1b9c75d4a7891.png)

## これまでは

一度デバイスが発売されたら、ほぼ更新されることのない Android Browser の存在は、コンテンツの作成段階において、 
「この機能は Android Browser だと未実装だから…」「特定機種の Android Browser だと不具合がでるから」といった悩みを産んでいました。  
  
コンテンツの運用段階においても、
「新しいデバイスがリリースされる度に購入し、描画の不具合を確認する QA を社内で走らせる」「問題があれば、作業を全てストップしてブラウザの不具合に対応する」といった、いつ終わるともわからない後ろ向きの運用体制が求められていました。

本来は新規開発に投入すべき開発リソースが、Android Browser の非互換性問題の解決に浪費されており、
開発/運用コストが一定ラインから下がらない理由の多くが Android Browser の存在にあったといっても過言ではありません。

誤解を恐れずにいうと、Android Browser は IE 6 と非常によく似た性質をもった、Mobile Web Application の開発にブレーキを踏み続ける、ただただ邪魔な存在でした。


## これからは

新規開発案件では

- ChromeTrigger.js の方法を取り入れる
- Android Browser 対応は止める
- Android 2.3 以下は切り捨てる

ことで開発/運用リソースを最大化できます。


開発段階では、

- [最新の機能](./Next-MobileWebApp-Functions)を存分に使えるようになります
- Mobile Safari と Chrome にだけ集中できるため、フロントエンドの開発時間が最大で 30% ほど削減できるでしょう
- Polyfill ライブラリを多用せずに済みます
    - 生のAPIをそのまま使うことで、バージョン依存やブラックボックスを減らし、以前よりも見通しの良い開発ができます。

といったメリットがあるでしょうし、

運用段階では、
- 運用段階で報告される不具合の多くは、Android Browser で発生しています。不具合対策に必要なコストと時間は最大で 50% ほど削減できるでしょう

といったメリットがあるでしょう。

これまでの無駄なやり方を捨て、コアな部分に集中できる体制を整えましょう!

## We are waiting for your encouragement!

開発が楽に、帰宅が早くなり、コスト削減に成功した皆様からの奨励をお待ちしております!!

[uupaa の欲しいものリスト](http://www.amazon.co.jp/registry/wishlist/1VCRY3G5E5Q1D)
