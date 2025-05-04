

最近研究大整数运算，在博客园看到如下[浅谈 BigInteger](https://www.cnblogs.com/skyivben/archive/2008/07/13/1241681.html), 作者说它只有区区 335 行，该有的功能基本上都有了。实现了基本的算术运算和逻辑运算，还实现了 Pow 和 Sqrt 方法。
这个程序是用c#编写的，将其内容复制粘贴到一个BigInteger.cs文件, 行号用UltraEdit的列操作处理掉。另几个测试函数也依原样复制到相应文件, 都以Test开头。
因为我们只测试Skyiv.Numeric的BigInteger，所以TestMain.cs改为如下内容
```
using System;

 namespace Skyiv
 {
   class TestMain
   {
     static void Main()
     {
       string s2 = new TestSkyivBigInteger().Run(20);

       Console.WriteLine(s2);
     }
   }
 }
```
然后编辑一个批处理文件setpath.bat, 内容：
```
set path=%path%;C:\Windows\Microsoft.NET\Framework\v4.0.30319
```
然后在cmd窗口输入setpath, 就可以在任何目录下用csc命令编译cs文件了。
编译命令行为
```
csc -define:DEBUG -optimize -out:File2.exe BigInteger.cs Test*.cs
```
编译完成后，执行File2，输出
```
Skyiv.TestSkyivBigInteger?  3.8971220?256,142
1593226182121832392496925637014..
```