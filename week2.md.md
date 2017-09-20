# 複習 node.js 基礎
* [匿名函數](https://ccckmit.gitbooks.io/javascript/content/ch4/chapter4.html)
* 回呼(callback)

# Destructing Assignment
> 為 ES6 新增的語法，可看[MDN](https://goo.gl/Vr1NJ7)上的介紹
新版寫法：
```javascript
const {app, BrowserWindows} = require('electron')
```
舊版寫法：
```javascript
const electron = require('electron')
const app = electron.app
const BrowserWindows = electron.BrowserWindow
```

# 雜記
* 使用 electron.js 製作的網頁需儲存為 UTF-8 編碼
* `process.versions.node` 顯示 node 版本資訊