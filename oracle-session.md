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
JOIN gv$process p ON p.addr = s.paddr AND p.inst_id = s.inst_id
WHERE s.type != 'BACKGROUND';
```