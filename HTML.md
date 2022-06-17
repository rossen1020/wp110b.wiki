# HTML 

文檔開頭 :`<!DOCTYPE html>`<br>
用來聲明表示文檔類型, 讓網頁顯示正確

以  開頭:`<html>`<br>
    結尾:`</html>`<br>
 `<body>和之間</body>`為文檔的可見部分<br>


＞＞https://www.w3schools.com/html/html_basic.asp

元素是從<開頭標記>到</結束標記>的所有內容<br>
即使沒有結束標記，某些 HTML 元素也會正確顯示, 但不可以依賴, 容易出錯!
有些像`<br>`這樣沒有內容的元素稱為空元素, 而空元素沒有結束標籤！

********
### head

`<head>`位於`<html>標籤和<body>標籤`之間<br>
通常定義文檔標題、字符、樣式、腳本和其他元信息<br>
可放在`<head>`裡的有：`<title>、<style>、 <meta>、<link>、<script>和<base>`<br>

＞＞https://www.w3schools.com/html/html_head.asp

********
### meta

為輔助性標籤,不會顯示在頁面<br>
通常用於:<br>

1.定義使用的字符集<br>
`ex:
	<meta charset="UTF-8">`<br>
2.為搜索引擎定義關鍵字:name="keywords"<br>
3.定義您的網頁的描述:name="description" <br>
4.定義頁面的作者:name="author"<br>
5.根據設置的時間刷新一次文檔:http-equiv="refresh"<br>
`ex:
	<meta name/http-equiv="--功能--" content="--內容--">`<br>
6.設置視窗頁面大小,使在不同設備能適當的瀏覽:name="viewport"<br>
	`<meta name="viewport" content="width=device-width, initial-scale=1.0">`<br>
width=device-width : 因設備而異,頁面的寬度以跟隨設備的屏幕寬度（這將）<br>
initial-scale=1.0 : 部分設置瀏覽器首次加載頁面時的初始縮放級別<br>

>>https://www.w3schools.com/tags/tag_meta.asp

********
### 標題

標題是用`<h1>到<h6>`定義<br>
`<h1>`　為重要標題, 字體最大; `<h6>`為最不重要標題, 字體最小<br>
標題都有一個默認大小值, 但可用style調整大小<br>

	`ex: <h1 style="font-size：__大小__px；">___文字___</h1>`

＞＞https://www.w3schools.com/html/html_headings.asp

*********

`<p>`是用來分開段落的, 不管`<P>或<p>`都可用, 不分大小寫, 如果在代碼中添加額外的空格或額外的行<br> 
　　　在頁面顯示時，瀏覽器會自動刪除任何多餘的空格和行<br>

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_paragraphs1
＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_paragraphs2

`<br>`是換行鍵, 沒有結束標籤

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_paragraphs

`<hr>`為主題分隔線, 顯示方式最常為水平線

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_headings_hr

`<pre>`會保留打在程式裡的文字排版

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_pre

`<q>`插入引號 " "

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_formatting_q

`<blockquote>`可標示資料來源，只在編碼裡出現，頁面看不見，瀏覽器常用<br> 
	`ex：<p><blockquote cite="___連結___">___文字___</p>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_formatting_blockquote

*********
### 連結：

`<a>`是用來放文字鏈接的, 用`href" "`來指向網路頁面<br> 
	`ex: <a href="___連結___"></a>`

＞＞https://www.w3schools.com/html/html_links.asp

可在連結後加入target屬性，它指定打開鏈接文檔的位置<br> 
	`ex：<a href="___連結___"　target=＂___位置___＂></a>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_links_target

絕對 URL（完整的網址）<br> 
相對 URL（指定本地鏈接）：只能用在同一網站內頁面的鏈接<br> 

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_links

`<img src="__圖片__.jpg">`		：表示“__圖片__.jpg”文件與當前頁面位於同一文件夾中<br> 
`<img src="__資料夾名__/__圖片__.jpg">`	：表示“__圖片__.jpg”文件位於當前文件夾中的images文件夾中<br> 
`<img src="/__資料夾名__/__圖片__.jpg">`：表示“__圖片__.jpg”文件位於當前網頁根目錄下的 images 文件夾中<br> 
`<img src="../__圖片__.jpg">`		：表示“__圖片__.jpg”文件位於當前文件夾的上一級文件夾中

