
# Ch3-3 泰勒（TAYLOR）公式

> 泰勒中值定理、麦克劳林公式及其应用

先用"以直代曲"的误差说明一次近似的不足，引出用高次多项式逼近函数的想法：由 $P_n^{(k)}(x_0)=f^{(k)}(x_0)$ 定出系数，得到泰勒中值定理，并用柯西中值定理证明拉格朗日型余项；再给出皮亚诺型余项、麦克劳林公式与五个常用展开式，最后用泰勒公式计算极限、按 $(x-x_0)$ 的幂展开函数。

## 本节要点

- [ ] 一次近似 $f(x)\approx f(x_0)+f'(x_0)(x-x_0)$ 的误差为何只有 $o(\lvert x-x_0\rvert)$
- [ ] $n$ 次近似多项式系数的确定：$a_k=\frac{f^{(k)}(x_0)}{k!}$
- [ ] 泰勒中值定理（拉格朗日型余项）及其用柯西中值定理的证明
- [ ] 两种余项：拉格朗日型估计 $\lvert R_n\rvert\le\frac{M}{(n+1)!}\lvert x-x_0\rvert^{n+1}$ 与皮亚诺型 $o((x-x_0)^{n})$
- [ ] 麦克劳林公式与常用展开式：$e^{x}$、$\sin x$、$\cos x$、$\ln(1+x)$、$\frac{1}{1-x}$、$(1+x)^{m}$
- [ ] 应用：按 $(x-x_0)$ 的幂展开多项式与函数（例1、例2）；用泰勒公式求极限（例2、思考题）

## 课件幻灯片

> <span class="callout-title" data-callout="info">ℹ️ 幻灯片顺序</span>
>
> 共 26 张，按幻灯片右下角橙色圆圈内的印刷页码排序，页码 1–26 连续、无缺页。注意原 PPT 中"例1、例2"编号被用了两轮：第 15–16 页是"按 $(x+1)$ 的幂展开"的例1、例2，第 18、24 页是"简单应用"一节的例1（$e^{x}$ 的麦克劳林公式）、例2（求极限），笔记中按页码区分即可。

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/1.jpg" width="560" alt="第 1 页" loading="lazy" decoding="async">

<small>第 1 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/2.jpg" width="560" alt="第 2 页" loading="lazy" decoding="async">

<small>第 2 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/3.jpg" width="560" alt="第 3 页" loading="lazy" decoding="async">

<small>第 3 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/4.jpg" width="560" alt="第 4 页" loading="lazy" decoding="async">

<small>第 4 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/5.jpg" width="560" alt="第 5 页" loading="lazy" decoding="async">

<small>第 5 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/6.jpg" width="560" alt="第 6 页" loading="lazy" decoding="async">

<small>第 6 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/7.jpg" width="560" alt="第 7 页" loading="lazy" decoding="async">

<small>第 7 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/8.jpg" width="560" alt="第 8 页" loading="lazy" decoding="async">

<small>第 8 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/9.jpg" width="560" alt="第 9 页" loading="lazy" decoding="async">

<small>第 9 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/10.jpg" width="560" alt="第 10 页" loading="lazy" decoding="async">

<small>第 10 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/11.jpg" width="560" alt="第 11 页" loading="lazy" decoding="async">

<small>第 11 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/12.jpg" width="560" alt="第 12 页" loading="lazy" decoding="async">

<small>第 12 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/13.jpg" width="560" alt="第 13 页" loading="lazy" decoding="async">

<small>第 13 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/14.jpg" width="560" alt="第 14 页" loading="lazy" decoding="async">

<small>第 14 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/15.jpg" width="560" alt="第 15 页" loading="lazy" decoding="async">

<small>第 15 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例1（第 15 页）</span>
>
> **题目**：按 $(x+1)$ 的乘幂展开多项式 $f(x)=x^{3}+3x^{2}-2x+4$。
> **思路**：这就是 $f$ 在 $x_0=-1$ 处的泰勒展开，也可看成连续用 $(x+1)$ 作综合除法；因 $f$ 是三次多项式，展到 3 次即**精确**、余项为 $0$，易错点是 $f''(-1)=0$ 时仍须保留 $(x+1)^{2}$ 这一项的位置（系数写 $0$）而不要跳次。
> ① 取 $x_0=-1$，求各阶导数并代值：$f'(x)=3x^{2}+6x-2$，$f''(x)=6x+6$，$f'''(x)=6$，$f^{(k)}(x)=0\ (k\ge 4)$；故 $f(-1)=8$，$f'(-1)=-5$，$f''(-1)=0$，$f'''(-1)=6$。
> ② 代入 $\sum_{k=0}^{3}\frac{f^{(k)}(-1)}{k!}(x+1)^{k}$：$8+(-5)(x+1)+\frac{0}{2!}(x+1)^{2}+\frac{6}{3!}(x+1)^{3}$。
> ③ 化简系数：$\frac{-5}{1!}=-5$，$\frac{6}{3!}=1$，二次项为 $0$。
> **答案**：$f(x)=8-5(x+1)+(x+1)^{3}$；因 $f$ 为三次多项式，此式是恒等式，$R_{3}(x)=0$。

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/16.jpg" width="560" alt="第 16 页" loading="lazy" decoding="async">

