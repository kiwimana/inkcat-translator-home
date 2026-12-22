<p align="center"><img alt="墨貓翻譯圖示" src="https://raw.githubusercontent.com/kiwimana/inkcat-translator/codex-firefox/public/icons/icon-128.png" width="88" height="88"></p>

<h1 align="center">墨貓翻譯</h1>

<p align="center">Chrome 與 Firefox 的繁體中文雙語翻譯擴充。<br>閱讀網頁、看 YouTube 或開啟 PDF 時，可把原文和譯文放在一起。</p>

## 下載與安裝

| 瀏覽器 | 下載 | 安裝與更新 |
| --- | --- | --- |
| **Firefox** | [正式簽署版 XPI](https://github.com/kiwimana/inkcat-translator/blob/codex-firefox/docs/firefox-signed-release.md) | 透過附加元件管理員安裝。開啟「允許自動更新」後，由 Firefox 驗證並安裝新的簽署版。 |
| **Chrome** | [Chrome 擴充與 Windows 橋接](https://github.com/kiwimana/inkcat-translator/releases/latest) | 從發布頁下載 `chrome.zip` 和 `windows-bridge.zip`，依[安裝說明](https://github.com/kiwimana/inkcat-translator#chrome-安裝windows)載入。設定 Windows 橋接後可開啟自動更新。 |

[查看所有版本](https://github.com/kiwimana/inkcat-translator/releases) · [回報問題](https://github.com/kiwimana/inkcat-translator/issues) · [查看原始碼](https://github.com/kiwimana/inkcat-translator/tree/codex-firefox)

## 可以翻譯什麼

- **網頁與 PDF**　可翻譯全文、段落或選取的文字，也能用側邊的「譯」按鈕快速翻譯網頁。
- **YouTube 長片與 Shorts**　CC 字幕可上下雙語顯示。安裝 OCR 模型後，點 AI 字幕旁的螢幕圖示也能翻譯當前畫面文字。
- **翻譯服務**　可選 Microsoft、Google 等內建服務，也支援透過 Windows 橋接使用你自己的 Codex、Gemini CLI 或 Claude Code 帳號。各服務依其方案計算用量。[隱私說明](https://github.com/kiwimana/inkcat-translator/blob/codex-firefox/PRIVACY.md)

## 使用畫面

![Firefox 的墨貓翻譯明亮與深色面板](https://raw.githubusercontent.com/kiwimana/inkcat-translator/codex-firefox/docs/firefox-popup-preview.png)

![Chrome 的 YouTube 雙語字幕示範，英語原文在上、繁體中文譯文在下](https://raw.githubusercontent.com/kiwimana/inkcat-translator/codex-firefox/docs/chrome-youtube-preview.png)

影片畫面為專案原創示範素材，搭配測試字幕。

## 來源與授權

墨貓翻譯是基於 [WuPage](https://github.com/mr-wuliu/wupage) 的非官方改版。程式碼、版本下載與瀏覽器自動更新由 [墨貓翻譯原始碼儲存庫](https://github.com/kiwimana/inkcat-translator) 維護。程式碼採用 [GPL-3.0-only](https://github.com/kiwimana/inkcat-translator/blob/codex-firefox/LICENSE)，第三方資源沿用[各自授權及署名](https://github.com/kiwimana/inkcat-translator/blob/codex-firefox/NOTICE)。
