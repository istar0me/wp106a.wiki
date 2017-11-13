### 介紹三個 npm 常用的套件
* [gulp](https://gulpjs.com/) : 建置網站的工具
    * 能壓縮 js, css 程式碼 (`minifyCSS()`)
* [browserify](http://browserify.org) : 把 node.js 模組轉換成 web 上的
    * 前後端整合技術
    * 讓瀏覽器能使用 `require('modules')` 語法
* [babel](https://babeljs.io/) : 將 ES6 語法轉換成舊版，解決相容性的問題
* 同時推薦[博客來-Node.js模組參考手冊](http://www.books.com.tw/products/0010671565)一書(偏向工具書)

### 網頁的前端框架
> 將程式模塊化。原先 HTML, CSS, Javascript 是分散的，但透過前端框架能綁定三者成為模塊，方便重複使用。
* vue.js (阿里巴巴所開發)
* react.js (Facebook所開發)
* angular.js (Google所開發)

### browserify
* 首先安裝兩款套件
    * `npm install -g browserify`
    * `npm install uniq`
* 接著透過 browserify.js 將原始的
    * `browserify main.js -o bundle.js`
* 注意 : 不加 var 裁示全域變數

### gulp
* `npm install gulp-cli -g`
* `npm install gulp -D`
    * -D : save-dev
* `touch gulpfile.js`

# function statements v.s. function expressions
### function statements
* 不會直接回傳一個值
* 因為會 [hoisting (提升)](https://goo.gl/5z4G1o)，因此能在函數宣告前呼叫
* 範例 :

```js
// call function before declaration
console.log(`greeting_before : ${greeting()}`) // hello

// function statements
function greeting() {
    return ("hello");
}

// call function after declaration
console.log(`greeting_after : ${greeting()}`) // hello
```

### function expressions
* 輸入後能直接回傳一個值
    * 如在 console 中輸入 a = 3 時，會直接回傳 3 的值

```js
a = 3 // 此時回傳 3
```

* 函數宣告前，不能夠呼叫它
    * 範例 :

```js
// call function before declaration
console.log(`greeting_before : ${greeting()}`); // greeting is not a function

// function expression
var greeting = function () {
    return ("hello");
}

// call function after declaration
console.log(`greeting_after : ${greeting()}`); // greeing_after : hello
```

* 參考 : [[筆記] 進一步談JavaScript中函式的建立─function statements and function expressions ~ PJCHENder<br>那些沒告訴你的小細節](https://pjchender.blogspot.tw/2016/03/javascriptfunction-statements-and.html)


# Q&A
1. function scope 問題
w3school 在 [function closure](https://goo.gl/1uLw6H) 裡面寫道 :
    > Variables created without the keyword var, are always global, even if they are created inside a function.

    但寫個小程式試跑卻會發生錯誤 :
    ![](media/20171113_112410.png)
2. 處理 `git push` 出現的 `fatal: TaskCanceledException encountered.` 問題
* A : 輸入 `git config --global credential.helper wincred`
* 參考 : [git - Is there a way to skip password typing when using https:// on GitHub? - Stack Overflow](https://stackoverflow.com/questions/5343068/is-there-a-way-to-skip-password-typing-when-using-https-on-github)

# 雜記

### 如果老師有更新檔案，本機端該如何同步檔案呢？

分成三種狀況：

一、最簡單卻不建議的方法

* 刪除原先的檔案，再 clone (複製)檔案下來本機端
```
git clone https://github.com/istar0me/wp106a.git
```

二、如果當初 clone 下來的是 fork 老師的版本
1. 把檔案 pull 下來，會自動合併
```
git pull
```

三、如果當初 clone 下來的是 fork 後的 repository (不是老師的)

1. 顯示目前所有的遠端目錄
```
git remote -v
```

* 應該可看見
```
origin  https://github.com/istar0me/wp106a.git (fetch)
origin  https://github.com/istar0me/wp106a.git (push)
```

2. 新增遠端 Repository (老師版本)
```
git remote add cccnquWp106a https://github.com/cccnqu/wp106a.git
```

3. 此時確認目前追蹤的遠端清單
```
git remote -v
```

* 會發現多出兩組 upstream
```
cccnquWp106a    https://github.com/cccnqu/wp106a.git (fetch)
cccnquWp106a    https://github.com/cccnqu/wp106a.git (push)
```

4. 切換到要做更新的分支
```
git checkout <branch_name>
```
* 一般 branch_name 為 master

5. 將老師新版本的檔案拉進自己 master 分支
```
git pull cccnquWp106a master
```

6. 完成本機端的更新，此時可選擇將新版的檔案上傳到自己的 GitHub 上
```
git push origin master
```

* 參考 : [更新從 GitHub 上 fork 出來的 repository (或是同步兩個不同 server 端的 repository) | Peter Dave Hello's Blog](https://www.peterdavehello.org/2014/02/update_forked_repository/)