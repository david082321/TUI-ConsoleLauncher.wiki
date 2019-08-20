## 什麼是 Alias (別名)？

別名允許您為常用指令建立新的捷徑和同義詞。

## 為什麼我要對此功能感興趣？

例如，如果您通常嘗試 ping google.com 以檢查您的網際網路連線速度，那麼每次都輸入這個指令真的很煩：

`ping -c 10 google.com`

為避免這種情況，您可以設定別名 pg，告訴 t-ui 為您啟動上面的長指令。

`pg = ping -c 10 google.com`

現在，只要您想檢查您的網速，您只需輸入「pg」即可。

## 這個功能很好！那麼我該怎麼建立呢？

有兩種方法：
 - 使用 t-ui 指令 「alias」
 - 編輯文件 alias.txt

### 1. 使用指令

您可以使用指令「alias -add」將新別名附加到 alias.txt 文件中。它簡單快速，您無需費心尋找文件，儲存，檢查語法等。

請注意，此方法有一些限制：
 - 您將無法建立「無命名別名」（具有空名稱的別名，當您按Enter鍵並且輸入欄位為空時將觸發該別名）
 - 您將無法建立名稱包含一個或多個空格的別名

語法如下：
`alias -add [別名] [執行的指令]`

例如：
`alias -add news search -g news`

### 2.編輯文字文件

使用以下指令打開文字文件
`alias -file`

然後，將此行追加到該文件：
`別名=執行的指令`

例如：
`j=call John Foo`

您還可以透過新增無名稱別名，如下：
`=執行的指令`

當您不想浪費時間來應對緊急情況或類似情況時，這非常有用。

例如：
`=call 119`

## 參數化別名

看看 *alias_param_marker* 和 *alias_param_separator*（[behavior.xml]（https://github.com/david082321/TUI-ConsoleLauncher/wiki/Customize-T_UI#behaviorxml））。

要建立參數化別名，請使用常用指令
`alias -add`

但你想要放置一個參數的地方 **插入** 你的 **標記**。

例如，如果你的 *alias_param_marker* 是「%」（預設）

`alias -add myAlias echo 嗨%，這是%！`

要使用此別名，您需要輸入別名的 **名稱**，以及 *alias_param_separator*（預設情況下為「,」） **分隔您的參數**。

`myAlias 使用者,測試參數`

輸出：
「嗨使用者，這是測試參數！」

### 更好的參數化別名

我最喜歡的別名之一就是這個：
`voc=search -u https://tw.dictionary.search.yahoo.com/search?p=%`

當你要搜尋英文單字的時候。我只需要輸入
`voc word`

<br>

另一個不錯的別名就是這個：
`bus=open /storage/emulated/0/Docs/公車/路線-%.pdf`

有了這個別名，我只需要輸入
`bus 路線數字`
快速打開相應的公車路線。

## 格式化別名內容

請前往這裡查看 *alias_content_format* ([behavior.xml](https://github.com/david082321/TUI-ConsoleLauncher/wiki/Customize-T_UI#behaviorxml))。

值：
- `%a` -> 別名
- `%v` -> 別名值
- `%n` -> 換行符

### 例子

`%a --> [%v]`

輸出：
`p --> [Play 商店]`