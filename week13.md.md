# 打包 electron app(Elctron-builder)
* 不推薦上次軟體工程的作法
* 推薦使用 Electron-builder
* Electron-builder 優點 : 能夠設定自動更新
    * 官方原始專案說明(英文) : [iffy/electron-updater-example: A complete example showing how to use `electron-updater`](https://github.com/iffy/electron-updater-example)
    * 老師專案說明(中文) : [wp106a/example/97-electron-builder/updater at master · cccnqu/wp106a](https://github.com/cccnqu/wp106a/tree/master/example/97-electron-builder/updater)
    * electron-builder 會自動生成 Github 上 releases 的網頁 : [Releases · ccckmit/electron-updater-example](https://github.com/ccckmit/electron-updater-example/releases)
    * 老師專案位置 : [ccckmit/electron-updater-example: electron-updater-example](https://github.com/ccckmit/electron-updater-example)
* powershell 能用命令列"永久"設定環境變數 (cmd也能設定環境變數，但只是暫時的)
    * 另外一種設定環境變數的方式則是在控制臺

### 建議操作步驟
```
git init
git remote add origin <electron-builder-example git url>
git add -A
git commit -m 'init'
git push --force origin master
npm run publish
```

### electron-builder-example 錯誤訊息
* 重新啟動 shell / cmd/powershell 之後，環境變數才會生效。

* ~~遇到以下問題，刪除 `{user}\AppData\Local\electron-builder\cache\nsis` 下檔案即可正常執行 :~~
    * ~~來源 : [Cannot building NSIS · Issue #1181 · electron-userland/electron-builder](https://goo.gl/SHh68D)~~
    * 以下問題代表編碼錯誤，路徑名稱不能有中文
```
PS C:\Users\lin\GD\1.Class\106-1\視窗程式設計\electron-updater-example> npm run publish

> electron-updater-example@0.5.0 publish C:\Users\lin\GD\1.Class\106-1\視窗程式設計\electron-updater-example
> build -p always

electron-builder 19.48.2
No native production dependencies
Packaging for win32 x64 using electron 1.7.9 to dist\win-unpacked
⚠️  Application icon is not set, default Electron icon will be use
d
Building nsis installer (x64)
Error: C:\Users\lin\AppData\Local\electron-builder\cache\nsis\nsis-3.0.1.13\Bin\makensis.exe exited with code 1
Output:
Command line defined: "APP_ID=com.github.iffy.electronupdaterexample"
Command line defined: "APP_GUID=aecfb89c-bb8f-537d-9716-718b92b80ec9"
Command line defined: "PRODUCT_NAME=electron-updater-example"
Command line defined: "PRODUCT_FILENAME=electron-updater-example"
Command line defined: "APP_FILENAME=electron-updater-example"
Command line defined: "APP_DESCRIPTION=electron-updater example project"
Command line defined: "VERSION=0.5.0"
Command line defined: "PROJECT_DIR=C:\Users\lin\GD\1.Class\106-1\�
����{���]�p\electron-updater-example"
Command line defined: "BUILD_RESOURCES_DIR=C:\Users\lin\GD\1.Class\106-1\�����{���]�p\electron-updater-example\build"
Command line defined: "COMPANY_NAME=Matt Haggard"
Command line defined: "APP_64=C:\Users\lin\GD\1.Class\106-1\����
�{���]�p\electron-updater-example\dist\electron-updater-example
-0.5.0-x64.nsis.7z"
Command line defined: "APP_64_NAME=electron-updater-example-0.5.0-x64.nsis.7z"
Command line defined: "APP_64_HASH=7228A3D3EF874DF732C3931A750748A9A0FE5576D4A50B663D251663F6B0B0F0629105883657F66B02FFF1ACF13A9189C4C9F66A93BA74F6F5A11383B66DF829"
Command line defined: "COMPRESSION_METHOD=7z"
Command line defined: "ONE_CLICK"
Command line defined: "RUN_AFTER_FINISH"
Command line defined: "SHORTCUT_NAME=electron-updater-example"
Command line defined: "UNINSTALL_DISPLAY_NAME=electron-updater-example 0.5.0"
Command line defined: "COMPRESS=auto"
Command line defined: "BUILD_UNINSTALLER"
Command line defined: "UNINSTALLER_OUT_FILE=C:\Users\lin\GD\1.Class\106-1\�����{���]�p\electron-updater-example\dist\.__uninsta
ller-nsis-electron-updater-example.exe"
Processing config: C:\Users\lin\AppData\Local\electron-builder\cache\nsis\nsis-3.0.1.13\nsisconf.nsh
Processing script file: "<stdin>" (ACP)

Error output:
Bad text encoding: <stdin>:1
Error in script "<stdin>" on line 1 -- aborting creation process

    at ChildProcess.childProcess.once.code (C:\Users\lin\GD\1.Class\106-1\視窗程式設計\electron-updater-example\node_modules\builder-util\src\util.ts:220:14)
    at Object.onceWrapper (events.js:293:19)
    at emitTwo (events.js:106:13)
    at ChildProcess.emit (events.js:194:7)
    at maybeClose (internal/child_process.js:899:16)
    at Process.ChildProcess._handle.onexit (internal/child_process.js:226:5)
npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! electron-updater-example@0.5.0 publish: `build -p always`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the electron-updater-example@0.5.0 publish script.
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.

npm ERR! A complete log of this run can be found in:
npm ERR!     C:\Users\lin\AppData\Roaming\npm-cache\_logs\2017-12-06T06_58_35_810Z-debug.log
```