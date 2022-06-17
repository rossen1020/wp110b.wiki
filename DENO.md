使用VS時, 如果要執行js檔案, 可在VS裡載入Deno<br>
-->PowerShell (Windows):`iwr https://deno.land/install.ps1 -useb | iex`<br>

將這行程式放進VS的虛擬終端機, 讓他執行<br>
js檔案要輸出時, 在虛擬終端機輸入:`deno run 檔案名.js`<br>

可運用Deno.args去接收在終端機裡想輸入的值<br>
`=> var n = parseInt(Deno.args[0]);`<br>
`   console.log(n);`<br>

`<= deno run 檔案名.js n`<br>
`   n`<br>