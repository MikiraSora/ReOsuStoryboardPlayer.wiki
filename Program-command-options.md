|选项|值类型|对应的config.ini名称|Description|
|---------|----------|----------|----------|
|-help| ||显示帮助文本|
|-width -w|uint|Width|窗口宽度|
|-height -h|uint|Height|窗口高度|
|-multi_instance_render -mtr|uint|DrawCallInstanceCountMax|多实例渲染最大物件数量|
|-folder -f|string||指定加载的SB文件夹|
|-parallel_update_limit -pu|uint|ParallelUpdateObjectsLimitCount|使用并行更新物件阙值(当同屏物件数量超过这个值会并行计算物件)|
|-enable_timestamp| |EnableTimestamp|启用时间平滑插值计算，对于高帧率会画面会更加丝滑流畅，但对低帧率可能出现音画不同步现象|
|-mini| |MiniMode|启用迷你模式，不会显示输出任何信息,以及不显示多余窗口|
|-disable_split| |EnableSplitMoveScaleCommand|禁止播放器在SB解析的时候,将Scale和Move命令分别转换成VectorScale和MoveX/MoveY命令|
|-fun_reverse_easing| |FunReverseEasing|反转命令的缓动函数|
|-enable_runtime_optimze||EnableRuntimeOptimzeObjects|允许播放器使用各种运行时优化功能，但可能会增加解析时间以及占用大量的内存|
|-parse|"osb"或"osu"||将播放器解析好的SB内容再输出到文件上,通常用于过滤含有变量的SB代码|
|-parse_output|string||指定解析好的SB内容保存文件路径|

