[Example code](https://github.com/davood-dorostkar/Linux/blob/main/convert.sh)

remove audio from file:
```
ffmpeg -i 1.mp4 -c copy  -an out.mp4
```

speed up/down:
```
ffmpeg -i 1.mp4 -filter:v "setpts=PTS/10" output.mp4
```
concat file from file list:
```
ffmpeg -f concat -safe 0 -i list.txt -c copy output.mp4
```
content of list .txt:
```
file '/home/davood/Desktop/video/out.mp4'
file '/home/davood/Desktop/video/out2.mp4'
```
remove extra text:
```
ffmpeg -hide_banner ...
```
use cuda:
```
ffmpeg -hwaccel cuda ...
```
just copy audio:
```
ffmpeg -c:a copy ...
```
change dimension:
```
ffmpeg -i input.mp4 -s 1920x1080 output.mp4
```
change frame rate:
```
ffmpeg -i input.mp4 -r 25 output.mp4
```
rotation:
```
ffmpeg -i in.mov -vf "transpose=1" out.mov
```
```
0 = 90CounterCLockwise and Vertical Flip (default)
1 = 90Clockwise
2 = 90CounterClockwise
3 = 90Clockwise and Vertical Flip
```
[reference](https://opensource.com/article/17/6/ffmpeg-convert-media-file-formats)

[reference on presets and encoding](https://trac.ffmpeg.org/wiki/Encode/H.264)