## Namespace

## Namespace

ChromeTrigger オブジェクトは、WebModule 名前空間以下に配置(`WebModule.ChromeTrigger`)されています。  

ChromeTrigger.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
ChromeTrigger オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。




## API


## ChromeTrigger.ready

ChromeTrigger.ready(callback:Function):void は、window.onload イベントで callback() を呼び出します。

画面の幅や高さが変化している途中に ChromeTrigger.open を使用するとダイアログが画面の中心に表示されないケースがありえます。  
そのような場合は、window.onload イベントを補足し、画面サイズが安定するまで待ってから ChromeTrigger.open を使用してください。

```js
function ChromeTrigger_ready(callback) { // @arg Function - callback():void
    if (document.readyState === "complete") {
        callback();
    } else {
        global.addEventListener("load", callback);
    }
}
```


## ChromeTrigger.open

ChromeTrigger.open(param:Object, callback:Function):void は、Chrome と Android Browser を選択する Intent Dialog を表示します。

ユーザが Chrome のアイコンを選択し、Always または Once をクリックすると param.url で指定された URL を Chrome で開きます。  
Chrome を選択し Always でクリックした場合は、次回からアイコン選択画面をスキップして、直接リダイレクト画面を表示します。

param.redirect = true を指定することで、アイコン選択ダイアログを表示せず、問答無用で Chrome にリダイレクトすることも可能です。

ユーザが Android Browser アイコンを選択し、 Always または Once をクリックした場合は、ダイアログを閉じ callback(always:Boolean) をコールバックします。Always ボタンをクリックした場合は always が true になります。

[使用例](./Example) を参照してください。

| param  |    |
|--------|----|
| param.url = location.href | Chrome で開く URL を指定します |
| param.lang = navigator.language | ダイアログで使用する言語を指定します。"en" または "ja" が指定できます |
| param.delay = 2000 | リダイレクト画面の表示時間を指定します |
| param.icons = <br />["./chrome.png", "./browser.png"] | アイコンの画像ファイルを指定します。<br />DataURI も指定できます |
| param.redirect = false | アイコン選択ダイアログを表示せず、直接 Chrome にリダイレクトします |

```js
function ChromeTrigger_open(param,      // @arg Object = null - { url, lang, delay, icons, redirect }
                            callback) { // @arg Function = null - browser selected callback(always:Boolean):void
                                        // @param.url URLString = location.href - intent url.
                                        // @param.lang String = navigator.language - content language. "en", "ja"
                                        // @param.delay Integer = 2000 - redirect dialog auto close time (unit: ms)
                                        // @param.icons URLStringArray = ["./chrome.png", "./browser.png"] - 64 x 64 png icon url.
                                        // @param.redirect Boolean = false - open redirect dialog
//{@dev
    $valid($type(param,    "Object|omit"),   ChromeTrigger_open, "param");
    $valid($type(callback, "Function|omit"), ChromeTrigger_open, "callback");
    $valid($keys(param,    "url|lang|delay|icons|redirect"), ChromeTrigger_open, "param");
//}@dev

    param = param || {};

    var url      = param["url"] || location.href;
    var lang     = param["lang"] || global["navigator"]["language"];
    var delay    = "delay" in param ? param["delay"] : 2000;
    var icons    = param["icons"] || ["./chrome.png", "./browser.png"];
    var redirect = param["redirect"] || false;

    if ( _getAlwaysSetting() ) {
        redirect = true;
    }

    lang = lang.split("-", 1)[0];
    if ( !/en|ja/.test(lang) ) {
        lang = "en";
    }

    var dialog = new IntentDialog(lang, _handleClickEvent);

    dialog["setItem"](0, icons[0], { "en": "Chrome",  "ja": "Chrome"   }, "com.android.chrome");
    dialog["setItem"](1, icons[1], { "en": "Browser", "ja": "ブラウザ" }, "");

    if (redirect) {
        dialog["setCaption"]({
            "en": "Redirect to Google Chrome...",
            "ja": "Google Chrome で開きます..."
        }).open(true);

        setTimeout(function() {
            dialog["close"]()["jump"](0, url);
        }, delay);
    } else {
        dialog["open"]();
    }

    function _handleClickEvent(event) {
        var id = event["id"];

        switch (id) {
        case 0: break; // chrome icon clicked
        case 1: break; // browser icon clicked
        case 100: // always button clicked
        case 101: // once button clicked
            var always = id === 100;
            var selectedIcon = dialog["selected"]();

            if (selectedIcon >= 0) {
                dialog["close"]();

                if (selectedIcon === 0) {
                    if (always) { // always -> save settings
                        _saveAlwaysSetting();
                    }
                    dialog["jump"](0, url);
                } else {
                    if (callback) {
                        callback(always); // browser selected callback
                    }
                }
            }
        }
    }
}
```

## ChromeTrigger.resetAlwaysSetting

ChromeTrigger.resetAlwaysSetting():void は、Always 設定をクリアします。

```js
function ChromeTrigger_resetAlwaysSetting() {
    delete _storage[LOCAL_STORAGE_KEY];
}
```