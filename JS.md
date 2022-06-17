### 概論

JavaScript 是個跨平台、物件導向、弱型的腳本語言。作為獨立語言並不實用，製作目的是為了能簡單嵌入其他產品和應用程式（例如：網頁瀏覽器）而設計。
JavaScript 包含了物件的核心集合（例如: Array、 Date、 Math）及語言成份的核心集合（例如：運算子、控制結構、敘述）。

#### 完整的JavaScript包括：

*ECMAScript，描述了該語言的語法和基本物件<br>
*文件物件模型（[DOM](https://zh.wikipedia.org/wiki/DOM)），描述處理網頁內容的方法和介面<br>
*瀏覽器物件模型（[BOM](https://zh.wikipedia.org/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%AF%B9%E8%B1%A1%E6%A8%A1%E5%9E%8B)），描述與瀏覽器進行互動的方法和介面<br>

#### 基本特點：

*是一種解釋性程式語言（代碼不進行預編譯）。<br>
*主要用來向HTML頁面添加互動行為。<br>
*可以直接嵌入HTML頁面，但寫成單獨的js檔案有利於結構和行為的分離。<br>

#### 常用來完成：

*嵌入動態文字於HTML頁面<br>
*對瀏覽器事件作出回應<br>
*讀寫HTML元素<br>
*在資料被提交到伺服器之前驗證資料<br>
*檢測訪客的瀏覽器資訊<br>
*控制[cookie](https://zh.wikipedia.org/wiki/Cookie)，包括建立和修改等<br>


#### 執行時環境
JavaScript通常依賴於執行時環境（例如[瀏覽器](https://zh.wikipedia.org/wiki/%E7%BD%91%E9%A1%B5%E6%B5%8F%E8%A7%88%E5%99%A8)）來提供物件和方法，指令碼可以透過這些物件和方法與環境（例如網頁[DOM](https://zh.wikipedia.org/wiki/%E6%96%87%E6%A1%A3%E5%AF%B9%E8%B1%A1%E6%A8%A1%E5%9E%8B)）進行互動。它還依賴於執行時環境來提供包含/匯入指令碼（例如[HTML](https://zh.wikipedia.org/wiki/HTML)的<script>元素）的功能。
JavaScript通常依賴於執行時環境（例如[瀏覽器](https://zh.wikipedia.org/wiki/%E7%BD%91%E9%A1%B5%E6%B5%8F%E8%A7%88%E5%99%A8)）來提供物件和方法，指令碼可以透過這些物件和方法與環境（例如網頁[DOM](https://zh.wikipedia.org/wiki/%E6%96%87%E6%A1%A3%E5%AF%B9%E8%B1%A1%E6%A8%A1%E5%9E%8B)）進行互動。它還依賴於執行時環境來提供包含/匯入指令碼（例如[HTML](https://zh.wikipedia.org/wiki/HTML)的<script>元素）的功能。

<hr>

### 上課聽過的內容:

js一般的變數有var 和 let <br>
var 任何都可以宣告<br>
很多跟c一樣<br>
countinue:回到迴圈開頭繼續下一個<br>

#### 函數
class :<br>
`class k(n) { `<br>
`constructor(n) { `<br>
`this.n
}`<br>
`console.log( this.n ); `<br>

function :<br>
`function k(n) { `<br>
`this.n= n; }`<br>
`k.prototype.sayHi = function() { `v
`console.log( this.n ); }`<br>

#### 物件導向:
取出索引值:<br>
> `var 物件={條件1: a, 條件2: b}`<br>
> `物件.條件1=>a = 物件['條件1']=>a`<br>




<hr>

### 參考資料:
> https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Guide/Introduction<br>
> https://zh.wikipedia.org/zh-tw/JavaScript<br>