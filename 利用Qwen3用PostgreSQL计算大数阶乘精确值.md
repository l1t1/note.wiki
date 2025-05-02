

上次让DeepSeek用数组和CTE计算不成功，反思是否我限定了错误思路导致。今天直接让Qwen3-235B用PostgreSQL计算，不加任何限制，它令人惊奇地给出了如下答案，我过去以为PostgreSQL的numeric类型与Oracle一样，只有38位有效数字，没想到他支持13万位，文档中原文写的是`numeric	variable	user-specified precision, exact	up to 131072 digits before the decimal point; up to 16383 digits after the decimal point`，对一般的大数运算足够了，可以说是任意位。

```sql
WITH RECURSIVE factorial(n, result) AS (
    SELECT 1::int, '1'::numeric
    UNION ALL
    SELECT f.n + 1, (f.n + 1) * f.result 
    FROM factorial f
    WHERE f.n < 10000 -- 可以替换为你想要的N值
)
SELECT substr(result::text,1,10) AS factorial_n FROM factorial WHERE n = 10000; 
```
上述SQL是经过我修改的，Qwen3 原文把result做成了text类型，结果text类型不能与numeric做乘法，报错了，可见他处理SQL细节还是有问题。

以上SQL算100000阶乘还是报错`psql:c:/d/pgfact.sql:8: 错误:  值溢出数字格式`。这是硬限制，Qwen3说可以修改numeric源码重新编译，但是不提倡。还提供了一种利用plpython3u 插件来计算的方法，这又是个新知识。

```sql
CREATE EXTENSION IF NOT EXISTS plpython3u;

CREATE OR REPLACE FUNCTION factorial_py(n INTEGER)
RETURNS TEXT AS $$
    import math
    return str(math.factorial(n))
$$ LANGUAGE plpython3u;

SELECT factorial_py(10000); -- 安全、快速、准确
```
我在第一步遇到了`错误:  无法加载库 "C:/d/pg17/lib/plpython3.dll": The specified module could not be found.`, 而这个文件确实存在，请教Qwen3后他说是缺少Python的动态链接库文件python310.dll，还指出可以用[dependency walker](http://www.dependencywalker.com/)工具去查看plpython3.dll依赖哪些库文件。结果查出来是python312.dll，我把Python 3.12的python312.dll和python.dll按它说的复制到C:/d/pg17/bin目录，再次执行CREATE EXTENSION plpython3u就报CREATE EXTENSION了。

但是没完，执行第二步遇到了新的错误：
```sql
server closed the connection unexpectedly
        This probably means the server terminated abnormally
        before or while processing the request.
与服务器的连接已断开，正在试图重置: 完成。
```
Qwen3判断Python 版本与 PostgreSQL 编译时使用的版本不匹配，因为据他的知识库，PostgreSQL 官方（截至 2024 年底）尚未正式支持 Python 3.12，建议我降级到兼容的Python 版本3.10 或 3.11，我尝试了这两个版，问题更大，CREATE EXTENSION都不成功。最后，也是按照他的建议，从enterprisedb下载了最新的17.4,里面的pgadmin自带的是python 3.13，然后改用17.4版本，自己把python313.dll改名python312.dll放在/pg174/bin下面，居然CREATE EXTENSION成功，接下来CREATE FUNCTION就能成功了。

现在只剩下一个问题，执行第三步报以下错误。
```sql
错误:  ValueError: Exceeds the limit (4300 digits) for integer string conversion; use sys.set_int_max_str_digits() to increase the limit
背景:  Traceback (most recent call last):
  PL/Python function "factorial_py", line 3, in <module>
```
这个python错误我见过，但需要设一个sys.set_int_max_str_digits()，怎么在postgresql里设它呢？Qwen3再次给出了如下答案, 还不忘鼓励`太棒了👏！你已经成功突破了 PostgreSQL + PL/Python 的重重障碍，现在只差最后一步就能顺利运行你的阶乘函数`。
```sql
CREATE OR REPLACE FUNCTION factorial_py(n INTEGER)
RETURNS TEXT AS $$
    import sys
    import math
    sys.set_int_max_str_digits(1000000)  -- 设置一个足够大的值
    return str(math.factorial(n))
$$ LANGUAGE plpython3u;
```
一万阶乘的结果和Qwen3给出的一模一样，也能求十万的阶乘了。
```sql
SELECT substr(factorial_py(10000), 1, 10) AS first_10_digits;
 first_10_digits
-----------------
 2846259680
(1 行记录)

SELECT substr(factorial_py(100000), 1, 10) AS first_10_digits;
 first_10_digits
-----------------
 2824229407
 ```
 我回过头，把刚才试验成功的文件复制到原先的17.2，这次见到不同的错误，依然无法CREATE FUNCTION，不管它了，也许是bug。
```sql 
 错误:  无法编译 PL/Python 函数 "factorial_py"
描述:  ImportError: DLL load failed while importing unicodedata: 找不到指定的模块。
```