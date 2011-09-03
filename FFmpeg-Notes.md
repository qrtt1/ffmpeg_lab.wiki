FFmpeg 是一個跨平台的多媒體影音處理解決方案。我們能利用它錄製、轉換媒體格式，亦能使用 libavformat 與 libavcodec 函式庫實作自己的媒體播放程式。

* 如果您在尋找完整說明，可查閱 [FFmpeg 官方手冊] (http://www.ffmpeg.org/ffmpeg.html)
* 如果您在尋找使用技巧，可參考 [FFmpeg Tricks You Should Know About] (http://segfault.in/2010/10/ffmpeg-tricks-you-should-know-about/)
* 如果您想學習函式庫的用法，可前往 [An ffmpeg and SDL Tutorial] (http://dranger.com/ffmpeg/) 觀看，此教學內容其實是 ffplay 的精簡版。

## 在 MSYS 內編譯 FFmpeg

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


並使用 make install 進行編譯與安裝。安裝完成後，您可以在 /opt/ffmpeg 下找到執行檔：

```
﻿$ cd /opt/ffmpeg/bin/

Administrator@mychat-032f5730 /opt/ffmpeg/bin
$ ls
ffmpeg.exe  ffprobe.exe
```

以先前的 configuration 參數，我們產生出 ffmpeg.exe 與 ffprobe.exe 二個執行檔。您可以利用 ffmpeg.exe 對影音資料進行處理，而 ffprobe.exe 能用來查詢影音資料的描述訊息(metadata)與實際封包的描述訊息。

## 影音資料分析工具 ffprobe

當執行 ffprobe.exe 不加任何參數時，你會看到下列訊息：

```
﻿$ ffprobe.exe
ffprobe version 0.8.2.git, Copyright (c) 2007-2011 the FFmpeg developers
  built on Sep  3 2011 11:03:46 with gcc 4.5.2
  configuration: --prefix=/opt/ffmpeg --disable-yasm --disable-doc --disable-bzl
ib --disable-ffserver --disable-avconv --disable-avdevice --disable-filters --di
sable-encoders --enable-memalign-hack --extra-cflags=-fno-common --disable-bsfs
--disable-muxers --enable-w32threads
  libavutil    51. 14. 0 / 51. 14. 0
  libavcodec   53. 12. 0 / 53. 12. 0
  libavformat  53. 10. 0 / 53. 10. 0
  libavfilter   2. 37. 0 /  2. 37. 0
  libswscale    2.  0. 0 /  2.  0. 0
Simple multimedia streams analyzer
usage: ffprobe [OPTIONS] [INPUT_FILE]

You have to specify one input file.
Use -h to get full help or, even better, run 'man ffprobe'.
```

訊息內包含編譯時的參數，與指令的格式。最重要的部分：他提議您使用 -h 指令查閱更完整的參數。
以分析媒體資料來說，我們有些常用的參數，將會在後續的段落介紹給您。

