hi~!
http://www.cnblogs.com/kingcat/archive/2011/12/23/2299823.html
@@TranCount
ROLLBACK TRAN

创建window service——http://www.cnblogs.com/xiaopin/archive/2011/11/09/2242180.html

lock和using (TransactionScope transcation = new TransactionScope(TransactionScopeOption.Required, new TransactionOptions() { IsolationLevel = System.Transactions.IsolationLevel.ReadCommitted }))
                    {transcation.Complete();
                    }的区别