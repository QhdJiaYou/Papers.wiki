# Efﬁcient Coﬂow Scheduling with Varys (SIGCOMM 2014)
### 通过这篇论文我们可以将优化调度coflow的问题目标基本分为五部分：
1. 尽可能的缩小coflow的完成时间（CCT）
2. 保证完成（Guaranteed completion）：以deadline时间分配带宽调度的coflow必须保证在deadline之前完成，在这篇文章中就是指准入控制接纳的coflow，应该保证可以在deadline之前完成。
3. 保证饥饿自由（Starvation freedom）：也就是不能够让某个coflow长期得不到调度，饥饿表面理解是一直处于不被调度的状态，但是我们也可以认为在一段时间（时间长的影响用户体验，影响计算效果）内得不到调度就存在饥饿问题。
4. 保守工作分配（Work-conserving allocation）：也就是应该使有限的带宽资源得到充分的利用。
   ****这些目标之间是存在一些矛盾的，所以我们不得不在其中做出权衡，保证我们最想要的目标接近最优，这篇文章的两个最基本目标就是1和2，当然1和2之间也是存在着固有的矛盾，目标1需要抢占的调度方式使得CCT尽可能的小，但是抢占调度的最坏结果会导致饥饿，这篇论文解决饥饿问题是通过T-σ alternate scheduling,也就是在T时间间隔和σ时间间隔分别调度meet deadline的coflow和miss deadline的coflow,都是以MADD的方式分配带宽，当然这个交替过程的代价就是增加CCT。
   为了满足目标4采用回填的方式，使空闲出来的带宽能够即时得到充分利用，什么情况下需要回填呢？某个coflow完成了，更具体的说是某个端口由于某些flow完成而空闲出带宽没有被分配，还有一种情况就是剩余的带宽不足以分配给任何coflow，使之meet deadline,这些情况下，我们就将这部分带宽分给正在调度的coflow,让他们能更快的完成，满足目标4的同时，使得CCT有所增加。
### 这篇文章的创新之处就是将SEBF与MADD有效结合进行带宽分配