＞＞https://www.w3schools.com/html/html_filepaths.asp

位置：<br>
_self：默認。在單擊時在同一窗口/選項卡中打開文檔<br>
_blank：在新窗口或選項卡中打開文檔<br>
_top： 在整個窗口中打開文檔<br>

#### 按鈕：
要將按鈕用作鏈接，可這樣做：<br> 
	`ex：<button onclick="location.href='___連結___'">___文字___</button>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_links_button_element

********
### 圖像

`<img>`表示圖像，只包含屬性，沒有結束標籤。

＞＞https://www.w3schools.com/html/html_images.asp

`<img>`標籤有兩個必需的屬性：<br>
１．src :文件網址, 指定要顯示的圖像的路徑

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_alt_chania
 
２．alt : 圖像的替代文字, 可再連接速度慢或src屬性錯誤時, 說明圖片資訊<br>
　　width和height表示寬和高 <br>
	`ex: <img src="___圖片網址___"  alt="___ 圖片文字___">`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_wrongname

將`<img>` 標籤放在標籤`<a>`內，圖像可用作鏈接傳送按鈕<br>
	`ex：<a href="___連結___">
	　　　<img src="___圖片資訊___"  alt="___ 圖片文字___">
	　　</a>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_link

********
#### map

`<map>`具有可點擊區域的圖像

`<area>`標示指定<map>的圖像有一個或多個可點擊的區域

在`<img>`添加一個 usemap，可指向目標圖片<br>
	`ex：<img src="___圖片資訊___"  alt="___ 圖片文字___"　usemap="#__圖片名__">`<br>
再以`<map name="__圖片名__">及<area>`標示在圖片上要點擊的區域<br>
	`ex：<area shape="___形狀___="___座標位置___"　 href="___要轉的圖片網址___">`

＞＞https://www.w3schools.com/html/html_images_imagemap.asp

#### 形狀：
rect- 定義一個矩形區域<br>
＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_map3

circle- 定義一個圓形區域<br>
＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_map4

poly- 定義一個多邊形區域<br>
＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_map_croissant

default- 定義整個區域

*******
### 背景圖像

在文章背景裡添加圖像：<br>
	`ex：<p style="background-image: url(　'___連結___'　);">`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_background3

在整個頁面背景裡添加圖像：<br>
	`ex：<style>
	　　body {
  	　　　background-image: url(　'___連結___'　);
	　　　}
	　　</style>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_background5

#### 背景重複：
如果背景圖像小於頁面，圖像將在水平和垂直方向上重複，直到到達元素的末尾

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_background6

為了避免背景圖像重複出現，要將background-repeat設置為no-repeat：<br>
	`ex：<style>
	　　body {
  		background-image: url('example_img_girl.jpg');
  		background-repeat: no-repeat;
	　　}
	　　</style>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_background6_1

#### 背景封面：
如果希望背景圖片覆蓋整個元素，可以設置background-size: cover：<br>
	`ex：<style>
	　　body {
  		background-image: url('___圖片網址___');
 		background-repeat: no-repeat;
  		background-attachment: fixed;
  		background-size: cover;
	　　}
	　　</style>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_background7

#### 背景拉伸：
如果您希望背景圖像拉伸以適合整個頁面，可以設置background-size: 100% 100%<br>
	`ex：<style>
	　　body {
 		 background-image: url('___圖片網址___');
  		background-repeat: no-repeat;
  		background-attachment: fixed;
  		background-size: 100% 100%;
	　　}
	　　</style>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_background8

*******
### picture-source

`<picture>`可包含一個或多個元素，ex : `<source>，<img>`

＞＞https://www.w3schools.com/html/html_images_picture.asp

`<source>`可引用不同的圖像，利用　media　為不同的屏幕尺寸顯示不同的圖像：<br>
	`ex：<source media="(min-width:__大小__px )" 　srcset="___圖片網址___">`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_picture1

