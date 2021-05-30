### tcc-transaction是什么
tcc-transaction 是一款开源的微服务架构下的TCC型分布式事务解决方案，致力于提供高性能和简单易用的分布式事务服务。致力于为用户打造一站式的分布式解决方案。

TCC 业务由一个主业务服务和若干个从业务服务组成，主业务服务发起并完成整个业务活动，TCC 模式要求从服务提供三个接口：Try、Confirm、Cancel。
![tcc业务架构图](http://mmbiz.qpic.cn/mmbiz_jpg/LaW7jDBKBg3iblz5uL5tnnUknLawF7My3F9SUCAp1yibLaejrhIgRqibuXicqN4jU0Zn9eg67sgugYIiaQw0d7LgIMA/640?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)

Try: 尝试执行业务

完成所有业务检查（一致性）

预留必须业务资源（准隔离性）

Confirm: 确认执行业务

真正执行业务

不作任何业务检查

只使用Try阶段预留的业务资源

Confirm操作满足幂等性

Cancel: 取消执行业务

释放Try阶段预留的业务资源

Cancel操作满足幂等性

整个 TCC 业务分成两个阶段完成。

![TCC业务流程图](http://mmbiz.qpic.cn/mmbiz_jpg/LaW7jDBKBg3iblz5uL5tnnUknLawF7My3gfKcdGYUVfbqgyrVs3iaibxKBKARjxppZTEfpBO0eAZZGv1rLHPwiajDQ/640?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)


第一阶段：主业务服务分别调用所有从业务的 try 操作，并在活动管理器中登记所有从业务服务。当所有从业务服务的 try 操作都调用成功或者某个从业务服务的 try 操作失败，进入第二阶段。

第二阶段：活动管理器根据第一阶段的执行结果来执行 confirm 或 cancel 操作。

如果第一阶段所有 try 操作都成功，则活动管理器调用所有从业务活动的 confirm操作。否则调用所有从业务服务的 cancel 操作。

需要注意的是第二阶段 confirm 或 cancel 操作本身也是满足最终一致性的过程，在调用 confirm 或 cancel 的时候也可能因为某种原因（比如网络）导致调用失败，所以需要活动管理支持重试的能力，同时这也就要求 confirm 和 cancel 操作具有幂等性。