

duckdb 提供了[http client插件](https://duckdb.org/community_extensions/extensions/http_client.html)，而ollama 提供了 http协议的REST API，把这两者结合，就可以用大模型批量生成已有问题的解答并存入数据库文件。

操作步骤：
1.启动ollama
```
ollama serve
```
2.用curl测试REST API
```
curl http://localhost:11434/
```
返回`Ollama is running`则表明ollama监听正常。注意如果在容器中运行ollama，在容器外用curl访问, 则需要在运行容器时加上`--network host`。

在linux环境中输入：
```
curl http://localhost:11434/api/chat -d '{
  "model": "deepseek-r1:1.5b",
  "messages": [
    { "role": "user", "content": "你是谁" }
  ],
  "stream": false
}'
```
在windows环境中不支持输入多行命令，要把-d参数内容(不含单引号)写入文件a.json, 然后输入：
```
curl http://localhost:11434/api/chat -d @a.json
```
以上命令返回如下响应
```
{"model":"deepseek-r1:1.5b","created_at":"2025-02-22T00:51:30.7930278Z","message":{"role":"assistant","content":"\u003cthink\u003e\n\n\u003c/think\u003e\n\n您好！我是由中国的深度求索（DeepSeek）公司开发的智能助手DeepSeek-R1。如您有任何任何 问题，我会尽我所能为您提供帮助。"},"done_reason":"stop","done":true,"total_duration":2168808400,"load_duration":1330808300,"prompt_eval_count":5,"prompt_eval_duration":32000000,"eval_count":40,"eval_duration":803000000}
```
3.启动duckdb并安装加载插件
```sql
INSTALL http_client FROM community;
load http_client;
```
如果duckdb无法访问互联网，也可手工下载`http://community-extensions.duckdb.org/v1.2.0/linux_arm64/http_client.duckdb_extension.gz`，然后`INSTALL 'http_client.duckdb_extension.gz';`

4.测试插件访问ollama
```sql
D .mode list
D SELECT http_get('http://localhost:11434/api/chat')r;
r
{ "status": 404, "reason": "Not Found", "body": "404 page not found" }
```
5.将curl语法改写成http client插件语法
```sql
D SELECT http_post('http://localhost:11434/api/chat',headers => MAP {
                    'accept': 'application/json',
                  },
                  params =>  {
                    'model':'deepseek-r1:1.5b',
                    'messages':[{'role':'user','content':'你是谁'}],
                    'stream': false
                  })a;
```
注意params =>后不能有MAP关键字，因为duckdb的MAP需要每个键值对的值具有相同类型，这里的值类型不同，语法检查就会报错，不含MAP的{}是结构类型，允许不同的值类型。此步骤返回与第2步相同的结果。                  
6.从响应中提取有用信息
这里仿照http client插件的示例，从message中提取出content。
```sql
set threads=1;
.mode list 
with a as(
SELECT q, http_post('http://localhost:11434/api/chat',headers => MAP {
                       'accept': 'application/json',
                     },
                     params =>  {
                       'model':'deepseek-r1:1.5b',
                       'messages':[{'role':'user','content':q}],
                       'stream': false
                     })res from (select '你是谁'q union all select '1+1')
)
select q,unnest( from_json(((res->>'body')::JSON)->'message','{"content": "VARCHAR"}'))from a;
```
把duckdb的线程数设为1，防止冲突导致答题失败。这个sql读取2个问题（“你是谁”和“1+1”），mode设为list返回如下内容，并把json响应中的\n显示为换行：
```
q|content
你是谁|<think>

</think>

您好！我是由中国的深度求索（DeepSeek）公司开发的智能助手DeepSeek-R1。如您有任何任何问题，我会尽我所能为您提供帮助。
1+1|<think>

</think>

**1 + 1 = 2**

When you add one to another one, you get two. This is a fundamental concept in arithmetic.
```
