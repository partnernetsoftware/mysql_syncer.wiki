注意：

* 不太合适在不能关闭会话BINLOG(set sql_log_bin=0)的情景下做双向或多向同步 （特别是当时区出现问题时有可能导致循环binlog？）
* 适合单向同步，双向同步时注意如果有trigger影响时也可能是非常大的问题

TODO：

```
把纯mysqlbinlog8 命令和相关js打包后进行dockerize，
之后就可以一键部署，用环境变量 SRC_*、TGT_*、WRK_*，其中 WRK_是工作库，快速把收集的BIN写入然后进行SYNC
WRK_KEEP默认 7天，就是只保留7天的工作缓存表...
WRK_ALARM_URL 失败时往这个URL写入错误信息
WRK_RETRY默认5分钟给网管有时间同步schema
* schema的变更需要手工，schema会导致upsert不一定成功？这时系统应该发预警并在5分钟后重试（给人员安排做好手工schema 调整）

```