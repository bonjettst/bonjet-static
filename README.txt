Bonjet 靜態 HTML 網站 (www.bonjet.com)
================================================================
產生日期：2026-12-01
來源：http://www.bonjet.com （易優 CMS / EyouCMS 動態網站，PHP + MySQL）
輸出資料夾：C:\bj20230711\static_html

內容
----------------------------------------------------------------
- 980 個 HTML 頁面（首頁、8 個主欄目、產品分類、767 個產品詳情、新聞、
  資料中心分頁、FAQ、聯絡我們、公司資料等）
- 1,108 個資源檔（CSS / JS / 圖片 / PDF），共約 109 MB
- 全站總大小約 205 MB

特色
----------------------------------------------------------------
- 所有 CSS、JS、圖片都已下載到本機，並改寫成「相對路徑」，
  可直接雙擊 index.html 用瀏覽器開啟，或整份上傳到任何虛擬主機 /
  Apache / Nginx / GitHub Pages 的根目錄使用，不需要 PHP 或資料庫。
- 站內連結全部改為相對連結（已驗證 299,433 個連結，0 個失效）。
- 搜尋列與「Send Inquiry / 留言」表單仍指向線上網站
  (http://www.bonjet.com)，因此在有網絡時仍可正常送出；
  純離線使用時這兩個功能無法使用（靜態網站本身無法處理表單）。

目錄結構
----------------------------------------------------------------
index.html ............ 首頁
company/、company_file/、organization_chart/、privacy_policy/
products/ ............. 產品總覽 + 767 個產品詳情頁（products/1006.html …）
news/ ................. 新聞列表 + 文章
data_center/、factory_tour/、exhibition/、faq/、contact/、leaflet/
template/pc/skin/ ..... 版型 CSS / JS / 圖片
uploads/allimg/ ....... 網站上傳圖片
web/favicon.ico ....... 網站圖示

如何部署
----------------------------------------------------------------
1) 本機預覽：直接開啟 static_html\index.html
2) 上傳：把 static_html 內的所有檔案上傳到網站根目錄即可
3) 本機伺服器預覽（可選）：
   cd C:\htmlbj20230711\static_html
   python -m http.server 8080
   然後瀏覽 http://localhost:8080/

已發佈的線上測試站（Cloudflare Pages）
----------------------------------------------------------------
Cloudflare 帳號：jim@bonjet.com's Account (7b3e0652...69801c)
專案名稱：bonjet-static
網址：https://bonjet-static-4nz.pages.dev
更新方法：修改 static_html 內容後，執行
   bash C:\htmlbj20230711\deploy-to-cloudflare.sh
（wrangler 已安裝在 C:\htmlbj20230711\tools\wrangler，登入憑證已存在，
  不需要再授權；執行 wrangler login 可切換帳號）
自訂網域：到 Cloudflare Dashboard → Workers & Pages → bonjet-static → Custom domains 加入

GitHub 備份
----------------------------------------------------------------
https://github.com/dominicbarros825-ai/bonjet-static （main 分支，2,090 個檔案）


備註
----------------------------------------------------------------
- 原網站 sitemap.xml 仍是舊版（127.0.0.20）留下的資料，因此本靜態版是
  由實際爬取線上網站所有可到達頁面而產生，並非依 sitemap 產生。
- 原站有 3 個檔案本身回傳 404（/web/favicon.ico、
  /public/static/common/js/view_arcrank.js、/public/static/common/images/not_adv.jpg），
  本版已補上替代檔，確保沒有破圖／破連結。
- 動態功能（搜尋結果頁、留言驗證碼、瀏覽次數）無法靜態化。
