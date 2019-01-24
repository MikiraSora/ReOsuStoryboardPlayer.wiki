参照[这页面](https://github.com/MikiraSora/OsuStoryBoardPlayer/wiki/Program-command-options),**使用命令行调用播放器程序**，通过-encode开关以及其他编码参数即可让播放器编码生成视频文件。
由于网上可用的ffmpeg api包装库过少且本人懒得鼓弄wrapper,我也而不会ffmpeg,因此暂时使用[SaarFFmpeg](https://github.com/MikiraSora/SaarFFmpeg)。<br>不知道是什么原因，**win自带播放器无法播放输出文件**，但vlc以及mediacoder均可以使用，因此**建议先高码率输出，然后再将文件拿给mediacoder压一波**。
<br>理论上可以144hz 4K渲染输出 >
![](https://puu.sh/CBvgV/14bd7a02d8.png)