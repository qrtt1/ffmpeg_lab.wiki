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
ffmpeg -ss 00:00:16 -i video.mp4 -vn -acodec copy audio_only.m4a
```