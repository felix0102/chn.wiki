### 查看session：
>select * from v$session where username is not null

>select username,count(username) from v$session where username is not null group by username
### 当前连接数：
>select count(*) from v$process
### 查看数据库允许的最大连接数：
>select value from v$parameter where name = 'processes'
### 查看当前并发连接数 
>Select count(*) from v$session where status='ACTIVE'　

### 获得需要kill session的信息(使用V$SESSION 和 GV$SESSION视图)
```
SET LINESIZE 180
COLUMN spid FORMAT A10
COLUMN username FORMAT A10
COLUMN program FORMAT A40;


SELECT s.inst_id,
s.sid,
s.serial#,
p.spid,
s.username,
s.program,
s.paddr,
s.STATUS FROM gv$session s
JOIN gv$process p ON p.addr = s.paddr AND p.inst_id = s.inst_id and s.username='FELIX'
WHERE s.type != 'BACKGROUND';
```


Select count(*) from v$session where status='ACTIVE'　


begin
    rdsadmin.rdsadmin_util.kill(
        sid    => 748, 
        serial => 30576);
end;
/


SELECT s.inst_id,
       s.sid,
       s.serial#,
       --s.sql_id,
       p.spid,
       s.username,
       s.program
FROM   gv$session s
       JOIN gv$process p ON p.addr = s.paddr AND p.inst_id = s.inst_id
WHERE  s.type != 'BACKGROUND';





### 从V$SQLAREA中查询最占用资源的查询

select b.username username,a.disk_reads reads,
a.executions exec,a.disk_reads/decode(a.executions,0,1,a.executions) rds_exec_ratio,
a.sql_text Statement
from v$sqlarea a,dba_users b
where a.parsing_user_id=b.user_id
and a.disk_reads > 100000
order by a.disk_reads desc;

用buffer_gets列来替换disk_reads列可以得到占用最多内存的sql语句的相关信息。
V$SQL是内存共享SQL区域中已经解析的SQL语句。
### 列出使用频率最高的5个查询

select sql_text,executions
from (select sql_text,executions,
rank() over
(order by executions desc) exec_rank
from v$sql)
where exec_rank <=5;
### 消耗磁盘读取最多的sql top5

select disk_reads,sql_text
from (select sql_text,disk_reads,
dense_rank() over
(order by disk_reads desc) disk_reads_rank
from v$sql)
where disk_reads_rank <=5;

### 找出需要大量缓冲读取（逻辑读）操作的查询

select buffer_gets,sql_text
from (select sql_text,buffer_gets,
dense_rank() over
(order by buffer_gets desc) buffer_gets_rank
from v$sql)
where buffer_gets_rank<=5;
