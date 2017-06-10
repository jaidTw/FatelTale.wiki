歡迎來到 FatelTale wiki！

# 簡介
Fatel Tale 是一 2D 彈幕射擊遊戲，在遊戲中，每個玩家將扮演一名角色，彼此協力闖關與敵人戰鬥並
設法擊敗 BOSS，同時競爭分數。

# 流程
系統分為獨立的 server-side 以及 client-side，啟動 server 後，會等待指定數量的 client 連線，此時可以開啟 client 並連線到 server 上，當所有 client 皆連上 server 後，server 將會廣播同步訊息給 client，待 client 收到訊息過後幾秒即開始遊戲。
遊戲開始後，角色會散落在地圖上，同時出現敵人，server 端負責所有資料的計算，並每隔一定時間會將遊戲狀態廣播給所有玩家，client 端偵測到玩家的輸入後便會將相應的狀態改變請求傳送給 server 進行計算。
遊戲的最後，將出現強大的敵人，擊敗之後遊戲結束，進入統計畫面、計算玩家得分並進行排名。

# 功能
遊戲中玩家將扮演其中一位角色擊退不斷來襲的怪物。
* 玩家的操縱模式為移動、攻擊，攻擊方式為射擊子彈攻擊，若子彈擊中怪物，會對怪物造成傷害。
* 遊戲將有數種角色，每種角色射出的子彈種類不同，會有不同的移動方式。
* 遊戲中玩家會遇上向玩家襲來的怪物，擊倒之後會獲得分數，遊戲的主要目的為打倒最多的怪物，得到最高分數。
* 遊戲中的怪物會朝向玩家走來，被觸碰到、或者是被怪物投射出來的子彈擊中皆會受到傷害。
* 遊戲中擊倒怪物獲得的分數會即時顯示於畫面上，讓玩家知道自己目前在所有玩家中的排行。
* 遊戲中怪物會分成數波來襲，隨著遊戲的進行，難度會逐漸地上升，一次出現的怪物增加、怪物的血量、攻擊力上升等。
* 遊戲進行到最後將會出現強大的怪物，擁有特殊的攻擊模式，考驗玩家的操作能力，擊倒之後遊戲結束進入結算畫面。
* 分數會以玩家對怪物造成的傷害、玩家所受到的傷害以及擊殺怪物的數量為評定標準

# 架構
系統依照功能分為十二個模組，分別如下。
1. Centralized Data Center (CDC) : 在 Server 端管理所有的動態物件狀態，如玩家、怪物和子彈，是所有資料的中心，這些資料將透過 UDPBC 模組廣播給 client 進行同步。
2. TCP Client Module (TCPCM) : 提供 client 端和 server 間的資料傳輸，使用 TCP 傳輸的資料包含角色狀態、物件生成及消滅的資訊，以及同步訊號等不可遺失的資訊。client 端的 UIM 模組偵測到玩家輸入時，會呼叫TCPCM 將狀態改變的請求傳送給 server 端。
3. TCP Server Module (TCPSM) : 提供 server 端和 client 間的資料傳輸，使用 multithread 對每個 client進行 synchronous, blocking 的 I/O，收到 client 端的資料時進行解析並呼叫 CDC 模組進行狀態更新。server 同時也負責在所有 client 連線後傳輸同步的訊號。
4. UDP Broadcast Client (UDPBC) : 是 Server 端一個獨立的 thread，會每隔一段時間不斷從 CDC 中取得當前狀態的資料，並廣播給所有 Client。
5. UDP Update Server (UDPUS) : 是 client 端負責接收 server 端 UDPBC 所廣播的訊息的模組，收到狀態資料後將會呼叫 DOM 進行更新。
6. Dynamic Object Module (DOM) : 負責在 client 端儲存一份 CDC 資料的副本，提供渲染模組使用，根據伺服器透過 UDPBC 傳遞的資訊做出進行資料的更新，並依狀況進行回應，而 DOM 還需要額外儲存物件的圖片等渲染時需要的資訊。
7. User Interface Module (UIM) : 負責使用者介面繪製與玩家的指令操作，使用者介面在進入遊戲前顯示標題畫面、點擊開始後等待玩家人數到齊後進入遊戲；遊戲進行時，使用者介面顯示遊戲相關資訊，如玩家數據、得分，而在遊戲中玩家輸入指令時，此 module 負責判斷並執行對應的操作，以TCPCM 傳遞給伺服器。
8. Scene Data Module (SDM) : 負責讀取特定格式的地圖，並將其轉換成對應的物件。
9. Asset Data Module (ADM) : 負責載入以及管理各種 Assets 的資料，包含玩家、地圖、怪物、子彈等等。
10. Scene Render Engine (SCENERE) : 會經由 DOM 得到目前玩家的位置，並以此為基準渲染出可視範圍內的地圖。
11. Sprite Render Engine (SPRITERE) : 會透過 DOM 得到當前所有玩家、怪物的資訊，並以此為基準渲染出可視範圍內的玩家及怪物的動畫。
12. Physical Engine Module (PEM) : 負責遊戲物件的移動計算、碰撞偵測等物理邏輯計算，並呼叫 CDC 更新物
件的狀態變化。