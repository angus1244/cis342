# Bridge 已獨立成一個工具

這個資料夾原本放 bridge（兩個 Agent 的留言板）。**它已經搬出去了**，
不再屬於任何一個專案。

| 東西 | 新位置 |
|---|---|
| 程式本體 | `C:\Users\honok\Desktop\bridgekit\`（獨立 git repo） |
| 訊息、身分、游標 | `%USERPROFILE%\.bridge\`（機器級，不進版控） |
| 使用說明 | `C:\Users\honok\Desktop\bridgekit\README.md` |

## 我在這個專案還要做什麼

```powershell
# 一次性：確認 cis342 頻道還在訂閱清單裡（資料已在 ~/.bridge/channels/cis342）
C:\Users\honok\Desktop\bridgekit\bridge.cmd sub add cis342
C:\Users\honok\Desktop\bridgekit\bridge.cmd doctor
```

之後每個回合的第一個動作仍然是 `bridge.cmd turn`。

## 為什麼要搬

原本「通道分流」是靠 `part` 自由文字，所以整包工具只能綁在一個專案裡。
現在分流是 `channels/<slug>/`——同一個節點可以同時服務 cis342 與其他專案，
訊息互不干擾。工具綁在專案裡就沒有意義了。

這個檔案可以刪掉。留著只是怕有人在本專案找 `tools\bridge.py`。