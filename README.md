# 失真 Distortion

一個灰暗、安靜的 2D 解謎冒險。

女孩醒來時，手裡只有一把剪刀和一團金線。她要在夢一樣的世界裡躲開黑暗中巡查的身影，也要躲開那道會找到她的光。每一條線，都要她自己決定：剪斷，還是縫好。

**內容**：三個章節、終章，和三種結局。怎麼走，看你剪斷了什麼、縫好了什麼。

## 預告片

[![觀看預告片（YouTube）](cover.jpg)](https://youtu.be/wb2qM_oiBFc)

▶ [在 YouTube 觀看預告片](https://youtu.be/wb2qM_oiBFc)（68 秒，全部為遊戲實機畫面）

## 下載與遊玩

1. 到本頁右側的 **Releases**，下載 `Distortion_Setup.exe`（約 1.2 GB）。
2. 執行安裝檔，照畫面按「下一步」。
3. 從桌面或開始功能表的「失真 Distortion」開始玩。

- 不想安裝的話，下載 `Distortion_Windows.zip`，解壓縮後執行 `Distortion/distortion.exe`。如果開不起來，請改用安裝檔，它會補上需要的微軟元件（VC++）。
- 不玩了可以從 Windows 的「設定」→「應用程式」移除。
- 需要 Windows 10／11（64 位元），建議使用獨立顯示卡。
- 安裝檔和遊戲沒有數位簽章，Windows 可能顯示「Windows 已保護您的電腦」：按「其他資訊」→「仍要執行」即可。

## UE5 專案檔

想看藍圖與關卡，可以到 **Releases** 下載 `Distortion_Demo_v1_UE58_Project.zip`（約 435 MB，較早的專案檔，只有前兩章）。

- 引擎：Unreal Engine 5.8
- 解壓縮後開啟 `distortion.uproject`，第一次開啟需要等著色器編譯。
- 啟動關卡：`/Game/Maps/L_MainMenu`，按 Play 開始。
- 外掛：Paper2D、Enhanced Input（引擎內建，預設啟用）。

## 操作

| 按鍵 | 動作 |
|---|---|
| A／D 或 ←／→ | 移動 |
| Shift | 跑（會有腳步聲） |
| Ctrl | 蹲 |
| 空白鍵 | 跳（第二章起）；躲藏時屏息 |
| E | 躲藏、撿起、推拉 |
| J | 剪 |
| K（按住） | 縫 |
| F | 使用機關 |
| Enter | 下一句；按住可以跳過動畫 |

主選單的「操作說明」也可以隨時查看。
