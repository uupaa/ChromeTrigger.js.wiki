## Namespace

ChromeTrigger exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)


## API

- [new ChromeTrigger](#new-chrometrigger) - create a new ChromeTrigger instance.
- [ChromeTrigger#open](#chrometriggerprototypeopen) - open intent dialob.
- [ChromeTrigger#reset](#chrometriggerprototypereset) - reset always setting.

## new ChromeTrigger

new ChromeTrigger(**appName1**:AppNameString = "AOSP",
                  **appName2**:AppNameString = "CHROME",
                  **lang**:LangString = "en",
                  **assets**:AssetsDirString = "./",
                  **redirectURL**:URLString = location.href,
                  **id**:IDString = location.hostname) は 新しいインスタンスを生成し返します。

- **appName1** と **appName2** には、"AOSP", "CHROME", "APP" のいずれかを指定可能です

| appName    |              |
|------------|--------------|
| "AOSP"     | AOSP Stock browser を選択可能にします |
| "CHROME"   | Chrome browser を選択可能にします |
| "APP"      | ユーザ独自のApp(Google Play に登録済みのApp)を選択可能にします |

```js
new ChromeTrigger("CHROME", "APP").open(); // Chrome と ユーザApp を選択するダイアログを表示します
```

```js
new ChromeTrigger("AOSP", "CHROME").open(function() { // AOSP と Chrome を選択するダイアログを表示します
    // AOSP Selected
});
```

- lang には言語を指定します
- assets にはアセットディレクトリを指定します
- redirectURL には Chrome や App を指定した際に飛ぶリダイレクト先のURLを指定します。

```js
var ua = new UserAgent();
var assetsDir = "/assets";

if (ua.AOSP) {
    var trigger = new ChromeTrigger("CHROME", "APP", ua.LANGUAGE, assetsDir);

    trigger.open();
} else {
    _bootStrap();
}

function _bootStrap() {
    ...
}
```

## ChromeTrigger.prototype.open

ChromeTrigger#open(**callback**:Function = null):void は、Chrome と Android Browser を選択する Intent Dialog を表示します。

ユーザが AOSP, Chrome, App のいずれかのアイコンを選択し、Always または Once をクリックすると redirectURL で指定された URL にリダイレクトリします(**callback**は呼ばれません)。  
Chrome または App を選択し Always でクリックした場合は、次回から Intent Dialog をスキップして、直接リダイレクト画面を表示します。

ユーザが AOSP アイコンを選択し、 Always または Once をクリックした場合は、ダイアログを閉じ **callback**(always:Boolean) をコールバックします。Always ボタンをクリックした場合は always が true になります。

## ChromeTrigger.prototype.reset

ChromeTrigger#reset():void は、Always 設定をクリアします。
