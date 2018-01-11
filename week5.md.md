### hoisting
var 會自動提升到區塊的最前面，造成後宣告先使用
```js
var file = dialog.showOpenDialog(
      function (fileName) {
        if(fileName === undefined){
            alert("No file selected")
            return
        }
        var filePath = document.getElementById('filePath') 
```
等同於
```js
var file = dialog.showOpenDialog(
      function (fileName) {
        var filePath = document.getElementById('filePath') 
        if(fileName === undefined){
            alert("No file selected")
            return
        }
```

ES6 Destructing
* [變量的解構賦值|ECMAScript 6 入門](http://es6.ruanyifeng.com/#docs/destructuring)
```js
const { dialog } = require('electron').remote
// 相等於 const dialog = require('electron').remote.dialog
```

* vw : 將螢幕寬度切成 100 等分，1vw代表其中的一等分
    * Relative to 1% of the width of the viewport*
    * `width:80vw`
* vh : 將螢幕高度切成 100 等分，1vh代表其中的一等分
    * Relative to 1% of the height of the viewport*
    * `height:80vh`
* em : 一個字元大小乘以倍數
    * Relative to the font-size of the element (2em means 2 times the size of the current font)
    * `height:2em`

### remote
> The remote module provides a simple way to do inter-process communication (IPC) between the renderer process (web page) and the main process.
* electron 分成 2 個部分 :
    * main process(webpage)
        * function like : dialog, menu...
    * render process

# 作業(06-editor)
* 開新檔案
* 關閉檔案
* 另存新檔

* 可讓視窗關閉
    * label : 顯示的文字
    * role : 執行的動作
```js
{label:'exit', role:'close'}
```
