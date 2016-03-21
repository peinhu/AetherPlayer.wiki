  
[>>WordPress插件版<<](https://github.com/peinhu/AetherPlayer-wordpress)
#AetherPlayer
![aetherplayer](http://www.2ndrenais.com/aetherplayer1.png)  
**AetherPlayer**是一个类CD的轻量HTML5播放器，特别适合博客及个人站点使用。  
它漂亮得不像……咳，这边吹牛的话就不说了。  
安装AetherPlayer简单到只需要为你的文件添加一行代码。  
[查看DEMO](http://www.2ndrenais.com/aetherplayer/index.html)
#特点
* 自动加载 : 只需要添加引导文件，剩余的都会在运行时自动加载。
* 延迟加载 : 所有AetherPlayer相关文件都会在你原有页面全部完成后才会加载，完全不必担心影响原有页面的加载速度。
* 自定义配置 : 你可以在配置中更改默认的位置，播放模式，debug等参数。
* 预加载 : 播放列表中所有专辑封面图会在播放器初始化时开始顺序加载，即在播放到对应的曲目之前，封面图就已加载完毕。
* 无jQuery : 由于jQuery文件太过臃肿并且可能引起兼容问题，AetherPlayer现在使用原生JavaScript来取消对jQuery的依赖。

#用法
0) 把整个文件夹拷贝到你的项目中，你可以把它放到任意位置。  

1) 将`AetherPlayer_bootstrap.js`引入到你想要添加AetherPlayer的页面文件, AetherPlayer相当智能以至于它能够自动为你导入剩余的文件。  
  
  例 `<script src="assets/aetherplayer/js/AetherPlayer_bootstrap.js"></script>`  

2) 在`js/playlist.js`中编辑播放列表。  
  
  例 `var playList=[{'artist':'Adele','songName':'rolling in the deep','songURL':'http://www.xxx.com/path/to/song/rolling_in_the_deep.mp3','songCover':'http://www.xxx.com/path/to/album/rolling_in_the_deep.jpg'},];`  

3) 享受音乐吧:)  
  
  提示:在这之前你可以在`js/AetherPlayer.js`中更改相关初始配置。
#许可证
AetherPlayer使用GPLv2许可证, 查看LICENCE文件以获得更多信息。