<small>第 16 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例2（第 16 页）</span>
>
> **题目**：将 $f(x)=\ln x$ 在 $x_0=1$ 处展开成 $n$ 阶泰勒公式。
> **思路**：核心是把 $n$ 阶导数的一般式写对——每求一次导多一个负号、多一个因子，容易把 $(-1)^{n-1}(n-1)!$ 的指数与阶乘搞错；余项取拉格朗日型，$\xi$ 在 $1$ 与 $x$ 之间，且 $f(1)=0$ 使常数项消失。
> ① 逐次求导并归纳：$f'(x)=\frac{1}{x}$，$f''(x)=-\frac{1}{x^{2}}$，$f'''(x)=\frac{2}{x^{3}}$，得 $f^{(n)}(x)=\frac{(-1)^{n-1}(n-1)!}{x^{n}}\ (n\ge 1)$。
> ② 在 $x_0=1$ 处取值：$f(1)=0$，$f^{(n)}(1)=(-1)^{n-1}(n-1)!$，于是系数 $\frac{f^{(n)}(1)}{n!}=\frac{(-1)^{n-1}}{n}$。
> ③ 写余项：$R_{n}(x)=\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-1)^{n+1}=\frac{(-1)^{n}(x-1)^{n+1}}{(n+1)\xi^{n+1}}$，其中 $\xi=1+\theta(x-1)$，$0<\theta<1$。
> **答案**：$\ln x=(x-1)-\frac{(x-1)^{2}}{2}+\frac{(x-1)^{3}}{3}-\cdots+\frac{(-1)^{n-1}}{n}(x-1)^{n}+\frac{(-1)^{n}(x-1)^{n+1}}{(n+1)\xi^{n+1}}$，$\xi$ 介于 $1$ 与 $x$ 之间，$0<\theta<1$。

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/17.jpg" width="560" alt="第 17 页" loading="lazy" decoding="async">

<small>第 17 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/18.jpg" width="560" alt="第 18 页" loading="lazy" decoding="async">

<small>第 18 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例1（第 18 页）</span>
>
> **题目**：求 $f(x)=e^{x}$ 的 $n$ 阶麦克劳林公式。
> **思路**：麦克劳林公式就是取 $x_0=0$ 的泰勒公式；$e^{x}$ 各阶导数仍是 $e^{x}$，在 $0$ 处全为 $1$，所以系数是 $\frac{1}{k!}$。真正的难点在余项——拉格朗日型余项里出现 $e^{\theta x}$，$\theta$ 求不出来，只能留在式子里，为下一页的误差估计作准备。
> ① 求各阶导数：$f^{(k)}(x)=e^{x}\ (k\ge 0)$，故 $f^{(k)}(0)=1$，$\frac{f^{(k)}(0)}{k!}=\frac{1}{k!}$。
> ② 代入 $f(x)=\sum_{k=0}^{n}\frac{f^{(k)}(0)}{k!}x^{k}+R_{n}(x)$，得 $e^{x}=1+x+\frac{x^{2}}{2!}+\frac{x^{3}}{3!}+\cdots+\frac{x^{n}}{n!}+R_{n}(x)$。
> ③ 写出 $n$ 阶拉格朗日型余项：$R_{n}(x)=\frac{f^{(n+1)}(\theta x)}{(n+1)!}x^{n+1}=\frac{e^{\theta x}}{(n+1)!}x^{n+1}$，$0<\theta<1$。
> **答案**：$e^{x}=1+x+\frac{x^{2}}{2!}+\frac{x^{3}}{3!}+\cdots+\frac{x^{n}}{n!}+\frac{e^{\theta x}}{(n+1)!}x^{n+1}\ (0<\theta<1)$，近似式 $e^{x}\approx 1+x+\frac{x^{2}}{2!}+\cdots+\frac{x^{n}}{n!}$。

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/19.jpg" width="560" alt="第 19 页" loading="lazy" decoding="async">

