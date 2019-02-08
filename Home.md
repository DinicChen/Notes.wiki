# 蔡勒公式的推导

为了推算某年某月某天的星期序号，首先要选取一个“原点”日期作为计算起点，求得该天和“原点”日期之间相差的天数，用 7 除这个天数，余数就表示该天的星期序号在原点日期的星期序号之后多少天。理想的原点日期应该满足：

1. 正好是某年的最后一天
2. 正好是星期日

这样既方便求相差的天数，得到的余数又正好等于星期序号。这个理想的原点日期就是公元元年 12 月 31 号。
<br>

设：

>所求的日期为 y 年 m 月 d 日, 表示为 m/d/y,<br>
 原点到 m/d/y 的总天数为 D,<br>
 原点到 y 年年尾的总天数为 D1,<br>
 y 年年头到 m/d/y的总天数为 D2,<br>
 y 年年头到 y 年 m 月的前一个月总天数为 D3,<br>
 原点到 y 年的闰年总数为 L

根据闰年的定义，可得：

<img src="http://latex.codecogs.com/gif.latex?L=\left \lfloor\frac{y}{4}\right \rfloor-\left \lfloor\frac{y}{100}\right \rfloor+\left \lfloor\frac{y}{400}\right \rfloor"/>
<br>

<img src="http://latex.codecogs.com/gif.latex?D1=y\times365+L=y\times365+\left \lfloor\frac{y}{4}\right \rfloor-\left \lfloor\frac{y}{100}\right \rfloor+\left \lfloor\frac{y}{400}\right \rfloor"/>
<br>

<img src="http://latex.codecogs.com/gif.latex?D=D1-(365-D2)"/>
<br>

<img src="http://latex.codecogs.com/gif.latex?D2=D3+d"/>
<br>
<br>

以下是每个月具体天数：

<pre>
          1    2     3   4   5   6   7   8   9  10  11  12
  Month  Jan  Feb   Mar Apr May Jun Jul Aug Sep Oct Nov Dec
  Days   31  28/29  31  30  31  30  31  31  30  31  30  31
</pre>

将每个月的天数看作 “28 + Excess” 的模式，则有：

<pre>
                    1    2     3   4   5   6   7   8   9  10  11  12
  Month            Jan  Feb   Mar Apr May Jun Jul Aug Sep Oct Nov Dec
  Days             31  28/29  31  30  31  30  31  31  30  31  30  31
  Excess            3   0/1    3   2   3   2   3   3   2   3   2   3
  Accum(non-leap)   0    3     3   6   8  11  13  16  19  21  24  26
  Accum(leap)       0    3     4   7   9  12  14  17  20  22  25  27
</pre>

可以得出：
<img src="http://latex.codecogs.com/gif.latex?D3=(m-1)\times28+Accum_{(m)}"/>
<br>
但平年和闰年的二月天数不同，所以 Accum 也是不一样的；而我们发现，每年最后一个月的 Excess 是不累积的，所以我们不妨把 Jan、Feb 月作为上一年的 13、14 月来看待，即每年的月份区间为 “3 ~ 14”。这样一来，二月作为每年的最后一个月，闰年多出来的一天就可以不算入累积；消除了闰年的影响，就统一了 Accum 的值。
<pre>
                        |                                                 |
           ...  13  14  |  3   4   5   6   7   8   9  10  11  12  13  14  |  3  ...
    Month  ...  Jan Feb | Mar Apr May Jun Jul Aug Sep Oct Nov Dec Jan Feb | Mar ...
    Excess ...   3  0/1 |  3   2   3   2   3   3   2   3   2   3   3   0  |  3  ...
    Accum        0   3     3   6   8  11  13  16  19  21  24  26
    Accum  ...  26  29  |  0   3   5   8  10  13  16  18  21  23  26  29  |  0  ... 
                        |                                                 |                                           
</pre>
<br>

现在为了得到 D3，我们只要一个可以求 Accum 的公式。我们仔细观察上表会发现，3 ~ 12 月期间，每 5 个月呈现一个 “3 2 3 2 3” 的序列。也就是说，在此期间，每 5 个月，Accum 就增加 13。我们可以尝试在求 Accum 的公式中加入类似 “13m/5” 的系数。


我们可以发现：

<img src="http://latex.codecogs.com/gif.latex?Accum_{(m)}=\left \lfloor \frac{13\times(m+1)}{5} \right \rfloor - 7"/>

我们不妨将 Jan、Feb 月分别作为上一年的 13、14 月。

<img src="http://latex.codecogs.com/gif.latex?"/>
<img src="http://latex.codecogs.com/gif.latex?"/>

<pre>
                        |                                                 |
           ...  13  14  |  3   4   5   6   7   8   9  10  11  12  13  14  |  3  ...
    Month  ...  Jan Feb | Mar Apr May Jun Jul Aug Sep Oct Nov Dec Jan Feb | Mar ...
    Excess ...   3   0  |  3   2   3   2   3   3   2   3   2   3   3   0  |  3  ...
                        |  \______________/    \_______________/          | 
    Accum  ...  29  32  |  3   6   8  11  13  16  19  21  24  26  29  32  |  3  ... 
                        |    \   \  \   \   \   \   \   \   \   \   \     |
                        |     \   \  \   \   \   \   \   \   \   \   \    |
[13(m+1)/5]...  33  36  |  7  10  13  15  18  20  23  26  28  31  33  36  |  7  ... 
                        |                                                 |                                           
</pre>