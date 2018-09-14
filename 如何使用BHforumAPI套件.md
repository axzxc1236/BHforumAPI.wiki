# BHforumAPI使用[.Net Standard 2.0](https://docs.microsoft.com/zh-tw/dotnet/standard/net-standard)

BHforumAPI可以用在.Net Core 2.0和.Net Framework 4.6.1的專案上 

_(你也可以考慮降到.Net Standard 1.3(能編譯的最低版本需求)以支援其他舊版本的SDK)_

首先對你的專案右鍵，選取"管理 NuGet 套件"

![](https://i.imgur.com/OpWgpQk.png)

選取"瀏覽"，並在搜尋框輸入"BHforumAPI"，選取"BHforumAPI"套件安裝

![](https://i.imgur.com/WkslR2C.png)

接著在你的程式碼命名空間內加入

VB.NET:  `Imports BHforumAPI`

或  C#:  `using BHforumAPI;`

並在你的函式內加入

VB.NET:  `Dim Baha As New BHforumAPI.BHforumAPI`

或  C#:  `BHforumAPI.BHforumAPI Baha = new BHforumAPI.BHforumAPI();`

這樣你就可以開始使用BHforumAPI套件了

# 目前BHforumAPI套件提供這些函式讓你使用

**BHforumAPI.GetTopics**  (ByVal BoardID As UInteger, Optional ByVal Page As UInteger = 1) As List(Of Topic)

    **取得看板文章列表，每頁有30筆資料**
      BoardID: 哈拉版ID
      Page:  選填，頁數
    回傳List(Of Topic)

**BHforumAPI.GetTopicByTopicID**  (ByVal BoardID As UInteger, ByVal TopicID As UInteger) As Topic

    使用哈拉板ID和文章ID取得特定文章的資料
      BoardID: 哈拉版ID
      TopicID: 文章ID
    回傳Topic

# Topic類別

### Topic類別有以下的屬性值:

    屬性名稱                  類別          描述
    BoardID                  UInteger      哈拉版ID
    TopicID                  UInteger      文章ID
    Title                    String        標題
    LastCommenterID          String        發文者ID
    LastCommentTime          String        最後回覆者的ID
    IsPinned                 Boolean       是否置頂
    IsExpertHighlight        Boolean       是否為達人文
    IsHighlight              Boolean       是否為高亮文章
    IsDeleted                Boolean       是否為已刪除的文章
    IsLocked                 Boolean       是否為已鎖定的文章
    SubBoardID               Byte          文章所在子板的ID
    ReplyCount               UShort        文章的回覆數量
    ViewCount                UInteger      文章的人氣(點擊人次)  計算公式未知
    TotalGPCount             UInteger      文章所有樓層GP數的加總  (顯示在文章列表的數字)

### Topic類別提供這些函式:

**GetPosts**  (Optional ByVal Page As UInteger = 1) As List(Of Post)

    取得該文章裡面的貼文，一頁20個
      Page:  選填，頁數
    回傳List(Of Post)

**GetAllPosts**  () As List(Of Post)

    取得該文章裡的所有貼文，請注意這個函式執行之後會使用大量記憶體
    回傳List(Of Post)

**GetDesktopURL**  () As String

    取得桌面版的文章網址
    回傳String

**GetMobileURL**  () As String

    取得手機版的文章網址
    回傳String

**ToString**  () As String

    取得文章資訊
    回傳String

# Post類別

### Post類別有以下的屬性值:

    屬性名稱                  類別          描述
    Floor                    UInteger      樓層數
    BoardID                  UInteger      哈拉版ID
    PostID                   UInteger      貼文ID
    IsDeleted                Boolean       是否被刪文
    isFolded                 Boolean       是否被折疊
    isModified               Boolean       內容是否有修改過
    PosterID                 String        貼文者ID
    PosterNick               String        貼文者的暱稱
    PosterLV                 UInteger      貼文者的巴哈等級
    PosterCareer             String        貼文者的巴哈職業
    PosterRace               String        貼文者的巴哈種族
    GPCount                  UInteger      這篇貼文得到的GP數
    BPCount                  UInteger      這篇貼文得到的BP數
    PostTime                 String        貼文發出的時間
    ModifyTime               String        貼文修改的時間  (如果沒有修改過則會與發文時間一致)
    IP                       String        貼文者的IP  最後三碼是XXX
    SignatureURL             String        簽名檔的網址(如果沒有簽名檔則該欄位為空)
    ArticleContent           HtmlNode      文章內容(html)
                                           請參考 http://html-agility-pack.net/manipulation

### Topic類別提供這些函式:

**GetComments**  () As List(Of Comment)

    取得該貼文的所有留言，數量可能為0並回傳空的List
    回傳List(Of Comment)

**GetGPUserList**  () As List(Of GBPUser)

    取得給該貼文GP的使用者資料
    回傳List(Of GBPUser)

**GetBPUserList**  () As List(Of GBPUser)

    取得給該貼文BP的使用者資料
    回傳List(Of GBPUser)

**ToString**  () As String

    取得貼文資訊
    回傳String

# GBPUser類別

### GBPUser類別有以下的屬性值:

    屬性名稱                  類別          描述
    UserID                   String        給予G/BP的使用者ID
    UserNick                 String        給予G/BP的使用者暱稱  如果使用者被刪除帳號則該欄位為空

# Comment類別

### Comment類別有以下的屬性值:

    屬性名稱                  類別          描述
    bsn                      String        哈拉板ID
    sn                       String        留言ID
    userid                   String        留言者ID
    comment                  String        留言內容
    gp                       String        該留言得到的 推 數量
    bp                       String        該留言得到的 噓 數量
    wtime                    String        留言時間
    mtime                    String        修改時間  如果流言沒被修改則值為  "0000-00-00 00:00:00"
    delreason                String        刪除理由  (?)
    state                    String        (不知道...)
    type                     String        (不知道...)
    content                  String        不知道，值與comment一樣
    snB                      String        貼文ID
    time                     String        相較於現在的時間的發文時間  如 "38分前"  "前天 08:49"  "2018-08-22 15:38:21"
    nick                     String        留言者暱稱