`<source>`具直接讀取第一個元素的特性，如果在相同規定下會只讀取第一個圖片並忽略下行任何`<source>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_picture_format

*******
### style

style 用於向元素添加樣式, 可改變顏色、字體、大小...<br>
	`ex: <p style="___要改變的___ ; "`<br>
<br>
１．width：寬度；height：高度<br>
	`ex: <img src="___圖片網址___"  alt="___ 圖片文字___"　
	　　style="width:__大小__px;height:__大小__px;">`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_images_size

color : 改變文字顏色；<br>
background-color：改變背景顏色；<br>
寫在`<html>`裡，會改變整個頁面背景，寫在`＜h1>或<p>`裡，將會改變文字條顏色<br>
font-size：改變大小；<br>
font-family：改變字體<br>
text-align：文字對齊方式<br>

＞＞https://www.w3schools.com/html/html_styles.asp

********

### 格式化元素

＞＞https://www.w3schools.com/html/html_formatting.asp

`<b>`：粗體文字<br>
`<strong>`：重要文字<br>
`<i>`：斜體文字<br>
`<em>`：強調文字<br>
`<mark>`：標記文本<br>
`<small>`：較小的文字<br>
`<del>`：刪除的文字<br>
`<ins>`：插入文本<br>
`<sub>`：下標文本<br>
`<sup>`：上標文字<br>

*********

語言 lang 加在`<hmtl>`裡 , 表示網頁的語言, 能幫助搜索引擎和瀏覽器<br>
	`ex: <html lang="en">`<br>
還能指定國家<br>
	`ex : <html lang="en-US">`

＞＞https://www.w3schools.com/html/html_attributes.asp

********
### title

`<title>`定義文檔的標題。<br>
標題必須是純文本的，會顯示在瀏覽器的標題欄或頁面的選項中。<br>

title 顯示文字標題的另外說明<br>
當說明文字本身包含雙引號時，則需要使用單引號來區分<br>
	`ex : <p title="___說明文字___">___文字___</p>
      	　　<p title='___說" 明 "文字___'>___文字___</p>`

＞＞https://www.w3schools.com/html/html_attributes.asp

也可使用在連結<br>
`ex：<a href="___連結___"　title="___說明文字___">___文字___</a>`

********
### 註解

註解可用`<!--文字-->`來標示<br>
只顯示在編碼程式裡，用來給工程師看的

＞＞https://www.w3schools.com/html/html_comments.asp

********
### 顏色：

＞＞https://www.w3schools.com/html/html_colors.asp

HTML 支持140 種標準顏色名稱<br>
	ex : red, blue ...等文字名稱<br>
另外，<br>
描述顏色常用的有3種：<br>
１．RGB，光的三原色 <br>
	 `ex : rgb (255, 255, 255)為白色，rgb (０, ０, ０)為黑色`

＞＞https://www.w3schools.com/html/html_colors_rgb.asp

２．#十六進制，每兩碼代表一顏色 <br>
	` ex：#ffffff 為白色，＃000000為黑色`

＞＞https://www.w3schools.com/html/html_colors_hex.asp

３．hsl (色調, 飽和度, 亮度 )<br>
	色調從0 到 360 的度數。0 是紅色，120 是綠色，240 是藍色；<br>
	飽和度是一個百分比值，0% 表示灰色陰影，100% 表示全色；<br>
	亮度也是一個百分比值，0% 為黑色，100% 為白色。	<br>
	`ex : hsl (無論多少, 100%, 100%)為白色，hsl (無論多少, ０%, 0%)為黑色`

＞＞https://www.w3schools.com/html/html_colors_hsl.asp

rgba(　)：可指定顏色的透明度<br>

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_zebra_combine

*******

### 書籤：

＞＞https://www.w3schools.com/html/html_links_bookmarks.asp

先使用　id　創建書籤<br>
	`ex：<h2　 id=" C_篇章數_ ">__篇章名__</h2>`<br>
然後，在同一頁面中添加一個指向書籤的鏈接，如果網址有＃符號，代表要連接到書籤<br>
	`ex：<a 　href=" #C_篇章數_">__要跳到的篇章名__</a>`<br>
還可以在另一個頁面上添加指向書籤的鏈接<br>
	`ex：<a　 href="___網址___#C_篇章數_">__要跳到的篇章名__</a>`

