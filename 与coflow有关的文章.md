# Efficient Coflow Scheduling with Varys
### 1 
    这篇文章做的是调度coflow，关于coflow文中给出了很多衡量的标准，比如length，width，size，skew等，本文创新性的提出一个bottlenecks瓶颈的衡量标准。并在这个衡量标准基础上设计了SEBF+MADD的算法调度coflow。
### 2 
    SEBF确定Varys要调度哪个coflow，而MADD则决定给这个要调度的coflow分配多少带宽。Varys首先调度瓶颈时间最小的coflow，确定调度顺序后，为coflow中的每个flow分配尽量小的带宽，因为决定一个coflow是否完成的永远是最晚完成的那个流，其他流完成的快慢并不会影响coflow的完成时间，基于此，就让每个flow都与完成时间最晚的flow相同时间完成。这样可以节约带宽，以分配给其他coflow的flow，完成系统角度的调度。太快的完成flow并没有好处，在截止时间前完成，coflow可以用最小的带宽满足deadline。由此可以看出Varys是基于整个系统层面的调度，不关心每个flow的性能优化，专注于整体的coflow调度。
（关于SEBF：为每个coflow算出Γ后需要与deadline进行比较，若Γ大于deadline说明不满足deadline，那么就以deadline作为该coflow的最晚完成 时间即可，若Γ小于deadline，基于我们要缩短CCT的目标，就以Γ作为最晚完成时间。）
### 3 
    Varys的调度目标是缩小CCT，使更多的coflow在deadline之前完成，同时还要防饿死。基于此Varys是一个抢占式的系统，使用接纳控制，满足deadline即可接纳，获得接纳的coflow不会被抢占也不会拒绝访问。SEBF满足缩小CCT，MADD能使更多是coflow在deadline之前完成，Varys设置两个时间间隔，T和σ，在T内进行调度，T内没有得到调度的流被当做新流在时间σ内调度，在σ期间不调度T内调度过的流。为了防饿死，就要牺牲一部分CCT。
### 4 
    Varys还注重增大网络利用率，使用回填，利用未分配的带宽，在实际操作中实现较难。Varys设计是基于预先知道coflow的信息，在实际应用中也较难实现
