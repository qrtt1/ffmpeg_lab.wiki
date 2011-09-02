FFmpeg 是一個跨平台的多媒體影音處理解決方案。我們能利用它錄製、轉換媒體格式，亦能使用 libavformat 與 libavcodec 函式庫實作自己的媒體播放程式。

* 如果您在尋找完整說明，可查閱 [ FFmpeg 手冊 [http://www.ffmpeg.org/ffmpeg.html]]
* 如果您在尋找使用技巧，可查閱 [[http://segfault.in/2010/10/ffmpeg-tricks-you-should-know-about/]]

在 MSYS 內編譯 FFmpeg

```
./configure --prefix=/opt/ffmpeg --disable-yasm \
--disable-doc --disable-bzlib \
--disable-ffserver --disable-avconv \
--disable-avdevice --disable-filters \
--disable-encoders --enable-memalign-hack \
--extra-cflags=-fno-common --disable-bsfs \
--disable-muxers --enable-w32threads
```