在deepseek输出的公式代码左右加上$符号，单行公式没有问题，用方括号的多行公式还显示不好。


源代码
```
$\frac{\sqrt{2}}{2}$
```
输出

$\frac{\sqrt{2}}{2}$

源代码
```
$\[
\sin^2(x) + \cos^2(x) = 1
\]
\[
\left(\frac{\sqrt{10}}{10}\right)^2 + \cos^2(x) = 1
\]
\[
\frac{10}{100} + \cos^2(x) = 1
\]
\[
\cos^2(x) = \frac{90}{100} = \frac{9}{10}
\]
\[
\cos(x) = -\frac{3}{\sqrt{10}} = -\frac{3\sqrt{10}}{10}
\]$
```
输出


$\[
\sin^2(x) + \cos^2(x) = 1
\]
\[
\left(\frac{\sqrt{10}}{10}\right)^2 + \cos^2(x) = 1
\]
\[
\frac{10}{100} + \cos^2(x) = 1
\]
\[
\cos^2(x) = \frac{90}{100} = \frac{9}{10}
\]
\[
\cos(x) = -\frac{3}{\sqrt{10}} = -\frac{3\sqrt{10}}{10}
\]$
