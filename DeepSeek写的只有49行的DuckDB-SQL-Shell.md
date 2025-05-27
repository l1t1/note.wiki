
我给他一个示例程序，让他`改写成允许用户输入一行sql,然后输出结果。并等待用户继续输入下一条，直到用户输入exit;`，输出如下, 
其中`functions/sum_count.hpp`是来自[这个项目](https://github.com/Angus-Toms/QuackML/)：
```c++
#include "duckdb.hpp"
#include "functions/sum_count.hpp"
#include <iostream>
#include <string>

using namespace duckdb;
using namespace std;

int main() {
    // 初始化数据库和连接
    DuckDB db("/par/test.db");
    Connection con(db);

    // 注册自定义函数
    con.BeginTransaction();
    auto &catalog = Catalog::GetSystemCatalog(*con.context);    
    quackml::SumCount::RegisterFunction(con, catalog);
    con.Commit();

    cout << "DuckDB SQL Shell (enter 'exit;' to quit)" << endl;
    cout << "========================================" << endl;

    string query;
    while (true) {
        // 读取用户输入
        cout << "duckdb> ";
        getline(cin, query);

        // 检查退出条件
        if (query == "exit;") {
            break;
        }

        // 执行查询
        try {
            auto result = con.Query(query);
            
            // 打印结果
            if (result) {
                result->Print();
            }
        } catch (const exception &e) {
            cerr << "Error: " << e.what() << endl;
        }
    }

    cout << "Goodbye!" << endl;
    return 0;
}
```

编译命令行如下
```bash
export LIBRARY_PATH=/par/duck/build/src
export LD_LIBRARY_PATH=/par/duck/build/src

g++ -std=c++17 -o main3 ../main3.cpp functions/sum_count.cpp -lduckdb -I include -I /par/duck/src/include
```
执行效果如下，功能挺强的。
```bash
./main3
DuckDB SQL Shell (enter 'exit;' to quit)
========================================
duckdb> exit;
Goodbye!
root@6ae32a5ffcde:/par/src# ./main3
DuckDB SQL Shell (enter 'exit;' to quit)
========================================
duckdb> SELECT sum_count(1234567);
sum_count(1234567)
MAP(VARCHAR, DOUBLE)
[ Rows: 1]
{sum=1234567.0, count=1.0}


duckdb> SELECT sum_count(val) FROM (VALUES (1, 110000000), (1, 222222222), (2, 33)) AS t(a, val) group by a;
sum_count(val)
MAP(VARCHAR, DOUBLE)
[ Rows: 2]
{sum=33.0, count=1.0}
{sum=332222222.0, count=2.0}


duckdb> select * from numbers;
id      value
INTEGER VARCHAR
[ Rows: 3]
1       12345678901234567890
2       123
3       456

--数据类型不匹配时，能自动根据函数名找候选的函数来提示
duckdb> SELECT sum_count(value) from numbers;
Binder Error: No function matches the given name and argument types 'sum_count(VARCHAR)'. You might need to add explicit type casts.
        Candidate functions:
        sum_count(DOUBLE) -> MAP


LINE 1: SELECT sum_count(value) from numbers;
               ^

duckdb> SELECT sum_count(value::double) from numbers;
sum_count(CAST("value" AS DOUBLE))
MAP(VARCHAR, DOUBLE)
[ Rows: 1]
{sum=1.2345678901234567e+19, count=3.0}

--自动适应group by
duckdb> select id, sum_count(value::double) from numbers group by id;
id      sum_count(CAST("value" AS DOUBLE))
INTEGER MAP(VARCHAR, DOUBLE)
[ Rows: 3]
1       {sum=1.2345678901234567e+19, count=1.0}
2       {sum=123.0, count=1.0}
3       {sum=456.0, count=1.0}

--自动变成分析函数
duckdb> select id, sum_count(value::double) over() from numbers;
id      sum_count(CAST("value" AS DOUBLE)) OVER ()
INTEGER MAP(VARCHAR, DOUBLE)
[ Rows: 3]
1       {sum=1.2345678901234567e+19, count=3.0}
2       {sum=1.2345678901234567e+19, count=3.0}
3       {sum=1.2345678901234567e+19, count=3.0}


duckdb> select id, sum_count(value::double) over(order by id) from numbers;
id      sum_count(CAST("value" AS DOUBLE)) OVER (ORDER BY id)
INTEGER MAP(VARCHAR, DOUBLE)
[ Rows: 3]
1       {sum=1.2345678901234567e+19, count=1.0}
2       {sum=1.2345678901234567e+19, count=2.0}
3       {sum=1.2345678901234567e+19, count=3.0}

--写错语法会报错
duckdb> insert into numbers select 4,'888
Parser Error: unterminated quoted string at or near "'888"

LINE 1: insert into numbers select 4,'888
                                     ^
--支持DML
duckdb> insert into numbers select 4,'888';
Count
BIGINT
[ Rows: 1]
1


duckdb> select id, sum_count(log(value::double)) over(order by id) from numbers;
id      sum_count(log(CAST("value" AS DOUBLE))) OVER (ORDER BY id)
INTEGER MAP(VARCHAR, DOUBLE)
[ Rows: 4]
1       {sum=19.0, count=1.0}
2       {sum=21.0, count=2.0}
3       {sum=23.0, count=3.0}
4       {sum=25.0, count=4.0}


--能输出执行计划
duckdb> explain select id, sum_count(log(value::double)) over(order by id) from numbers;
explain_key     explain_value
VARCHAR VARCHAR
[ Rows: 1]
physical_plan   
┌───────────────────────────┐
│         PROJECTION        │
│    ────────────────────   │
│             id            │
│             #2            │
│                           │
│          ~4 Rows          │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│         PROJECTION        │
│    ────────────────────   │
│             #0            │
│             #1            │
│             #2            │
│                           │
│          ~4 Rows          │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│           WINDOW          │
│    ────────────────────   │
│        Projections:       │
│  sum_count(log(CAST(value │
│  AS DOUBLE))) OVER (ORDER │
│    BY id ASC NULLS LAST)  │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│         SEQ_SCAN          │
│    ────────────────────   │
│       Table: numbers      │
│   Type: Sequential Scan   │
│                           │
│        Projections:       │
│             id            │
│           value           │
│                           │
│          ~4 Rows          │
└───────────────────────────┘
```