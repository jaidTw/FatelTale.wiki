# 概要
logger是一個簡易的輸出至stderr的工具，會在輸出的內容前加上時間及所屬class，以方便除錯時辨識訊息來源。
# class
* `public class Logger`
# method
## logger.Logger
### public static void log(String msg)
#### 參數
* msg : 欲輸出的字串。
#### 功能
以`[HH:mm:ss class] msg`的格式將字串輸出至程式的stderr。
### 回傳
無

# 範例

在tcp.TCPSever中使用
```java
import logger.Logger;
...

{
    Logger.log("Waiting for connections...");
}
```
輸出(stderr)如下：
```
[17:53:59 tcp.TCPServer] Waiting for connections...
```