*******

### 網站圖標

＞＞https://www.w3schools.com/html/html_favicon.asp

選擇.ico的圖片，並保存到網絡服務器的根目錄<br>
在`<title>`元素之後，加入`<link>`<br>
	`ex：<head>
  	　　<title>___網站名___</title>
  	　　<link rel=＂icon＂　type="image/x-icon"　href="___根目錄位置___">
	　　</head>`

*******

### table表格

`<td>`：為內容欄（格子裡的內容），可以包含各種元素<br>
	`ex：<td>___內容___</td>`<br>
`<th>`：為標題欄（格子裡的標題），有比`<td>`較粗的字體，更能凸顯主題，用法跟`<td>`一樣<br>

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_th<br>
＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_th_vertical

`<tr>` ：代表表格行，可任意行數，但要確保每個行數相同<br>
	`ex：<tr>`<br>
    	　　　`<td>___內容___</td>`<br>
    	　　　`<td>___內容___</td>`<br>
		　`．．．`<br>
  	　　`</tr>`

`<table style="width:__大小__%">`：能調整表格寬度

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_width

__大小__px solid black：能調整線的粗細<br>

padding：能調整表格長度<br>

border-radius: __大小__px;　能調整表格邊框的弧度<br>

*******
#### 邊框

邊框　table, th, td<br>

＞＞https://www.w3schools.com/html/html_table_borders.asp

table：表格外層邊框<br>
th, td：每格邊框<br>

雙邊框：<br>
`table, th, td {
	border：__大小__px solid black；
　}`<br>	

單邊框：<br>
`table, th, td {
	border: __大小__px solid black;
	border-collapse: collapse;
　}`<br>

格子設置顏色且邊框為透明：<br>
`table, th, td {`<br>
  	`border:__大小__px solid white;`<br>
  	`border-collapse: collapse;
　}`<br>
`th, td {`<br>
 	` background-color: __顏色__;
　}`<br>

圓弧邊框<br>
`table, th, td {`<br>
  	`border: __大小__px solid black;`<br>
  	`border-radius: __大小__px;
　}`

***********
#### 每格格子框樣式

＞＞https://www.w3schools.com/html/html_table_borders.asp

dotted :　虛線<br>
dashed ：粗虛線<br>
solid ：實線<br>
double ：雙線<br>
groove：灰線<br>
ridge：立體<br>
inset：鑲嵌<br>
outset ：鑲嵌２<br>
none：無<br>
hidden：隱藏<br>

`ex：th, td {
 	 border-style: __邊框樣式__;
　　　}`

*********
#### 邊框顏色

`th, td {
  	border-color: __顏色__;
　}`

*********
####表格設置：

單個表格寬度：<br>
在特定要設置大小的列中，在<th>或<td>添加style="width:__大小__%"<br>

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_column_width

單個表格行高：<br>
在特定要設置大小的行中，在<tr>添加style="height:__大小__px"<br>

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_row_height

表格標題預定狀態下為粗體並居中，如果要向左靠齊可用：<br>
`th {
　text-align: __方向__;
}`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_th_align

想要跨越兩列或多列的標題可在<th>裡加入colspan<br>
	`ex：<th colspan="__要連在一起的格數__">___文字___</th>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_th_colspan

想要跨越兩行或多行的標題可在<th>裡加入rowspan<br>
	`ex：<th rowspan="__要連在一起的格數__">___文字___</th>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_rowspan2

