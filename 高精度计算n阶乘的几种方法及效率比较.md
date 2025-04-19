

```python
1.用字符串存储每一位，用逢十进一的方法，最慢
2.用整型数组存储，每个元素存储9位十进制数，用逢十亿进一的方法（优点，输出十进制字符串快，缺点，十进制移位不易实现，用乘以乘2的幂替代速度慢）
2.1用普通乘法（时间复杂度约log(n^2)），计算1万阶乘约1秒
2.2用karatsuba乘法（时间复杂度约log(n^1.58)）, 左右均衡时性能最好，以下变换都围绕均衡展开
2.2.1按数字顺序二分递归，计算10万阶乘计算和输出共约1秒, 随机顺序二分递归稍好，快1/10
2.2.2按数字顺序合并相乘为1G以内的整数，二分递归
2.2.3分解质因数，按质因数的幂合并，乘方用快速幂算法计算后排序，大于n/2的质因数指数均为1，直接存储。优先队列每次取最小的两个数的乘积
3.用整型数组存储，每个元素存储30位二进制数，用逢1G进一的方法（优点，二进制移位快, 难点，输出十进制字符串要用高精度分治除法，如burnikel）
3.1分解为2的幂和不含2的因数，最后乘2的幂用二进制移位实现，其余二分递归（业界通用做法，比如python和pypy），计算约0.2秒，输出2秒
4.用成品软件（优点，计算和转字符串都很快）
4.1用python的math.factorial()计算和str()输出
4.2用gmp库的mpz_fac_ui()计算和mpz_get_str输出
5.失败尝试
5.1用整型数组双进制存储，用逢1G进一的存储计算，再用逢十亿进一的存储输出十进制字符串。原因，进制转化需要十进制移位、除法和取余，比计算时间更长，除法需要分治，不好实现也很慢。

附录：
用gmp模块计算factorial(100000)和fib(2000000)
用python的math模块计算factorial(100000)
用快速加倍算法和矩阵乘法计算fib(2000000)


import sys
sys.set_int_max_str_digits(0)

import time
import gmp

t=time.time();f=gmp.fib(2000000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);
"""
0.003093242645263672
417975 85312949175076415430
0.02175116539001465
"""

t=time.time();f=math.factorial(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);
"""
0.1044309139251709
456574 28242294079603478742
0.2145977020263672
"""

t=time.time();f=gmp.factorial(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);
"""
0.0056154727935791016
456574 28242294079603478742
0.024372339248657227
"""

def fib(n):
    return recursive(n)[1]

def recursive(n):
    # calculate f(n+1) and f(n)
    if n == 0:
        return 1, 0
    
    q, r = divmod(n, 2)
    f2, f1 = recursive(q) # f2 is the larger one
    f2, f1 = f1 ** 2 + f2 ** 2, f1 * (2 * f2 - f1)
    if r == 0:
        return f2, f1
    return f1 + f2, f2


t=time.time();f=fib(2000000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);
"""
0.12970328330993652
417975 85312949175076415430
0.23601317405700684
"""
def fib2(n):
    A = [[1, 1], [1, 0]]
    power(A, n-1)
    return A[0][0]

def power(A, n):
    if n < 2:
        return A
    q, r = divmod(n, 2)
    power(A, q)
    multiply(A, A)
    if r != 0:
        multiply(A, [[1, 1], [1, 0]])
        
def multiply(A, B):
    x = A[0][0] * B[0][0] + A[0][1] * B[1][0]
    y = A[0][0] * B[0][1] + A[0][1] * B[1][1]
    z = A[1][0] * B[0][0] + A[1][1] * B[1][0]
    w = A[1][0] * B[0][1] + A[1][1] * B[1][1]

    A[0][0] = x
    A[0][1] = y
    A[1][0] = z
    A[1][1] = w


t=time.time();f=fib2(2000000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);
"""
0.40749573707580566
417975 85312949175076415430
0.5117483139038086
"""
```