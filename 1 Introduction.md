<!-- TOC -->

- [1.1 What Is an Algorithm什么是算法](#11-what-is-an-algorithm什么是算法)
    - [greatest common divisor最大公约数](#greatest-common-divisor最大公约数)
    - [Excercises](#excercises)

<!-- /TOC -->

学习算法的重要性: 不只是计算机科学的核心, 并且是一种思想, 和其他学科共同的思想, 解决问题的思想

1.1 讲最大公约数的三种算法  
1.2 设计和分析算法的若干要点  
1.3 算法问题类型  
1.4 数据结构的介绍  

<a id="markdown-11-what-is-an-algorithm什么是算法" name="11-what-is-an-algorithm什么是算法"></a>
## 1.1 What Is an Algorithm什么是算法

*An algorithm is a sequence of unambiguous instructions for solving a problem, i.e., for obtaining a required output for any legitimate input in a finite amount of time.*

算法是为了解决问题的明确指令的序列. 在有限的时间内, 根据合法的输入, 得到所需的输出.

这里以最大公约数的三种算法来诠释关于算法的以下要点:

1. 算法的每一步必须明确无误
2. 算法的输入范围必须指定
3. 同样的算法可以用多种方法表示
4. 同一个问题可以存在多种算法
5. 同一个问题的多种算法可以基于不同的思想、而且可能速度差别很大

<a id="markdown-greatest-common-divisor最大公约数" name="greatest-common-divisor最大公约数"></a>
### greatest common divisor最大公约数

两个不都为0的正整数m, n, 他们的最大公约数表示为gcd(m, n)

- Euclid欧几里得的算法

  欧几里得的算法基于:  
  gcd(m, n) = gcd(n, m mod n)  
  循环执行, 直到m mod n = 0, 然后gcd(m, 0) = m, 例如:  
  gcd(60, 24) = gcd(24, 12) = gcd(12, 0) = 12  

  对算法结构化的描述是:  
  第一步: 如果n = 0, 返回m; 如果不为0, 那么执行下一步  
  第二步: m除以n, 余数赋值给r  
  第三步: 将n赋值给m, r赋值给n, 执行第一步  

  伪代码:
  算法 Euclid(m, n)  
  // Computers gcd(m, n) by Euclid's algorithm  
  // Input: Two nonnegative, not-both-zero integers m and n  
  // Output: Greatest common divisor of m and n  

  <!-- $$
  \begin{aligned}
  &while\ n \neq 0\ do\\
  &\space \space \space \space r \gets m\ mod\ n\\
  &\space \space \space \space m \gets n\\
  &\space \space \space \space n \gets r\\
  &return\ m
  \end{aligned}
  $$ -->

  <div align="center"><img style="background: white;" src="https://render.githubusercontent.com/render/math?math=%5Cbegin%7Baligned%7D%0A%26while%5C%20n%20%5Cneq%200%5C%20do%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20r%20%5Cgets%20m%5C%20mod%5C%20n%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20m%20%5Cgets%20n%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20n%20%5Cgets%20r%5C%5C%0A%26return%5C%20m%0A%5Cend%7Baligned%7D"></div>

- Consecutive integer checking algorithm连续整数检查算法

  这个算法基于最大公约数的定义: 能被两个数整除的最大数  
  这个数最大值肯定是这两个数其中的较小的数, 那么我们从较小的数开始检查, 看是否能被两个数整除, 如果不是, 那么数字减1, 继续检查

  结构化的描述是:  
  第一步: 将min{m, n}赋值给t  
  第二步: m除以t, 如果余数是0, 执行第三步; 如果不是0, 执行第四步  
  第三步: n除以t, 如果余数是0, 返回t; 如果不是0, 执行第四步  
  第四步: t自减1, 执行第二步  

  算法 cic(m, n)
  // 用consecutive integer check连续整数检察法来计算gcd(m, n)  
  // Input: Two nonnegtive, not noth zero integers m, n  
  // Output: Greatest common divisor of m and n  
  t <!-- $\gets$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=%5Cgets"> min(m, n)  
  while true  
      if m mod t == 0  
          if n mod t == 0  
              return t  
    t -= 1  

- Middle-school procedure中学算法

  这个算法的命名是因为我们通常在中学里是这么学的
  第一步: 找出m的素因子
  第二步: 找出m的素因子
  第三步: 找到第一步和第二步的公共因子
  第四步: 第三步的因子相乘, 得到最大公约数

  举例如下:
  60 = 2.2.3.5
  24=2.2.2.3
  gcd(m, n) = 2.2.3 = 12

  这个算法不是合法的, 因为我们在上面解释算法的要点时, 需要满足算法的每一步都必须明确无误, 我们看到这个算法的1-3步, 都不是明确的. 我们如何执行这三步呢? 恐怕是要打问号的.

  要明确上面的步骤, 需要用到小于某个数的所有素数的算法: [sieve of Eratosthenes埃拉托斯特尼筛法](https://zh.wikipedia.org/wiki/%E5%9F%83%E6%8B%89%E6%89%98%E6%96%AF%E7%89%B9%E5%B0%BC%E7%AD%9B%E6%B3%95)

  结构化的描述是:  
  给定一个大于等于2的整数n, 求小于等于n的所有素数  
  第一步: 定义一个列表array, 元素是2到m  
  第二步: 将p赋值2, 如果p\*p > m, 则返回array  
  第三步: 从p\*p开始, 将t的倍数从array里删除(为什么从p\*p开始, 因为在之前的循环里, 2,...(p-1)p都已经执行过了, 仔细想想)  
  第四步: t自增1, 执行第二步

  ALGORITHM Sieve(n)  
  // Implements the sieve of Erathosthenes  
  // Input: A positive integer n > 1  
  // Output: Array L of  all prime numbers less than or equal to n

<!-- $$
\begin{aligned}
&for\ p \gets 2\ to\ n\ do\ A[p] \gets p\\
&for\ p \gets 2\ to \lfloor \sqrt{n} \rfloor\ do\\
&\space \space \space \space if\ A[p] \neq 0\\
&\space \space \space \space \space \space \space \space j \gets p*p\\
&\space \space \space \space \space \space \space \space while\ j \le n\ do\\
&\space \space \space \space \space \space \space \space \space \space \space \space A[j] \gets 0\\
&\space \space \space \space \space \space \space \space \space \space \space \space j \gets j + p\\
&i \gets 0\\
&for p \gets 2\ to\ n\ do\\
&\space \space \space \space if\ A[p] \neq 0\\
&\space \space \space \space \space \space \space \space L[i] \gets A[p]\\
&\space \space \space \space \space \space \space \space i \gets i + 1\\
&return\ L
\end{aligned}
$$ --> 

<div align="center"><img style="background: white;" src="https://render.githubusercontent.com/render/math?math=%5Cbegin%7Baligned%7D%0A%26for%5C%20p%20%5Cgets%202%5C%20to%5C%20n%5C%20do%5C%20A%5Bp%5D%20%5Cgets%20p%5C%5C%0A%26for%5C%20p%20%5Cgets%202%5C%20to%20%5Clfloor%20%5Csqrt%7Bn%7D%20%5Crfloor%5C%20do%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20if%5C%20A%5Bp%5D%20%5Cneq%200%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20j%20%5Cgets%20p*p%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20while%5C%20j%20%5Cle%20n%5C%20do%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20A%5Bj%5D%20%5Cgets%200%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20j%20%5Cgets%20j%20%2B%20p%5C%5C%0A%26i%20%5Cgets%200%5C%5C%0A%26for%20p%20%5Cgets%202%5C%20to%5C%20n%5C%20do%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20if%5C%20A%5Bp%5D%20%5Cneq%200%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20L%5Bi%5D%20%5Cgets%20A%5Bp%5D%5C%5C%0A%26%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20%5Cspace%20i%20%5Cgets%20i%20%2B%201%5C%5C%0A%26return%5C%20L%0A%5Cend%7Baligned%7D"></div>


通过对greatest common divisor的三种算法的学习, 我们可以把算法的设计归结为3个步骤:

1. 算法的结构化描述(这一步是关键, 借助纸笔+大脑, 纸笔很重要)
2. 伪代码
3. 代码实现


<a id="markdown-excercises" name="excercises"></a>
### Excercises

1. al-Khorezmi  
  中译花拉子米, 波斯数学家, 活跃在大约公元前800年. 代数algebra一次来源于他的著作《代数学》, 而算法algorithm一词是花拉米子的拉丁译名.

2. 算法可以申请专利吗?  
  根据我国的情况, 算法属于治理活动, 不能申请专利, 但是有其他办法, 比如与硬件结合, 或者申请著作权

3. 算法要求每一步都是明确无误的, 那么尝试按照此要求描述从家到学校(公司)的路线, 以及做一道菜 
    - 从家到公司的路线
      1. 沿SYB路往东走500m
      2. 左转
      3. 沿DWD路往北走4km
    - 西红柿炒茄蛋的做法
      1. 加生粉水、打散鸡蛋 
      2. 炒鸡蛋30s
      3. 盛出装盘
      4. 炒西红柿1min
      5. 将炒好的鸡蛋倒入锅中
      6. 加盐, 炒30s
      7. 加蒜末, 拌匀
      8. 盛出装盘

4. 设计一个算法, 求出一个正整数n的floor square root, 即<!-- $\lfloor \sqrt{n} \rfloor$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=%5Clfloor%20%5Csqrt%7Bn%7D%20%5Crfloor">, 只能用基本的四种运算  
    floor square root算法:  
    第一步: 将1赋值给i  
    第二步: 将i的平方大于n, 则返回i-1  
    第二步: i自增1, 执行第二步  

    伪代码是:  
    ALGORITHM floor_square_root(n)  
    // Input: a positive integer n  
    // Output: a positive integer  
    i = 1  
    while i * i <= n  
        i += 1  
    return i - 1

5. Design an algorithm to find all the common elements in two sorted lists of numbers. For example, for the lists 2, 5, 5, 5 and 2, 2, 3, 5, 5, 7, the output should be 2, 5, 5. What is the maximum number of comparisons your algorithm makes if the lengths of the two given lists are m and n, respectively?  
    common_item算法:  
    Step1: 定义一个空的list r  
    Step2: 定义初始化index, m_index = 0, n_index = 0  
    Step3: 如果m_index = len(m) - 1或者n_index = len(n) - 1, 则返回r  
    Step4: 如果m[m_index] > n[n_index], 则n_index自增1;  
                如果m[m_index] = n[n_index], 则将m[m_index]加入到list r, m_index和n_index都自增1;  
                如果m[m_index] < n[n_index], 则m_index自增1;  
                执行Step3  
    Step5: 返回list r

    Preseudocode  
    ALgorithm common_item_of_two_list(m, n)  
    // Input: two integer list m, n  
    // Output: list r of common elements in m, n  
    r = []  
    m_index = n_index = 0  
    while m_index < len(m) || n_index < len(n)  
        if m[m_index] < n[n_index]:  
            m_index ++  
        elif m[m_index] == n[n_index]:  
            r.append(m[m_index])  
            m_index ++  
            n_index ++  
        elif m[m_index] > n[n_index]:  
            n_index ++  
    return r
