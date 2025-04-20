引导deepseek实现一个高效算圆周率π的高精度算法
```
#提示词：请用Ramanujan算法写出计算高精度Pi的python程序

#deepseek正确给出了公式1/π = (2√2)/9801 * Σ_{k=0}^∞ [(4k)!(1103+26390k)] / [(k!)^4 * 396^(4k)]，但在代码中使用了完全不同的其他参数

#提示词：答案不对，程序中用到的数字和你给出的公式对不上

#deepseek正确给出了程序，其中计算阶乘用了手写的函数。

#提示词：这个程序正确算出了前100位，但在算10000位时超过递归限制，我想改用math.factorial()计算阶乘，怎么使它能和Decimal运算呢

#deepseek正确给出了程序，其中计算阶乘用了Decimal(math.factorial()), 计算10000位用时4.42秒。

#提示词：Chudnovsky 公式和ramanujan计算pi相同位数哪个更快？

#deepseek给出了两种算法的程序，并提供了比对函数，算1000位都能对上，算10000位，Chudnovsky: 2.338s，Ramanujan: 4.418s。但是结果太长了，不知从哪一位开始不同

#提示词：这个程序正确算出了1000位pi，但是10000位时两者返回的结果不同，我现有正确的结果保存在truepi.txt文件中，请写一个将计算结果与文件比较的函数，参数是算出的值，如果不同，指出从哪位开始不同

#deepseek给出了与文件比对的程序，执行结果很不错，pi_chud: 匹配，pi_rama: 第9996位出错。

#提示词：比较了，结果如下，请修正Ramanujan精度并用gmp库改写这两个算法，我安装的是python-gmp  v0.3.1，需要import gmp，谢谢。
Chudnovsky: 2.330s
Ramanujan: 4.420s
pi_chud: 匹配
pi_rama: 第9996位出错

#这里经过了几轮反复，主要是我的python-gmp库缺东西(gihub 3星)，又重新装了它推荐的gmpy2(gihub 543星)。

#提示词：我的gmp库不完整，我又pip install gmpy2安装了 gmpy2-2.2.1然后运行上一版本的代码,报错module 'gmpy2' has no attribute 'set_default_prec'，我用dir()检查它的set方法只有'set_context', 'set_exp', 'set_sign'，没有set_default_prec

```
# deepseek给出了如下程序，文件比对我沿用前面的函数，手工添加：
```python
import gmpy2
from gmpy2 import mpz, mpfr, sqrt, factorial
import time

def chudnovsky_gmpy2(digits):
    """gmpy2优化的Chudnovsky算法"""
    # 设置精度（二进制位数，digits*3.32 ≈ 二进制位数）
    gmpy2.get_context().precision = int(digits * 3.32 + 20)
    
    C = mpfr(426880) * sqrt(mpfr(10005))
    sum_term = mpfr(0)
    
    for k in range(digits // 14 + 2):
        k_val = mpz(k)
        num = factorial(6*k_val) * (mpz(13591409) + mpz(545140134)*k_val)
        den = factorial(3*k_val) * (factorial(k_val)**3) * mpz(-262537412640768000)**k_val
        sum_term += mpfr(num) / mpfr(den)
    
    pi = C / sum_term
    return format(pi, f".{digits}f")

def ramanujan_gmpy2(digits):
    """gmpy2优化的Ramanujan算法"""
    gmpy2.get_context().precision = int(digits * 3.32 + 20)
    
    C = mpfr(2) * sqrt(mpfr(2)) / mpfr(9801)
    sum_term = mpfr(0)
    
    for k in range(digits // 8 + 2):
        k_val = mpz(k)
        num = factorial(4*k_val) * (mpz(1103) + mpz(26390)*k_val)
        den = factorial(k_val)**4 * mpz(396)**(4*k_val)
        sum_term += mpfr(num) / mpfr(den)
    
    pi = mpfr(1) / (C * sum_term)
    return format(pi, f".{digits}f")

# 测试函数
def test_pi_algorithms():
    digits = 10000  # 测试1000位
    print(f"计算 {digits} 位π值...")
    
    # Chudnovsky测试
    start = time.time()
    pi_chud = chudnovsky_gmpy2(digits)
    chud_time = time.time() - start
    
    # Ramanujan测试
    start = time.time()
    pi_rama = ramanujan_gmpy2(digits)
    rama_time = time.time() - start
    
    print(f"\nChudnovsky: {chud_time:.3f}s")
    print(f"Ramanujan: {rama_time:.3f}s")
    
    # 验证前50位
    known_pi = "3.14159265358979323846264338327950288419716939937510"
    print("\n前50位验证:")
    print("参考值: ", known_pi)
    print("Chudnovsky:", pi_chud[:52])
    print("Ramanujan: ", pi_rama[:52])
    
    # 验证一致性
    #assert pi_chud == pi_rama[:digits+2]
    is_ok, pos = compare_with_truepi(str(pi_chud))
    print(f"pi_chud: {'匹配' if is_ok else f'第{pos}位出错'}")  # 应输出"匹配"
    is_ok, pos = compare_with_truepi(str(pi_rama))
    print(f"pi_rama: {'匹配' if is_ok else f'第{pos}位出错'}")  # 应输出"匹配"
    print("验证一致性完成")

def compare_with_truepi(computed_pi, truepi_file="c:/d/truepi.txt"):
    """
    比较计算出的π值与参考文件，返回差异位置
    
    参数:
        computed_pi: 计算出的π值字符串（含小数点，如"3.1415..."）
        truepi_file: 存储真实π值的文件路径
    
    返回:
        (is_correct, diff_position) 
        is_correct: 是否完全匹配
        diff_position: 第一个差异的位置（从0开始计数，包含小数点）
                     如果完全匹配则返回-1
    """
    # 读取参考π值
    with open(truepi_file, "r") as f:
        true_pi = f.read().strip()
    
    # 标准化格式：移除换行符/空格，确保小数点存在
    computed_pi = computed_pi.strip()
    true_pi = true_pi.strip()
    
    if not computed_pi.startswith("3.") or not true_pi.startswith("3."):
        raise ValueError("π值格式必须为'3.1415...'")
    
    # 逐字符比较
    min_len = min(len(computed_pi), len(true_pi))
    for i in range(min_len):
        if computed_pi[i] != true_pi[i]:
            return (False, i)
    
    # 检查长度差异
    #if len(computed_pi) != len(true_pi):
    #    return (False, min_len)
    
    return (True, -1)

#if __name__ == "__main__":
    # 设置gmpy2全局上下文（可选）
    #ctx = gmpy2.get_context()
    #ctx.precision = 3500  # 默认精度，会被函数覆盖
test_pi_algorithms()
```
10000位的运算结果如下，比Decimal版本速度提高了一倍, 虽然Ramanujan还有误差，已经很好了。
```
计算 10000 位π值...

Chudnovsky: 0.920s
Ramanujan: 1.564s

前50位验证:
参考值:  3.14159265358979323846264338327950288419716939937510
Chudnovsky: 3.14159265358979323846264338327950288419716939937510
Ramanujan:  3.14159265358979323846264338327950288419716939937510
pi_chud: 第10001位出错
pi_rama: 第9996位出错
验证一致性完成
```
不明白为何Chudnovsky的Decimal版本getcontext().prec = digits + 10就算对了，gmpy2版本gmpy2.get_context().precision = int(digits * 3.32 + 10)还是有误差。。
