
## Namespace

ChromeTrigger exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)


## API

- [new ChromeTrigger](#new-chrometrigger) - create a new ChromeTrigger instance.
- [ChromeTrigger#open](#chrometriggerprototypeopen) - open intent dialob.
- [ChromeTrigger#reset](#chrometriggerprototypereset) - reset always setting.

## new ChromeTrigger

new ChromeTrigger(**useApp**:Boolean = false,
                  **assets**:AssetsDirString = "../assets",
                  **lang**:LangString = "en",
                  **redirectURL**:URLString = location.href,
                  **serviceName**:String = location.hostname) は 新しいインスタンスを生成し返します。

- useApp が false なら、AOSP Stock browser と Chrome を選択するモードになります。true なら Chrome と App を選択するモードになります
    - 独自の App アイコンを使用する場合は、64 x 64 の透過png を assets/app.png に上書きしてください

    ```js
    var useApp = true;
    new ChromeTrigger(useApp).open(); // Chrome と App を選択するダイアログを表示します
    ```
    - ![](https://gyazo.com/f2a47bac0e70c499d3718f72ea4a8fee.png)



    ```js
    var useApp = false;
    new ChromeTrigger(useApp).open(function() { // AOSP と Chrome を選択するダイアログを表示します
        // AOSP Selected
    });
    ```
    - ![](https://gyazo.com/f2549b645a83f0781797dd6dd8e3b56b.png)

- assets にはアセットディレクトリへのパスを指定します
- lang には言語を指定します。"en" や "ja" などの文字列を指定します
- redirectURL には Chrome や App を指定した際のリダイレクトURLを指定します

```js
var ua = new UserAgent();
var useApp = true;
var assetsDir = "../assets";

if (ua.AOSP) {
    var trigger = new ChromeTrigger(useApp, ua.LANGUAGE, assetsDir);

    trigger.open();
} else {
    _bootStrap();
}

function _bootStrap() {
    ...
}
```

## ChromeTrigger.prototype.open

ChromeTrigger#open(**callback**:Function = null):void は Intent Dialog を表示します。

- ユーザが Chrome, App を選択し、Always または Once をクリックすると redirectURL で指定された URL にリダイレクトします。この場合 **callback**は呼ばれません
    - Always をクリックした場合は、次回から Intent Dialog をスキップして、直接リダイレクト画面を表示します
- ユーザが AOSP を選択し、Always または Once をクリックするとリダイレクトはせず **callback** を呼びます


## ChromeTrigger.prototype.reset

ChromeTrigger#reset():void は、Always 設定をクリアします。


