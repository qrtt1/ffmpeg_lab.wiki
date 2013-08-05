## Cut Video

```
ffmpeg -i input.flv -acodec copy -vcodec copy -ss 00:03:00:00 output.flv
```

## Dump Stream

```
ffmpeg -i mmsh://72.13.93.186/campcartoon -acodec copy -vcodec copy output.asf
```

```
mplayer -dumpstream mms://something_in_the_streams -dumpfile saved_streams.asf
```

## Dump Audio Stream only

```
ffmpeg -i video.mp4 -vn -acodec copy audio_only.m4a
```

## Get Image

```
ffmpeg -vframes 1 -i [URL] -timelimit 60 -f image2 [IMAGE.PNG]
```

```
ffmpeg -vframes 1 -ss [SECONDS OR TIME_FORMAT] -i [URL] -timelimit 60 -f image2 [IMAGE.PNG]
```