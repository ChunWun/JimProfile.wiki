第一次開發 react網頁，遇到的問題不少

這是記錄我在開發這個網頁時遇到的問題，以及當時的解決方法

這些解法或許不是正解，但當時完成我想要的效果


***


### url path problem
開發中遇到相對路徑 與 絕對路徑問題

* 案例:
在開發中使用 相對路徑可引入圖檔，但在build出檔案後置網頁上卻要使用絕對路徑才能抓到圖檔

![image](https://user-images.githubusercontent.com/94582200/167572867-8b695e40-b337-4de0-aa93-1506bb916dcb.png)


* 解法:
應是設定未完整
在 `tsconfig.json` 中加入 include type

![image](https://user-images.githubusercontent.com/94582200/167573426-a500afb3-427d-44ae-b819-7b08e87b460b.png)

之後新增 `css.d.ts` 檔案 並打入以下

![image](https://user-images.githubusercontent.com/94582200/167573601-75346f7b-ca98-48b2-9d2c-17e6baa93358.png)


***


### JSX 與 FC
開發中想用 map 的方式去取用不同引數該顯示的頁面，遇到FC 不能使用在 FC return 中顯示內容

* 案例:
想在此處從 yearMap取得頁面顯示

![image](https://user-images.githubusercontent.com/94582200/167575556-bef4152c-8e70-4c53-a91b-2af4c83d9a2d.png)
![image](https://user-images.githubusercontent.com/94582200/167575725-7a3ee6e1-7c7f-4610-b80a-738f8bb79acd.png)

* 解法:
應是 FC 本身為函式，應使用JSX本身物件的性質 在map裡做取用

![image](https://user-images.githubusercontent.com/94582200/167576038-71b23cbf-939e-4d38-903c-e48042942b8e.png)
