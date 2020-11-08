![index.png](https://i.imgur.com/BcWrz4g.png)

## 通常匯入方法
1. 下載 [PFTween.js](https://raw.githubusercontent.com/pofulu/sparkar-pftween/master/PFTween.js)，可以右鍵點擊另存新檔來下載
2. 把下載後的檔案拖曳到 Spark AR 專案中
3. 新增一個 script.js
4. 在 script 頂端匯入 `PFTween`，通常建議一起匯入 `Ease`

```js
import { PFTween, Ease } from './PFTween'
```

5. 開始使用！點[這裡](https://github.com/pofulu/sparkar-pftween/wiki/三種使用-PFTween-的方式)看三種基本使用方式


## 透過 `npm` 安裝 
如果你有使用 [webpack](https://github.com/ashleymarkfletcher/spark-ar-boilerplate) 之類的編譯工具，可以透過 `npm` 或是 `yarn` 來安裝

```sh
npm -i sparkar-pftween
```
```sh
yarn -i sparkar-pftween
```

安裝之後，匯入的 package 名稱是 `sparkar-pftween`，其餘使用方式與[通常使用方法](#通常使用方法)沒有差別

```js
import { PFTween, Ease } from './sparkar-pftween'
```
