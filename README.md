# 台股 15 項訊號排行 · Taiwan Stock Signal Ranker

用 15 項技術訊號整理台灣上市股票的盤後排行。提供網頁和 Android App「台股前三名」，不連接券商帳戶，也不會自動下單。

- [使用網頁版](https://jack-02-13.github.io/Taiwan-Stock-Signal-Ranker/)
- [下載 Android v1.1.1](https://github.com/Jack-02-13/Taiwan-Stock-Signal-Ranker/releases/tag/v1.1.1) · [Android 建置說明](android/README.md)
- [行情來源與使用限制](DATA_SOURCES.md) · [開發與回報問題](CONTRIBUTING.md)

## 排行怎麼算

- 每項訊號 10 分，總分 150 分。
- 至少符合 8 項、收盤價高於 10 元，而且成交量至少 2,000 張才會列入排行。
- 分數由高到低排序，同分時成交量較大者優先。

首頁顯示最近有完整資料的交易日前三名，以及前六個交易日的排行。可點股票卡片查看命中的訊號。行情尚未更新時，畫面可能繼續顯示前一交易日，請以畫面上的資料日期為準。

Android App 下載行情後在手機上算出並保存排行；更新行情需要網路，已保存的排行可以離線查看。各端都使用未還原的開盤、最高、最低、收盤價格與成交量，除權息或股票分割可能影響訊號。

## 程式在哪裡

| 路徑 | 內容 |
| --- | --- |
| [site/](site/) | 網頁介面、快取與已發佈排行 |
| [scripts/update_rankings.py](scripts/update_rankings.py) | Python 排行更新程式 |
| [worker/](worker/) | 網頁使用的即時更新 API 與排行計算 |
| [android/](android/) | Android App、行情下載和本機排行 |

## 授權

本儲存庫由專案作者持有權利的自有程式碼與配套文件採用 [MIT License](LICENSE)。授權不包括交易所原始行情、由行情產生的排行或其他 JSON 輸出（例如 `site/data/rankings.json`）、第三方素材與商標，或另行發佈的 APK。其他儲存庫及另一個交易 App 也不在授權範圍內。資料使用請見 [DATA_SOURCES.md](DATA_SOURCES.md)。

本專案供研究參考，不構成投資建議。外部行情及衍生排行榜的使用權不由本專案另行授予，詳見[資料說明](DATA_SOURCES.md)。
