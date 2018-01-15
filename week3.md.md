# 雜記
* 03 timer
    * a : 完整版時間
    * b : 簡潔版時間
* 本次作業
    * 簡單版 : 碼表
        * 也可以利用`cleartimeout`
    * 複雜版 : 行事曆(到指定時間會跳出通知)

```javascript
state = (state==="stop")?"start":"stop"`
```

equivalent to
```javascript
if (state = "stop") {
    state = "start"
}
else state = "stop"
```

```javascript
var n = {
    "num0":0,
    "num1":1
}
for (i in n) {
    console.log(n[i])
}
```

### for (... of/in ...)
```js
var iterable = [94, 87];
var forOfOutput = [];
var forInOutput = [];

// for ... in ... 會取得 index 所對應的 value
for (var value of iterable) {
    forOfOutput.push(value)
}
console.log(forOfOutput)  // [94,87]

// for ... of ... 會取得 index 本身的值 ( 注意為字串 )
for (var value in iterable) {
    forInOutput.push(value)
}
console.log(forInOutput) // ['0','1']
```

### 正規表達式
* 判別一個 string 是否為網址
* 參考 : [正規表示式 Regular Expression | 就是愛程式](https://atedev.wordpress.com/2007/11/23/%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%A4%BA%E5%BC%8F-regular-expression/)
```javascript
var url = /http:\/\/[a-zA-Z0-9./]+/
// undefined
url.test('http://www.google.com')
// true
```
參數說明
```javascript
/g : global 全域比對
/i : ignore 沒區分大小寫
/m : multiline 多行比對

\d : 數字 (相等於[0-9])
\D : 非數字 (相等於[^0-9])
\s : 空白字元
\S : 非空白字元
\w : 數字、字母與底線 (相等於[a-zA-Z0-9_])
\W : 非\w
```

```javascript
<傳入值>.split(<正規表達式>)
> r.split(/\s+/)

<傳入值>.match(<正規表達式>)
> 


<正規表達式>.test(<傳入值>)
> url.test('http://google.com')
```