<small>第 19 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例1（续）误差估计</span>
>
> **题目**：估计第 18 页例 1 的余项 $R_{n}(x)=\frac{e^{\theta x}}{(n+1)!}x^{n+1}$，并说明 $n\to\infty$ 时 $R_{n}(x)\to 0$。
> **思路**：$\theta$ 依赖 $x$ 且无法确定，只能"放大"成与 $\theta$ 无关的上界；关键在于不能简单写 $e^{\theta x}<e^{x}$——当 $x<0$ 时 $e^{x}<1$ 而 $e^{\theta x}\to 1$，该不等式反向，必须对 $x>0$、$x<0$ 分别讨论（统一写成 $e^{\theta x}\le e^{\lvert x\rvert}$）。
> ① 若 $x>0$，则 $0<\theta x<x$，故 $1<e^{\theta x}<e^{x}$；若 $x<0$，则 $\theta x<0$，故 $0<e^{\theta x}<1<e^{-x}=e^{\lvert x\rvert}$；两种情形合起来总有 $e^{\theta x}\le e^{\lvert x\rvert}$。
> ② 于是 $\lvert R_{n}(x)\rvert\le\frac{e^{\lvert x\rvert}}{(n+1)!}\lvert x\rvert^{n+1}$，右端与 $\theta$ 无关；对固定的 $x$，由 $\frac{\lvert x\rvert^{n+1}}{(n+1)!}\to 0\ (n\to\infty)$ 知右端趋于 $0$。
> ③ 由夹逼准则得 $\lim_{n\to\infty}R_{n}(x)=0$，故 $e^{x}=\sum_{k=0}^{\infty}\frac{x^{k}}{k!}$ 对一切实数 $x$ 成立。
> **答案**：$\lvert R_{n}(x)\rvert\le\frac{e^{\lvert x\rvert}}{(n+1)!}\lvert x\rvert^{n+1}\to 0\ (n\to\infty)$，即余项随 $n$ 增大而任意小，$e^{x}=1+x+\frac{x^{2}}{2!}+\cdots+\frac{x^{n}}{n!}+\cdots\ (x\in\mathbb{R})$。

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/20.jpg" width="560" alt="第 20 页" loading="lazy" decoding="async">

<small>第 20 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/21.jpg" width="560" alt="第 21 页" loading="lazy" decoding="async">

<small>第 21 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/22.jpg" width="560" alt="第 22 页" loading="lazy" decoding="async">

<small>第 22 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/23.jpg" width="560" alt="第 23 页" loading="lazy" decoding="async">

<small>第 23 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/24.jpg" width="560" alt="第 24 页" loading="lazy" decoding="async">

<small>第 24 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例2（第 24 页）</span>
>
> **题目**：计算 $\lim_{x\to 0}\frac{e^{x^{2}}+2\cos x-3}{x^{4}}$。
> **思路**：分母是 $x^{4}$ 阶无穷小，分子必须展到 $x^{4}$ 项且不能少；$e^{x^{2}}$ 只有偶次项，把 $x^{2}$ 看成整体代入 $e^{u}$ 的展开式最省力，而 $\cos x$ 若只展到 $x^{2}$ 就会丢掉 $\frac{x^{4}}{4!}$ 这一项，答案会错。
> ① 分别展开：$e^{x^{2}}=1+x^{2}+\frac{x^{4}}{2!}+o(x^{4})$；$2\cos x=2\left(1-\frac{x^{2}}{2!}+\frac{x^{4}}{4!}+o(x^{4})\right)=2-x^{2}+\frac{x^{4}}{12}+o(x^{4})$。
> ② 相加再减 $3$，常数项与 $x^{2}$ 项都消掉：$e^{x^{2}}+2\cos x-3=(1+2-3)+(1-1)x^{2}+\left(\frac{1}{2}+\frac{1}{12}\right)x^{4}+o(x^{4})=\frac{7}{12}x^{4}+o(x^{4})$。
> ③ 分子分母同除以 $x^{4}$：$\frac{7}{12}+\frac{o(x^{4})}{x^{4}}\to\frac{7}{12}$。
> **答案**：$\lim_{x\to 0}\frac{e^{x^{2}}+2\cos x-3}{x^{4}}=\frac{7}{12}$。

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/25.jpg" width="560" alt="第 25 页" loading="lazy" decoding="async">

