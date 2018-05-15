## 1、Efﬁcient Coﬂow Scheduling with Varys (SIGCOMM 2014)
### 通过这篇论文我们可以将优化调度coflow的问题目标基本分为五部分：
**1. 尽可能的缩小coflow的完成时间（CCT）；**
**2. 尽可能的增加meet deadline的coflow的数量；**
**3. 保证饥饿自由（Starvation freedom）：也就是不能够让某个coflow长期得不到调度，饥饿表面理解是一直处于不被调度的状态，但是我们也可以认为在一段时间（时间长的影响用户体验，影响计算效果）内得不到调度就存在饥饿问题；**
**4. 保守工作分配（Work-conserving allocation）：也就是应该使有限的带宽资源得到充分的利用。  **
**5. 保证在deadline之前完成（Guaranteed deadline）：以deadline时间分配带宽调度的coflow必须保证在deadline之前完成，在这篇文章中就是指准入控制接纳的coflow，应该保证可以在deadline之前完成；  **
**&emsp;&emsp;这些目标之间是存在一些矛盾的，所以我们不得不在其中做出权衡，保证我们最想要的目标接近最优，这篇文章的两个最基本目标就是1和2，当然1和2之间也是存在着固有的矛盾，目标1需要抢占的调度方式使得CCT尽可能的小，但是抢占调度的最坏结果会导致饥饿，这篇论文解决饥饿问题是通过T-σ alternate scheduling，也就是在T时间间隔和σ时间间隔分别调度meet deadline的coflow和miss deadline的coflow，都是以MADD的方式分配带宽，当然这个交替过程的代价就是增加CCT。  **
**&emsp;&emsp;为了满足目标4采用回填的方式，使空闲出来的带宽能够及时得到充分利用，什么情况下需要回填呢？某个coflow完成了，更具体的说是某个端口由于某些flow完成而空闲出带宽没有被分配，还有一种情况就是剩余的带宽不足以分配给任何coflow meet deadline，这些情况下，我们就将这部分带宽分给正在调度的coflow,让他们能更快的完成，满足目标4的同时，使得CCT有所增加。**
### 这篇文章的创新之处就是将SEBF与MADD有效结合进行带宽分配
**&emsp;&emsp;以Γ 值来估算某个coflow是否可以使各个flow在各个端口利用剩余带宽，判断最迟的那个flow的时间是否小于deadline，若是就可以meet deadline,准入控制算法也是以此为依据来选择是否要接受某个coflow，SEBF原则就是按照Γ 值的大小对coflow排序分配带宽，每分配完一个coflow就要重新计算Γ 值,然后再排序，如此迭代下去。  **
**&emsp;&emsp;分配带宽的过程使用MADD原则，因为最后一个flow完成，整个coflow才算完成，因此属于同一个coflow的个别flow以很高的带宽在较小的时间内完成并没有太大意义，所以我们以相同的时间给各个flow分配带宽，以保证deadline为前提，只要使每个flow在deadline之前完成就可以，这样我们可以得到更多的剩余带宽分配给更多的coflow，增加meet deadline的coflow个数，所以准入控制接纳的coflow都按照deadline的调度时间分配相应带宽。  **
**&emsp;&emsp;在这篇论文中的作者没有明确说明的问题是，虽然MADD从一定程度上就是在增加meet deadline的coflow的数量，但是SEBF+MADD的调度方式是否是最优的，能够使meet deadline的coflow个数取得最大值，还是有待验证的，属于NP-hard问题。事实上单独实现1或2目标，都是NP-hard问题。**
  
**未完待续**
