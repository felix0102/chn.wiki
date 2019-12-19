### expdp 导出

### 查询DATA_PUMP_DIR
- select * from dba_directories;
- /rdsdbdata/datapump

CREATE DIRECTORY dmpdir AS '/rdsdbdata/datapump'

CREATE DIRECTORY dmpdir AS '/u01/dmpdir'

DPUMP_DIR1
/rdsdbdata/userdirs/01

### 检查是否有写的权限
```
DECLARE
filehandle utl_file.file_type;begin
filehandle:= utl_file.fopen('dmpdir','test.txt','w');
utl_file.put_line(filehandle,'test 1 write one.');
utl_file.put_line(filehandle,'你好!');
utl_file.fclose(filehandle);
end;
```

### 列出 DATA_PUMP_DIR 中的文件。
- select * from table(RDSADMIN.RDS_FILE_UTIL.LISTDIR('DATA_PUMP_DIR')) order by mtime;



### 目录权限错误
- 注意要有该目录，要有权限，不能有重复的文件，比如已经执行过一次了，下一次会出现错误。
- 注意大小写，ORACLE数据库尽量都用大写吧，免得麻烦。
```
ERROR at line 1:
ORA-39001: invalid argument value
ORA-06512: at "SYS.DBMS_SYS_ERROR", line 79
ORA-06512: at "SYS.DBMS_DATAPUMP", line 4932
ORA-06512: at "SYS.DBMS_DATAPUMP", line 5183
ORA-06512: at line 5

```

select name,phyrds,phywrts,readtim,writetim
      from v$filestat a,v$datafile b
     where a.file#=b.file#
     order by readtim desc;



exec rdsadmin.rdsadmin_util.create_directory('dpump_dir1');


DECLARE
hdnl NUMBER;
BEGIN
hdnl:=DBMS_DATAPUMP.OPEN(operation=>'EXPORT',job_mode=>'SCHEMA');
DBMS_DATAPUMP.ADD_FILE(handle=>hdnl,filename=>'sample.dmp', directory=>'DMPDIR');
DBMS_DATAPUMP.ADD_FILE(handle=>hdnl,filename=>'exp.log', directory =>'DMPDIR');
DBMS_DATAPUMP.METADATA_FILTER(hdnl,'SCHEMA_EXPR','IN(''SCHEMA_1'')');
DBMS_DATAPUMP.START_JOB(hdnl);
END;
/ 


DECLARE
hdnl NUMBER;
BEGIN
hdnl:=DBMS_DATAPUMP.OPEN(operation=>'EXPORT',job_mode=>'SCHEMA');
DBMS_DATAPUMP.ADD_FILE(handle=>hdnl,filename=>'sample.dmp', directory=>'DMPDIR');
END;





declare
  handle  number;
begin
  handle := dbms_datapump.open('EXPORT','SCHEMA');
  dbms_datapump.add_file(handle,'test1%U.dmp','DMPDIR');
  
end;


DECLARE
hdnl NUMBER;
BEGIN
hdnl:=DBMS_DATAPUMP.OPEN(operation=>'EXPORT',job_mode=>'SCHEMA');
DBMS_DATAPUMP.ADD_FILE(handle=>hdnl,filename=>'sample.dmp', directory=>'dmpdir');
DBMS_DATAPUMP.ADD_FILE(handle=>hdnl,filename=>'exp.log', directory =>'dmpdir');
DBMS_DATAPUMP.METADATA_FILTER(hdnl,'SCHEMA_EXPR','IN(''FELIX'')');
DBMS_DATAPUMP.START_JOB(hdnl);
END;




expdp felix/felix@13.228.121.188/ORACLE1 tables=S_AUDIT_ITEM_0 directory=dump_dir parallel=4 dumpfile=expdp_1.dmp,expdp_2.dmp,expdp_3.dmp,expdp_4.dmp logfile=expdp.log
```


expdp system/HaierHaier__123@152.67.7.169:1521/DB1205_bom1gj.subnet.vcn.oraclevcn.com directory=dmpdir dumpfile=d.dmp logfile=1.log  schemas=felix


### Reference Link
- https://docs.aws.amazon.com/zh_cn/AmazonRDS/latest/UserGuide/Oracle.Procedural.Importing.html#Oracle.Procedural.Importing.DataPump.Step7