<small>第 25 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 思考题（第 25 页）</span>
>
> **题目**：利用泰勒公式求极限 $\lim_{x\to 0}\frac{e^{x}\sin x-x(1+x)}{x^{3}}$（幻灯片上 $\lim$ 的下标印作 $x\to\infty$，应为 $x\to 0$：当 $x\to\infty$ 时 $e^{x}\sin x$ 无界振荡，该极限不存在）。
> **思路**：分母为 $x^{3}$ 阶，两个因子各展到 $x^{3}$ 项即可，再多是浪费；乘积中 $x$ 与 $x^{2}$ 项会被 $-x(1+x)$ 精确抵消，所以必须把乘积的 $x^{3}$ 项算全（$\frac{x^{2}}{2}\cdot x$ 与 $1\cdot\left(-\frac{x^{3}}{3!}\right)$ 两项都要留）。
> ① 展开两个因子（含 $o(x^{3})$ 即可）：$e^{x}=1+x+\frac{x^{2}}{2!}+\frac{x^{3}}{3!}+o(x^{3})$，$\sin x=x-\frac{x^{3}}{3!}+o(x^{3})$。
> ② 相乘，只保留次数不超过 $3$ 的项：$e^{x}\sin x=\left(1+x+\frac{x^{2}}{2}+\frac{x^{3}}{6}\right)\left(x-\frac{x^{3}}{6}\right)+o(x^{3})=x+x^{2}+\left(\frac{1}{2}-\frac{1}{6}\right)x^{3}+o(x^{3})=x+x^{2}+\frac{x^{3}}{3}+o(x^{3})$。
> ③ 减去 $x(1+x)=x+x^{2}$，得 $\frac{x^{3}}{3}+o(x^{3})$，再除以 $x^{3}$ 取极限得 $\frac{1}{3}$。
> **答案**：$\lim_{x\to 0}\frac{e^{x}\sin x-x(1+x)}{x^{3}}=\frac{1}{3}$（不是幻灯片第 26 页上的 $\frac{1}{6}$，理由见该页说明）。

<img src="%E9%99%84%E4%BB%B6/Ch3-3%20%E6%B3%B0%E5%8B%92%EF%BC%88TAYLOR%EF%BC%89%E5%85%AC%E5%BC%8F/26.jpg" width="560" alt="第 26 页" loading="lazy" decoding="async">

<small>第 26 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 思考题解答对照说明（第 26 页）</span>
>
> **题目**：对照第 25 页思考题 $\lim_{x\to 0}\frac{e^{x}\sin x-x(1+x)}{x^{3}}$ 的解法要点（不重复推导，过程见第 25 页）。
> **思路**：这一页只回答三个问题——展到几阶、为什么是这个阶、结果到底是多少。
> ① 展到几阶：分母是 $x^{3}$，故 $e^{x}$ 展到 $x^{3}$ 项、$\sin x$ 展到 $x^{3}$ 项（$\sin x$ 无偶次项，$x^{3}$ 已是它能贡献的最高阶），余项留 $o(x^{3})$；若展到 $x^{4}$ 项则多余，展到 $x^{2}$ 则不足。
> ② 为什么刚好够：两个不超过三次的多项式相乘，误差仍是 $o(x^{3})$，除以 $x^{3}$ 后趋于 $0$；同时分子的 $x$、$x^{2}$ 项恰被 $-x(1+x)$ 消掉，剩下最低次项就是 $\frac{x^{3}}{3}$，与分母同阶——这说明展到 $x^{3}$ 是"不多不少"的最低要求。
> ③ 结果核对：$x^{3}$ 的系数为 $\frac{1}{2!}-\frac{1}{3!}=\frac{1}{3}$，所以极限是 $\frac{1}{3}$；幻灯片把 $\frac{1}{2}-\frac{1}{6}$ 算成了 $\frac{1}{6}$（应是 $\frac{2}{6}=\frac{1}{3}$），且下标 $x\to\infty$ 应为 $x\to 0$，这两处是笔误。
> **答案**：$\lim_{x\to 0}\frac{e^{x}\sin x-x(1+x)}{x^{3}}=\frac{1}{3}$，展开到 $x^{3}$ 阶即可。

## 我的笔记

- 

## 疑问

- 

---
[高等数学 · 总览](https://ahbcbjt.github.io/calculus-overview-exams/#/%E9%AB%98%E7%AD%89%E6%95%B0%E5%AD%A6%20%C2%B7%20%E6%80%BB%E8%A7%88) · ← [Ch3-2 洛必达法则](Ch3-2%20%E6%B4%9B%E5%BF%85%E8%BE%BE%E6%B3%95%E5%88%99.md) · [Ch3-4 函数单调性与极值](Ch3-4%20%E5%87%BD%E6%95%B0%E5%8D%95%E8%B0%83%E6%80%A7%E4%B8%8E%E6%9E%81%E5%80%BC.md) →
