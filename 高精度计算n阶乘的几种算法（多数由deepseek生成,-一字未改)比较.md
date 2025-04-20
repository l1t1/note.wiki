```python
#高精度计算n阶乘的几种算法（多数由deepseek生成, 一字未改)
#python除了把gmp的数值转字符串异常高速以外，其他转化python自有的整数类型基本用时相同
#python的高精度乘法估计内部采用了karatsuba乘法，速度已经很快
import sys
sys.set_int_max_str_digits(0)

import time
import gmp

import math

"""
gmp.factorial(100000)
0.00714111328125
456574 28242294079603478742
0.025794506072998047
math.factorial(100000)
0.10549569129943848
456574 28242294079603478742
0.21619510650634766
fac(100000)
1.9815337657928467
456574 28242294079603478742
2.0930352210998535
pypy.factorial(100000)
0.10667586326599121
456574 28242294079603478742
0.2169666290283203
factorial_using_heap(100000)
0.1919567584991455
456574 28242294079603478742
0.30200648307800293
factorial_by_prime_factors(100000)
0.14940857887268066
456574 28242294079603478742
0.25935888290405273
factorial_by_prime_factors_shift2(100000)
0.13983464241027832
456574 28242294079603478742
0.24919676780700684
factorial_product_tree(100000)
0.1547222137451172
456574 28242294079603478742
0.2639498710632324
factorial_product_tree_random(100000)
0.16257095336914062
456574 28242294079603478742
0.2723419666290283
"""


print("gmp.factorial(100000)")
t=time.time();f=gmp.factorial(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);

print("math.factorial(100000)")
t=time.time();f=math.factorial(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);


#原始的定义，朴素的乘法
def fac(n):
    s=1
    for i in range(2, n+1):
        s*=i
    return s

print("fac(100000)")
t=time.time();f=fac(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);


#/pypy3.11-v7.3.19-src/pypy/module/math/app_math.py
import sys
try:
    from _operator import index
except ImportError:
    pass      # for tests only

def factorial(x):
    """factorial(x) -> Integral

    "Find x!. Raise a ValueError if x is negative or non-integral."""
    if '__index__' not in dir(x):
        raise TypeError("'%s' object cannot be interpreted as an integer" % type(x).__name__)
    if x > sys.maxsize:
        raise OverflowError("Too large for a factorial")

    if x <= 100:
        if x < 0:
            raise ValueError("x must be >= 0")
        res = 1
        for i in range(2, x + 1):
            res *= i
        return res

    # Experimentally this gap seems good
    gap = max(100, x >> 7)
    def _fac_odd(low, high):
        if low + gap >= high:
            t = 1
            for i in range(low, high, 2):
                t *= i
            return t

        mid = ((low + high) >> 1) | 1
        return _fac_odd(low, mid) * _fac_odd(mid, high)

    def _fac1(x):
        if x <= 2:
            return 1, 1, x - 1
        x2 = x >> 1
        f, g, shift = _fac1(x2)
        g *= _fac_odd((x2 + 1) | 1, x + 1)
        return (f * g, g, shift + x2)

    res, _, shift = _fac1(x)
    return res << shift

print("pypy.factorial(100000)")
t=time.time();f=factorial(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);

# deepseek提示词：请用python的优先队列实现求阶乘，要求每次从队列顶部取最小的两个数相乘，当只有一个数则返回此数
import heapq

def factorial_using_heap(n):
    if n < 0:
        raise ValueError("阶乘只定义在非负整数")
    if n == 0 or n == 1:
        return 1
    
    # 创建一个最小堆，并插入1到n的所有数字
    heap = list(range(1, n + 1))
    heapq.heapify(heap)
    
    while len(heap) > 1:
        # 取出最小的两个数
        a = heapq.heappop(heap)
        b = heapq.heappop(heap)
        
        # 计算它们的乘积并放回堆中
        product = a * b
        heapq.heappush(heap, product)
    
    # 堆中剩下的最后一个数就是阶乘结果
    return heap[0]

		
print("factorial_using_heap(100000)")
t=time.time();f=factorial_using_heap(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);



import heapq
import math
# deepseek提示词：请用python的分解质因数实现求阶乘，用筛法求质数，用快速幂求幂，把质因数的幂放入优先队列，其中大于n/2的质因数直接放入优先队列，要求每次从队列顶部取最小的两个数相乘，当只有一个数则返回此数

def sieve_of_eratosthenes(n):
    """筛法求质数"""
    if n < 2:
        return []
    sieve = [True] * (n + 1)
    sieve[0] = sieve[1] = False
    for i in range(2, int(math.sqrt(n)) + 1):
        if sieve[i]:
            sieve[i*i :: i] = [False] * len(sieve[i*i :: i])
    return [i for i, is_prime in enumerate(sieve) if is_prime]

def fast_pow(base, exponent):
    """快速幂算法"""
    result = 1
    while exponent > 0:
        if exponent % 2 == 1:
            result *= base
        base *= base
        exponent = exponent // 2
    return result

def factorial_by_prime_factors(n):
    """使用分解质因数法计算阶乘"""
    if n < 0:
        raise ValueError("阶乘只定义在非负整数")
    if n == 0 or n == 1:
        return 1
    
    # 获取所有小于等于n的质数
    primes = sieve_of_eratosthenes(n)
    
    # 计算每个质数在n!中的幂次
    heap = []
    half_n = n // 2
    
    for p in primes:
        if p > n:
            break
        if p > half_n:
            # 大于n/2的质数直接加入堆中，幂次为1
            heapq.heappush(heap, p)
        else:
            # 计算质数p在n!中的幂次
            exponent = 0
            current = n
            while current > 0:
                current = current // p
                exponent += current
            # 将p^exponent加入堆中
            heapq.heappush(heap, fast_pow(p, exponent))
    
    # 合并堆中的元素
    while len(heap) > 1:
        a = heapq.heappop(heap)
        b = heapq.heappop(heap)
        heapq.heappush(heap, a * b)
    
    return heap[0]


print("factorial_by_prime_factors(100000)")
t=time.time();f=factorial_by_prime_factors(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);

#在分解质因数法基础上对2的幂使用移位代替
def factorial_by_prime_factors_shift2(n):
    """使用分解质因数法计算阶乘"""
    if n < 0:
        raise ValueError("阶乘只定义在非负整数")
    if n == 0 or n == 1:
        return 1
    
    # 获取所有小于等于n的质数
    primes = sieve_of_eratosthenes(n)
    
    # 计算每个质数在n!中的幂次
    heap = []
    half_n = n // 2
    shift=0
    for p in primes:
        if p > n:
            break
        if p > half_n:
            # 大于n/2的质数直接加入堆中，幂次为1
            heapq.heappush(heap, p)
        else:
            # 计算质数p在n!中的幂次
            exponent = 0
            current = n
            while current > 0:
                current = current // p
                exponent += current
            # 将p^exponent加入堆中
            if p>2:
                heapq.heappush(heap, fast_pow(p, exponent))
            else:
                shift =exponent
                    
    
    # 合并堆中的元素
    while len(heap) > 1:
        a = heapq.heappop(heap)
        b = heapq.heappop(heap)
        heapq.heappush(heap, a * b)
    
    return heap[0]<<shift


print("factorial_by_prime_factors_shift2(100000)")
t=time.time();f=factorial_by_prime_factors_shift2(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);


# deepseek提示词：请用python递归乘积树法求阶乘，把n个数平均分成两个区间，对每个区间再递归分成两个区间，区间大小为2时直接相乘，然后从递归返回，逐个相乘合并
def factorial_product_tree(n):
    """使用递归乘积树法计算阶乘"""
    if n < 0:
        raise ValueError("阶乘只定义在非负整数")
    if n == 0 or n == 1:
        return 1
    
    # 生成1到n的列表
    numbers = list(range(1, n + 1))
    
    def product_tree(nums):
        """递归构建乘积树"""
        length = len(nums)
        if length == 1:
            return nums[0]
        if length == 2:
            return nums[0] * nums[1]
        
        # 将数组分成两半
        mid = length // 2
        left = nums[:mid]
        right = nums[mid:]
        
        # 递归计算左右子树的乘积
        left_product = product_tree(left)
        right_product = product_tree(right)
        
        # 返回两个子树的乘积
        return left_product * right_product
    
    return product_tree(numbers)

print("factorial_product_tree(100000)")
t=time.time();f=factorial_product_tree(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);

import random

#在deepseek代码基础上，增加一行random.shuffle()打乱列表顺序
def factorial_product_tree_random(n):
    """使用递归乘积树法计算阶乘, 打乱列表顺序"""
    if n < 0:
        raise ValueError("阶乘只定义在非负整数")
    if n == 0 or n == 1:
        return 1
    
    # 生成1到n的列表
    numbers = list(range(1, n + 1))
    # 打乱列表顺序
    random.shuffle(numbers)
    def product_tree(nums):
        """递归构建乘积树"""
        length = len(nums)
        if length == 1:
            return nums[0]
        if length == 2:
            return nums[0] * nums[1]
        
        # 将数组分成两半
        mid = length // 2
        left = nums[:mid]
        right = nums[mid:]
        
        # 递归计算左右子树的乘积
        left_product = product_tree(left)
        right_product = product_tree(right)
        
        # 返回两个子树的乘积
        return left_product * right_product
    
    return product_tree(numbers)


print("factorial_product_tree_random(100000)")
t=time.time();f=factorial_product_tree_random(100000);print(time.time()-t);s=str(f);print(len(s),s[:20]);print(time.time()-t);
```