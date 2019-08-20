## 列表

`apps -ls`

## 隱藏

`apps -hide [appName]`

## 顯示

`apps -show [appName]`

## 顯示詳細資料 (activites, services, ...)

`apps -l [appName]`

## 打開Play商店頁面

`apps -ps [appName]`

## 打開「設定」頁面

`apps -st [appName]`

## 強制啟動

`apps -frc [appName]`

(您可以使用此選項啟動可見和隱藏的程式)

## 打開 apps.xml

`apps -file`

## 設定預設程式

`apps -default_app [index] [appName]`

**index**: 所選預設應用程式的索引 (1 <= index <= 5)  
**appName**: 所選應用的名稱，或「most_used」(常用)，或「null」(空)

## 重設啟動次數

`apps -reset [appName]`

# 程式群組

程式群組已在 t-ui 6.3b（beta）中引入。它們允許您建立屬於相同類別（遊戲，設定等）的應用程式集。

此外，您可以設定自訂背景和前景色，以使您的建議更具說明性和清晰度。

## 建立群組

`apps -mkgp [groupName]`

This created an empty group with the given name (不允許使用空格).

## 刪除群組

`apps -rmgp [groupName]`

## 程式加入群組

`apps -addtogp [groupName] [appName]`

## 程式移出群組

`apps -rmfromgp [groupName] [appName]`

## 排序

從 t-ui beta 6.5 開始，您可以對您的應用程式組進行 **排序**： `app_groups_sorting`。

### 值:
- **0** = 時間 上->下
- **1** = 時間 下->上
- **2** = 字母 上->下
- **3** = 字母 下->上
- **4** = 常用 上->下
- **5** = 常用 下->上

例如：<br>
`$ config -set app_groups_sorting 3`

## 設定背景顏色

`apps -gp_bg_color [groupName] [#color]`

(check [here](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) for more details)
 about colors
## 設定前景顏色

`apps -gp_fore_color [groupName] [#color]`

(check [here](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) for more details about colors)

## 列出所有群組

`apps -lsgp`

## 列出群組內程式

`apps -lsgp [groupName]`