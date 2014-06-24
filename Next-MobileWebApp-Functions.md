以下は、Mobile Safari (iOS 8) と Chrome for Android で利用可能な新機能をまとめたものです。



| Function                    | [新規](#new) | [Chrome](#chrome) | iOS7  | iOS8  | [2.3](#browser) | 4.0-4.3 | 4.4 |
|-----------------------------|------|--------|-------|-------|-------|---------|-----|
| XHR Lv2                     | ○   | ○     | ○    | ○    |       | ○      | ○  |
| ES5 Strict Mode             | ○   | ○     | ○    | ○    |       | ○      | ○  |
| TypedArray                  | ○   | ○     | ○    | ○    |       | ○      | ○  |
| CSS3 3D Transforms          | ○   | ○     | ○    | ○    |       | ○      | ○  |
| SVG in `<img>`              | ○   | ○     | ○    | ○    |       | ○      | ○  |
| Inline SVG in HTML5         | ○   | ○     | ○    | ○    |       | ○      | ○  |
| SVG fonts                   | ○   | ○     | ○    | ○    |       | ○      | ○  |
| SVG in CSS backgrounds      | ○   | ○     | ○    | ○    |       | ○      | ○  |
| `<script defer>`            | ○   | ○     | ○    | ○    |       | ○      | ○  |
| `<script async>`            | ○   | ○     | ○    | ○    |       | ○      | ○  |
| matchMedia                  | ○   | ○     | ○    | ○    |       | ○      | ○  |
| FileReader API              | ○   | ○     | ○    | ○    |       | ○      | ○  |
| CSS Repeating Gradients     | ○   | ○     | ○    | ○    |       | ○      | ○  |
| `<div contenteditable>`     | ○   | ○     | ○    | ○    |       | ○      | ○  |
| DOMTokenList                | ○   | ○     | ○    | ○    |       | ○      | ○  |
| Blob URLs                   | ○   | ○     | ○    | ○    |       | ○      | ○  |
| CSS position:fixed          | ○   | ○     | △    | △    | △    | ○      | ○  |
| File API                    | ○   | ○     | ○    | ○    |       | △      | ○  |
| Blob constructor            | ○   | ○     | ○    | ○    |       | △      | △  |
| WebFont                     | ○   | ○     | ○    | ○    |       |         | ○  |
| WebWorkers                  | ○   | ○     | ○    | ○    |       |         | ○  |
| WebSockes                   | ○   | ○     | ○    | ○    |       |         | ○  |
| SVG Filters                 | ○   | ○     | ○    | ○    |       |         | ○  |
| requestAnimationFrame       | ○   | ○     | ○    | ○    |       |         | ○  |
| Page Visibility             | ○   | ○     | ○    | ○    |       |         | ○  |
| Mutation Observer           | ○   | ○     | ○    | ○    |       |         | ○  |
| Server-sent DOM events      | ○   | ○     | ○    | ○    |       |         | ○  |
| Content-Security-Policy     | ○   | ○     | ○    | ○    |       |         | ○  |
| Channel messaging           | ○   | ○     | ○    | ○    |       |         | ○  |
| Canvas blend modes          | ○   | ○     | ○    | ○    |       |         | ○  |
| CSS calc()                  | ○   | ○     | ○    | ○    |       |         | ○  |
| `<input type="date">`       | ○   | ○     | ○    | ○    |       |         | ○  |
| `<input type="time">`       | ○   | ○     | ○    | ○    |       |         | ○  |
| `<input type="number">`     | ○   | ○     | △    | △    |       | △      | ○  |
| CSS vw vh vmin vmax         | ○   | ○     | ○    | ○    |       |         | ○  |
| `<progeess>`                | ○   | ○     | △    | △    |       |         | ○  |
| `<meter>`                   | ○   | ○     | △    | △    |       |         | ○  |
| WebP                        |      | ○     |       |       |       | ○      | ○  |
| `<template>`                | ○   | ○     |       | ○    |       |         | ○  |
| Ruby annotation             | ○   | △     | △    | △    |       | △      | △  |
| window.performance          |      | ○     |       |       |       | ○      | ○  |
| performance.timing          |      | ○     |       |       |       | ○      | ○  |
| IndexedDB                   | ○   | ○     |       | ○    |       |         | ○  |
| DeviceOrientation           | △   | △     | △    | △    |       | △      | △  |
| WebAudio API                | △   | ○     | ○    | ○    |       |         |     |
| WebGL                       | △   | ○     |       | ○    |       |         |     |
| Vibration API               | △   | ○     |       |       |       |         | ○  |
| `<img srcset>`              | △   | ○     |       | ○    |       |         |     |
| Shadow DOM                  |      | ○     |       |       |       |         | ○  |
| Promises                    | △   | ○     |       | ○    |       |         |     |
| `<input type="color">`      |      | ○     |       |       |       |         | ○  |
| performance.now()           | △   | ○     |       | ○    |       |         | ○  |
| background-blend-mode       | △   | ○     |       | ○    |       |         |     |
| Web Notifications           | △   | ○     |       | ○    |       |         | △  |
| Shared Web Workers          | △   | ○     |       | ○    |       |         |     |


- <a name="new">新規開発で利用可能な機能</a>です。Android 4.4 Browser + Chrome + iOS 7 + iOS 8 で利用可能です 
- <a name="chrome">最新の Chrome で利用可能な機能</a>です
- <a name="browser">Android 2.3 Browser で利用可能な機能</a>です


上記の表は、[can i use 機能比較表](http://caniuse.com/#compare=ios_saf+7.0-7.1,ios_saf+8,android+4.2-4.3,android+4.4,and_chr+0) を元に作成しています。

## Android 4.4 Browser について

Android 4.0〜4.3 までの Browser は Android WebKit と呼ばれるブラウザをベースとしていましたが、  
Android 4.4 の Android Browser は、Chrome WebView をベースとした WebView Application に入れ替わっています。

つまりベースとなるブラウザが異なります。


