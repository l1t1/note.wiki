```python
#用Python UDF调用gmp库实现duckdb高精度运算
import duckdb
from duckdb.typing import *
import gmpy2

con = duckdb.connect()

def mpz_mul(a, b):
     return str(gmpy2.mul(gmpy2.mpz(a), gmpy2.mpz(b)))
#注册UDF
con.create_function("mpz_mul", mpz_mul, [VARCHAR, VARCHAR], VARCHAR, null_handling="special")

print(con.sql("select mpz_mul('123', '456')"))

#计算100!
s="""
with recursive t as (select 1 n, 1::varchar f
union all select n+1,mpz_mul(f, (n+1)::varchar) from t where n<100)
select n||'!='||f from t where n=100;
"""
print(con.sql(s))
```