要添加一個標題作為整個表格的標題的話，需要使用<caption>：<br>
	`ex：<caption>___文字___</caption>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_tables2

懸停錶<br>
當鼠標停在格子時會有突出的顏色顯示表格行<br>
	`ex：tr:hover {background-color:  __顏色__;}`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_hover

*********
#### 表格樣式

(odd)：單數格條紋<br>
(even)：雙數格條紋<br>

斑馬條紋<br>
	`ex：th, td {`<br>
	　　　`tr:nth-child(even) {`<br>
 	　　　 　`background-color: __顏色__;
	　　　}`<br>
	　　`}`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_zebra

垂直斑馬條紋<br>
th與td都要設置nth-child()<br>
	`ex：th, td {`<br>
		`td:nth-child(even), th:nth-child(even) {`<br>
 		 `background-color: __顏色__;
	　　　}`<br>
	　　`}`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_zebra_vertical

水平分隔線<br>
border-top：上層分隔線<br>
border-bottom：下層分隔線<br>
	`ex：tr {
  		border-bottom: __大小__px solid #ddd;
	　　}`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_table_border_divider2


********
### 列表

無序列表：<br>
以`<ul>`開頭，列表項以 `<li>`開頭<br>
	`ex：<ul>`<br>
  		`<li>___內容___e</li>`<br>
  		`<li>___內容___</li>`<br>
  		　　　．．．<br>
	　　`</ul>`

＞＞https://www.w3schools.com/html/html_lists_unordered.asp

有序列表：<br>
以`<ol>`開頭，列表項以`<li>`開頭<br>
	`ex：<ol>`<br>
 		`<li>___內容___</li>`<br>
  		`<li>___內容___</li>`<br>
  		　　　．．．<br>
	　　`</ol>`

＞＞https://www.w3schools.com/html/html_lists_ordered.asp

說明列表：<br>
以`<dl>`開頭，`<dt>`為要說明物品，`<dd>`為說明文字<br>
	`ex：<dl>`<br>
  		`<dt>___文字___</dt>`<br>
  		`<dd>___說明內容___</dd>`<br>
 		`<dt>___文字___</dt>`<br>
  		`<dd>___說明內容___</dd>`<br>
		　　　．．．<br>
	　　`</dl>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_lists_description

********
#### 塊級元素

塊級元素：會自動從新行開始<br>
兩個常用的塊元素是：`<p> 和<div>。<br>`
`<p>`元素定義 HTML 文檔中的段落`<br>`
`<div>`元素定義 HTML 文檔中的一個區域或一個部分

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_div

#### 內聯元素
內聯元素：不會從新行開始，而是會保留在段落裡<br>
`<span>`用於標記文本中的一部分文字<br>

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_inline_span<br>
＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_span<br>
另外，內聯元素不能包含塊級元素！

********
### class類別

class通常用於指定要用的規定樣式<br>
在`<div＞`裡加入class可只讓那文字區域有樣式<br>
如果每個`<div>`都要用同樣的樣式，可用 .___樣式名___來寫好樣式，再用class來指定需要的樣式區域<br>
	`ex：<head>`<br>
	　　`<style>`<br>
	　　`.___樣式名___{`<br>
		`___樣式___；`<br>
	　　}
	　　`</style>`<br>
	　　`</head>`<br>
	　　`<body>`<br>
	　 `<div class="___樣式名___">`<br>
		`___文章內容___`<br>
	　　`</div>`<br>
	　　`<／body>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_classes_capitals

只想讓一部份的文句有樣式，可用`<span>`指定要的文句再用class來指定需要的樣式<br>
	`ex：<span class="___樣式名___">___文字___</span>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_classes_span

.___樣式名___是可以合併的，假如有.___樣式名１___與.___樣式名２___，<br>
則`class="___樣式名１__　__樣式名２___＂`是可以使用的

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_classes_multiple

********
### id

用於指定 HTML 元素<br>
文檔中不能有多個具有相同 id 的元素，它必須是唯一的<br>
id 樣式名稱是區分大小寫且必須至少包含一個字符，不能以數字或空格開頭<br>
	`ex：#___樣式名___{
		___樣式___；
	　　}`<br>
	　　`<h1 id="___樣式名___">___文字___</h1>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_id_css

#### class和id之間的區別：

１．class可以被多個 元素使用<br>
２．id 只能被頁面中的一個元素使用<br>
3.CSS在配色上常用class不太會用id, 因為id是用在特定的元件<br>

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_id_class


＊＊＊＊＊＊
#### iframe 

`<iframe>`為一個內聯框架視窗，用於在當前文檔中嵌入另一個文檔<br>
最好在 `<iframe>` 裡包含`<title>` 屬性。 屏幕閱讀器使用它來讀取 iframe 的內容。<br>

可使用height和width或者您可以添加style來指定 iframe 的大小

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_iframe_height_width
＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_iframe_height_width_css

在默認情況下，iframe 周圍是有邊框<br>
可使用　`style="border:none;`　來消除

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_iframe_frameborder

