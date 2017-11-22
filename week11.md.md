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