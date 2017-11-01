# Main v.s. Renderer Process
### 為什麼要採用 Multiple Process?
* 因為 electron.js 的架構源自 Chrominum，因此繼承 Chromium 上每個 Tab(標籤) 都是一個獨立 Process 的概念
* 優點
    * 其中一個視窗(Window)/標籤(Tab)當掉，不會影響其他視窗/標籤
    * 因為不能直接跨行程通訊，因此安全性較好

### 傳輸方向
Communication|Main|data path|Renderer
-------------|----|---------|--------
Remote       |    |    ->   |
IPC          |    |   <->   |

* 箭頭所指的方向代表資料能傳輸的方向
* Remote : Renderer 能提取 Main Process 的內容
    * `const { Menu, dialog } = require('electron').remote`
    > 上面這行程式碼出現在 Editor.js(Renderer Process) 中，代表若要在 Renderer Process 中使用 dialog 與 Menu API，需透過 remote 方法居中協調處理
* IPC(Interprocess Communication) : 雙向都能提取

### 常用 API 區分
![](media/1--zqAENneDn62xAKmrPTqnA.png)

* Main Process
    * BrowserWindow
    * dialog (showOpenDialog, showSaveDialog, etc.)
    * Menu (File, Edit, View, Window, Help, 也能夠自訂)
* Renderer Process
    * remote
    * webFrame (可當作載入 HTML 頁面)

> 這邊特別釐清 BrowserWindow(紅) 與 webFrame(綠)

![](media/20171101_232504.png)
* BrowserWindow 代表一整個視窗(紅)
* webFrame 代表視窗內載入的框架(綠)，通常會在此放入網頁內容
* 如果沒有載入 webFrame，則上圖將全部都是 BrowserWindow

# 雜記
* 範例之後再看，現在主要要開始寫 project
* 這學期至少要有一個專案，最好要有兩個(期中+期末)，或者是期中(簡易)+期末(進階)
* project 不限於一定要用 electron，也可用 QT, PhoneGap 等等
* 也可多人合作，但建議開一個新的專案
* code mirror : web 版編輯器
* [gfm : Github flavored markdown](https://goo.gl/oFpHoI)
* 注意 remote 為行程間通訊，須小心使用
    * (O) Renderer 取 Main
    * (X) Main 取 Renderer (需要改採IPC)
    * (哪邊需要小心?)
    * 可參閱 : [deep.md · cccnqu/wp106a Wiki](https://github.com/cccnqu/wp106a/wiki/deep.md)