也可更換邊框顏色粗細：`style="border: __大小__px solid  __顏色__;`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_iframe_border2


要讓iframe視窗當作網址連結的顯示頁，可用target與name<br>
	`ex：<iframe src="___文檔網址___" name="___網站名___" title="___說明___"></iframe>`<br>
	　　`<p><a href="___網址連結___" target="___網站名___">___文字___</a></p>`

＞＞https://www.w3schools.com/html/tryit.asp?filename=tryhtml_iframe_target

**************

### 計算機代碼

>>https://www.w3schools.com/html/html_computercode_elements.asp

`<kbd>`: 元素用於定義鍵盤輸入<br>
`ex:
	<kbd>Ctrl + S</kbd>`<br>
`<samp>`: 元素用於定義計算機程序的示例輸出<br>
`<code>`: 元素用於定義一段計算機代碼<br>
`ex:
	<code>x = 5;y = 6;z = x + y;</code>`<br>
上述內容都以瀏覽器默認的等寬字體顯示<br>
且元素不會保留額外的空格和換行符, 可以將元素放在`<pre>`內<br>

`<var>`元素定義於在編程或數學表達式中的變量, 通常以斜體顯示<br>

**************
###語義元素

清楚地向瀏覽器和開發人員說明它的內容含義

>>https://www.w3schools.com/html/html5_semantic_elements.asp

`<section>`元素定義為文檔中的一個部分<br>
內容通常放:<br>
章節<br>
介紹<br>
新聞項目<br>
聯繫信息<br>

`<article>`元素指定獨立的、自包含的內容。<br>
內容通常放:<br>
論壇帖子<br>
博客文章<br>
用戶評論<br>
產品卡片<br>
報紙文章<br>

`<header>`元素表示介紹性內容, `<header>`在一個 HTML 文檔中可包含多個元素<br>
但是，不能放置在`<footer><address>或其他<header>`中<br>
內容通常放:<br>
一個或多個標題元素 (`<h1> - <h6>`)<br>
標誌或圖標<br>
作者信息<br>

`<footer>`元素定義文檔或部分的頁腳<br>
內容通常放:<br>
作者信息<br>
版權信息<br>
聯繫信息<br>
網站地圖<br>
回到頂部鏈接<br>
相關文件<br>

`<nav>`元素定義了一組鏈接

>>https://www.w3schools.com/html/tryit.asp?filename=tryhtml5_nav

`<aside>`元素定義了除了它所在的內容之外的一些內容（如側邊欄）<br>
可用Css美化

>>https://www.w3schools.com/html/tryit.asp?filename=tryhtml5_aside2

`<figure>`為獨立的內容，如插圖、圖表、照片、代碼列表等。

***************

### 表單

`<form>`元素用於創建用戶輸入的HTML 表單, 有不同類型如：文字、複選框、單選按鈕、提交按鈕等<br>
可以包含多個表單元素<br>

`<input>`元素是最常用的表單輸入元素,  輸入類型取決於 "type "屬性<br>
ex:<br>
	`<input type="text">`	           為單行文字輸入<br>
	`<input type="password">`為單行數字密碼輸入<br>
	`<input type="radio"> `       顯示一個單選按鈕（用於選擇多個選項之一）<br>
	`<input type="checkbox">`顯示一個複選框（用於選擇多個選項中的零個或多個）<br>
	`<input type="submit">`     顯示提交按鈕（用於提交表單）<br>
	`<input type="button">`     顯示一個可點擊的按鈕<br>


`<input type="submit">`定義一個用於將資料提交到"表單處理程序"的按鈕<br>
表單處理程序是用於處理輸入數據的服務器頁面<br>
會在表單的action 屬性中指定:  `<form action="--位置--">`

css表單要設置中間, 要先將寬長設成100%, 然後在設置中間(不是100趴就沒用)

縮排可用text-indent
letter-spacing可控制單字之間的空隙
用字體要注意每個軟體是否支援, 否則字體在不同軟體間顯示會不一致



