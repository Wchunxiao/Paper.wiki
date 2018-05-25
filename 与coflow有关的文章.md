# Efficient Coflow Scheduling with Varys （Sigcomm14）
1 这篇文章做的是调度coflow，关于coflow文中给出了很多衡量的标准，比如length，width，size，skew等，本文创新性的提出一个bottlenecks瓶颈的衡量标准。并在这个衡量标准基础上设计了SEBF+MADD的算法调度coflow。

 2 SEBF确定Varys要调度哪个coflow，而MADD则决定给这个要调度的coflow分配多少带宽。Varys首先调度瓶颈时间最小的coflow，确定调度顺序后，为coflow中的每个flow分配尽量小的带宽，因为决定一个coflow是否完成的永远是最晚完成的那个流，其他流完成的快慢并不会影响coflow的完成时间，基于此，就让每个flow都与完成时间最晚的flow相同时间完成。这样可以节约带宽，以分配给其他coflow的flow，完成系统角度的调度。太快的完成flow并没有好处，在截止时间前完成，coflow可以用最小的带宽满足deadline。由此可以看出Varys是基于整个系统层面的调度，不关心每个flow的性能优化，专注于整体的coflow调度。
（关于SEBF：为每个coflow算出Γ后需要与deadline进行比较，若Γ大于deadline说明不满足deadline，那么就以deadline作为该coflow的最晚完成 时间即可，若Γ小于deadline，基于我们要缩短CCT的目标，就以Γ作为最晚完成时间。）

 3 Varys的调度目标是缩小CCT，使更多的coflow在deadline之前完成，同时还要防饿死。基于此Varys是一个抢占式的系统，使用接纳控制，满足deadline即可接纳，获得接纳的coflow不会被抢占也不会拒绝访问。SEBF满足缩小CCT，MADD能使更多是coflow在deadline之前完成，Varys设置两个时间间隔，T和σ，在T内进行调度，T内没有得到调度的流被当做新流在时间σ内调度，在σ期间不调度T内调度过的流。为了防饿死，就要牺牲一部分CCT。

 4 Varys还注重增大网络利用率，使用回填，利用未分配的带宽，在实际操作中实现较难。Varys设计是基于预先知道coflow的信息，在实际应用中也较难实现

# Efficient Coflow Scheduling Without Prior Knowledge（Sigcomm 15）
1 这篇文章做的是在未知coflow信息时对coflow进行高效调度，也就是一种非透视的调度。Aalo设置了一系列优先级队列，根据coflow已经传输的数据量衡定coflow的优先级，每个优先级有一个阈值，不同优先级对列对应不用的阈值。一旦在这个优先级的coflow发送的数据量超过了阈值，则将其的优先级降级。在队列中采用FIFO顺序调度。旨在降低coflow的CCT并且保证饥饿自由。

2 为什么要做未知先验信息的调度：预先知道coflow信息非常困难，数据一般在产生时就传输走了，很难知道具体大小，而且在一个coflow完成之前并不能确定包含的flow数量和传输终端。在数据中心实际情况下，预先知道coflow信息也是很难做到的，未知信息的Aalo调度能适应数据并行集群的动态和工作调度程序等，效率较高。

3  LAS：抢占式调度，优先调度获得最少服务的作业，而无需事先知道流大小，能有效降低小流延迟。这种方法有一个明显的不好是如果一开始进来一个很大的流后面跟上一些很小的流，导致那些小流要等很久才会得到服务

      Decentralized LAS：根据每个Flow的数据发送量，进行LAS调度
      CLAS：根据coflow整体数据的发送量，进行LAS调度

      D-CLAS：根据coflow整体数据的发送量，进行LAS调度，此外还设置优先级，新到达的流处于最高优先级，随着数据发送量的增加，降低优先级，在争用时，如果两个流之间存在依赖（同属于一个coflow等）降低该流的优先级。（coflowID，外部id唯一确定coflow，内部id，区分开同属于一个coflow的flow之间的关系，父子，兄弟等）。队列内使用FIFO，队列之间使用加权公平共享，权重基于优先级，能确保每个flow都得到服务，避免饿死。

4 确定理想的多级反馈队列个数和阈值很难。增加队列过多，可能使性能退化成和公平共享一样，增大CCT，队列个数应足够小，避免过度的协调开销。 和Varys对比，Varys只关注大流，会为小流引入很大的协同开销，性能并不好，Aalo对小流来说，性能较好。

