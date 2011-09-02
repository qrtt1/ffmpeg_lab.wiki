FFmpeg 是一個跨平台的多媒體影音處理解決方案。我們能利用它錄製、轉換媒體格式，亦能使用 libavformat 與 libavcodec 函式庫實作自己的媒體播放程式。

* 如果您在尋找完整說明，可查閱 [FFmpeg 官方手冊] (http://www.ffmpeg.org/ffmpeg.html)
* 如果您在尋找使用技巧，可參考 [FFmpeg Tricks You Should Know About] (http://segfault.in/2010/10/ffmpeg-tricks-you-should-know-about/)
* 如果您想學習函式庫的用法，可前往 [An ffmpeg and SDL Tutorial] (http://dranger.com/ffmpeg/) 觀看，此教學內容其實是 ffplay 的精簡版。

### 在 MSYS 內編譯 FFmpeg

要在 linux 下編譯 FFmpeg 是相當容易的。在 Windows 下，我們能利用 MSYS + MinGW 環境編譯出基本的 ffmpeg 與 ffprobe 指令。建議使用下列參數：

```
./configure --prefix=/opt/ffmpeg --disable-yasm \
--disable-doc --disable-bzlib \
--disable-ffserver --disable-avconv \
--disable-avdevice --disable-filters \
--disable-encoders --enable-memalign-hack \
--extra-cflags=-fno-common --disable-bsfs \
--disable-muxers --enable-w32threads
```