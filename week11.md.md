### ngrok
* [怎麼將內網的 localhost 讓外面的人都看得到呢？用用 ngrok 吧！ - Startup Incubator Asia](https://tenten.co/blog/how-to-use-ngrok-to-connect-your-localhost/)
* `ngrok http <port_number>`
    * 例 : 如果有 `localhost:3000`，則輸入 `ngrok http 3000`
    * `localhost` 等價於 `127.0.0.1`、`localhost:3000/index.html` 等價於 `127.0.0.1:3000/index.html` (還是要加port number)
* 老師範例檔 : https://goo.gl/LG1dyg
* 安裝 + 測試過程 :
    1. 安裝 express, express-static, ngrok
        * `npm install express -g`
        * `npm install express-static -g`
        * `npm install ngrok -g`
    2. 切換到指定資料夾，打開 Server
        * `node staticServer.js`
    3. 開啟 ngrok
        * `ngrok http 3000`

### IaaS v.s. PaaS
* IaaS (Infrastructure as a Service)
    * Linode
    * DigitalOcean
    * Amazon EC2
    * Cloud9 (c9.io)
* PaaS (Platform as a Service)
    * Heroku
    * Amazon AWS
    * Google Cloud

# Q&A
* Q: 當執行 server 時遇到以下錯誤 :
```
C:\Users\lin\GD\1.Class\106-1\視窗程式設計\wp106a\code\nodejs\server\express>node staticServer.js
events.js:163
      throw er; // Unhandled 'error' event
      ^

Error: listen EADDRINUSE :::3000
    at Object.exports._errnoException (util.js:1050:11)
    at exports._exceptionWithHostPort (util.js:1073:20)
    at Server.setupListenHandle [as _listen2] (net.js:1263:14)
    at listenInCluster (net.js:1304:12)
    at Server.listen (net.js:1402:7)
    at Function.listen (C:\Users\lin\GD\1.Class\106-1\視窗程式設計\wp106a\code\nodejs\server\express\node_modules\express\lib\application.js:618:24)
    at Object.<anonymous> (C:\Users\lin\GD\1.Class\106-1\視窗程式設計\wp106a\code\nodejs\server\express\staticServer.js:8:20)
    at Module._compile (module.js:571:32)
    at Object.Module._extensions..js (module.js:580:10)
    at Module.load (module.js:488:32)
```
* A: 代表原先的 Server 沒有關閉，因此 3000 port 目前使用中
* 因此可以到開 Server 的終端機按下 Ctrl + C，或者是透過以下指令檢查並強制關閉 :
    * `netstat -aon | findstr 3000`
        ```
        TCP    0.0.0.0:3000           0.0.0.0:0              LISTENING       18312
        TCP    127.0.0.1:3000         127.0.0.1:13993        ESTABLISHED     18312
        TCP    127.0.0.1:13993        127.0.0.1:3000         ESTABLISHED     11516
        TCP    [::]:3000              [::]:0                 LISTENING       18312
        ```
    * `taskkill /f -pid <上面的pid>`，這邊是 `taskkill /f -pid 18312`
        ```
        成功: 處理程序 PID 18312 已經終止了。
        ```
    * 參考 : [我尝试第一个例子，但是遇到了错误：events.js:160 throw er; // Unhandled 'error' event · Issue #21 · weexteam/article](https://github.com/weexteam/article/issues/21#issuecomment-227338190)
    * If you want to install something that you want to get at with require(), don't install it globally (-g).
        * 來源 : [Cannot find module when installed globally · Issue #3865 · nodejs/node](https://github.com/nodejs/node/issues/3865#issuecomment-157188548)
