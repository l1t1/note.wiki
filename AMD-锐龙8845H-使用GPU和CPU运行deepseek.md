看到一篇公众号文章《AMD 锐龙8745H/8845H 使用GPU运行deepseek指南》 [地址](https://mp.weixin.qq.com/s?__biz=MzI4Mzk5OTMxNQ==&mid=2247485111&idx=1&sn=ff4776899d07a06652cdc664355ed28b),

刚好我的AMD主机就符合，想尝试一下效果。但是文章中的步骤有点多，还要覆盖已有的文件，担心做错了就没可用的了。

正为难时，看到文章引用的https://github.com/likelovewant/ollama-for-amd/releases 中有这么一段话

>Note
>
>Install OllamaSetup.exe first in this release , 

>2nd, upzip ollama-windows-amd64.7z to replace the libs in C:\Users\usrname\AppData\Local\Programs\Ollama\lib\ollama  , 

>3rd, replace files in your Ollama program ROCm folder with the rocblas.dll and rocblas/library folder matches your GPU architecture with the correct ROCmlibs for 6.1.2 or ROCmlibs for 5.7 for ollama-windows-amd64-rocm5.7z .(eg. the file in C:\Users\usrname\AppData\Local\Programs\Ollama\lib\ollama

> **( or you may skip step 1 ,remove any ollama clients on your local , simply use 7z package with step 2 and step3. by run ./ollama serve )**

可以不覆盖原有的ollama安装。

于是下载了 https://github.com/likelovewant/ollama-for-amd/releases/download/v0.5.9/ollama-windows-amd64.7z 文件
把它解压缩到c:\d,它包含一个windows-amd64目录，里面包含ollama二进制文件和库文件。
先在windows任务管理器中找到2个运行ollama，把它们停止。
然后在cmd控制台输入ollama serve,从日志可观察到，它检测到了我的集成显卡，甚至第3步都省了。
```
library=rocm variant="" compute=gfx1103 driver=6.0 name="AMD Radeon 780M Graphics" total="7.6 GiB" available="7.5 GiB"
```
然后加载了3个尺寸的模型实验，用的是同一个问题：“天空为什么是蓝的？”
1.qwen2.5:0.5b
2.deepseek-r1:1.5b 
3.deepseek-r1:7b 

然后退出这个版本的ollama，启动原来安装的Ollama，位于C:\Users\lt\AppData\Local\Programs\Ollama
同样对这3个版本测试同一个问题。

GPU和CPU两种版本Ollama运行的效果比较如下表。


模型|ollama版本|模型加载时间|回答响应时间|空间占用
--|--|--|--|--
qwen2.5:0.5b|gpu|3.5329582s|1.7208831s|1.3 GB    100% GPU
deepseek-r1:1.5b|gpu|3.5491825s|11.1808934s|2.0 GB    100% GPU
deepseek-r1:7b|gpu|17.1932931s|1m10s|6.0 GB    100% GPU 
qwen2.5:0.5b|cpu|759.3151ms|1.6124991s|
deepseek-r1:1.5b|cpu|1.2993454s|13.7035574s|
deepseek-r1:7b|cpu|5.0732773s|59.9334499s|5.5 GB    100% CPU

可见cpu版本加载模型更快，回答问题和gpu版本基本相同，所以集成显卡没有必要用gpu版本。
