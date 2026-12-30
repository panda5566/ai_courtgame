# 荒謬法庭：消失的最後一口

繁體中文、手機優先的單人法庭推理遊戲。你是貓咪麻糬的辯護律師，詰問三位證人、蒐集證物、反駁檢察官並找出失蹤布丁的真相。無須安裝套件或後端；預設不呼叫 AI，也不需要 API Key。

## 遊玩

用瀏覽器開啟 `index.html`，或在專案目錄執行 `python -m http.server 8000`，然後開啟 <http://localhost:8000/>。手機可使用部署後的 HTTPS 網址。進度儲存在瀏覽器 LocalStorage，不同裝置、瀏覽器及網址間不會同步；無痕模式或清除瀏覽器資料可能刪除存檔。

## 可選的 AI 自由詰問與隱私

1. 點選右上角設定，選擇 AI 服務商（預設 **Google Gemini**，亦支援 **OpenAI**），輸入自己的 API Key 並儲存。
2. **防流量/費用爆炸說明**：推薦使用 Google AI Studio 免費申請的 Gemini API Key，享有寬裕的免費呼叫額度，避免意外帳單或額度迅速耗盡；若使用 OpenAI API Key，則需預先具備付費點數並可能產生費用。
3. 先詰問一位證人，再選擇「AI 自由詰問」。輸入問題後，按「同意並送出問題」才會發出網路請求。請求直接由瀏覽器發送至 Google Gemini (`generativelanguage.googleapis.com`) 或 OpenAI (`api.openai.com`)。API 錯誤時仍可離線繼續遊玩。

**使用遠端 AI 與「資料完全不傳到網路」無法同時成立。** 遊戲進度和 API Key 不會上傳至本專案的伺服器或 GitHub；但 AI 請求會將金鑰傳給 OpenAI 驗證，並將問題、目前證據及角色案件背景傳給 OpenAI。請勿輸入個資或機密，並參考 OpenAI 的資料處理政策。若要求資料完全不離開裝置，請勿使用 AI 功能；離線遊戲不會呼叫 API。載入 GitHub Pages 網頁本身仍需要網路。

API Key 以明文存於瀏覽器 LocalStorage，並非加密或安全金鑰保管庫；同來源的腳本、瀏覽器擴充功能或可操作裝置的人可能讀取它。請勿在共用裝置儲存重要金鑰，建議使用有額度限制的專用金鑰，用完後在設定刪除。重新開始只清除遊戲進度，不刪除金鑰。

## 發布到 GitHub Pages

1. 在 GitHub 建立公開儲存庫（例如 `ai-courtgame`）。請勿上傳 API Key。
2. 在本專案資料夾執行以下命令，將網址替換成自己的儲存庫網址（如果已設定 `origin`，不需重複新增）：

   ```sh
   git init
   git add .
   git commit -m "Create absurd courtroom game"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/ai-courtgame.git
   git push -u origin main
   ```

3. 在儲存庫的 **Settings → Pages → Build and deployment**，選擇 **Deploy from a branch**，選擇 `main` 和 `/ (root)`，儲存。
4. 等待發布完成，在 Pages 設定頁點擊 **Visit site**；通常網址為 `https://<你的帳號>.github.io/ai-courtgame/`。

GitHub Pages 可用性取決於帳號方案與儲存庫設定。公開網站的程式碼可供任何人檢視，請不要將金鑰放進程式碼或提交至 Git。