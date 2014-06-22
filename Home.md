## We will say Goodbye Android Browser!

ChromeTrigger.js は、Android Browser で開いているページを Chrome Browser で開き直す機能を提供します。

![](http://gyazo.com/488a27d994207bd1fb2ea956fa4bd371.png)

## Overview

ChromeTrigger.js は、Mobile Web Application(WebGame) のページに埋め込んで使用する JavaScript ライブラリです。  

1. ChromeTrigger.js を組み込んだページを Android Browser で開くと、Android OS の Intent 画面によく似たダイアログを表示します。
2. Chrome を選択し、`常時(Always)` または `1回のみ(Once)` を選択すると、Chrome で指定された URL を開きます。
    - Chrome がインストールされている環境なら Chrome で開きます。
    - Chrome がインストールされていない環境なら Google Play の Chrome ダウンロード画面を表示します。
    - Chrome が無効化されている環境なら Google Play の Chrome 有効化ボタン付きの画面を表示します。
        - Google Play 上で `有効にする` → `開く` と、有効化された Chrome で URL を開くことができます。
3. Chrome で `常時(Always)` を選択した場合は、次回からダイアログを表示せず、自動的に Chrome にリダイレクトします。
    - `Always` の設定は [クリア](https://github.com/uupaa/ChromeTrigger.js/wiki/ChromeTrigger#chrometriggerresetsettings) できます。

![](http://gyazo.com/594e758ac8b3f2315da1b9c75d4a7891.png)

## これまでは

一度デバイスが発売されたら、ほぼ更新されることのない Android Browser の存在は、コンテンツの作成段階において、 
「この機能は Android Browser だと未実装だから…」「特定機種の Android Browser だと不具合がでるから」といった悩みを産んでいました。  
  
コンテンツの運用段階においても、
「新しいデバイス(特に新しい SoC や GPU)がでるたびに、CSS や Canvas の描画が崩れる」「新しい Android が出るたびに端末を購入し、社内で QA を走らせ、問題が無いことを確認する」といった、怯えにも似た後ろ向きの運用体制が敷かれていました。

本来は新規開発に投入すべき開発リソースが、Android Browser の非互換性の解決に浪費されており、
開発/運用コストが一定ラインから下がらない理由の多くが Android Browser の存在にあったといっても過言ではありません。

誤解を恐れずにいうと、Android Browser は、IE 6 のソレであり、非常にコストフルな存在でした。


## これからは

新規開発案件で ChromeTrigger.js を採用し、同時に Android 2.3 への対応を停止することで、Android Browser への対応はほぼ不要になります。  
今後は Mobile Safari と Chrome 対応に開発/運用リソースを集中できます。

開発段階では、

- [最新の機能](./Next-MobileWebApp-Functions)を存分に使えるようになります
- Mobile Safari と Chrome にだけ集中できるため、フロントエンドの開発時間が最大で 30% ほど削減が可能でしょう
- Polyfill ライブラリを多用せずに済みます
    - 周りくどいラッパーライブラリを使わずに、ブラウザが提供する API をそのまま利用できるようになります

運用段階では、
- 運用段階で報告される不具合の多くは、Android Browser で発生しています。不具合対策に必要なコストは最大で 40% ほどカットが可能でしょう

無駄な開発リソースをカットし、本来の開発に集中できる体制を整えましょう!

## We are waiting for your encouragement!

見事コストカットに成功し、開発が楽しくなり、帰宅時間も早くなった皆様からの奨励をお待ちしております!!

[uupaa の欲しいものリスト](http://www.amazon.co.jp/registry/wishlist/1VCRY3G5E5Q1D)

