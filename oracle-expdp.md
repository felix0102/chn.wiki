### expdp 导出

### 查询DATA_PUMP_DIR
- select * from dba_directories;
- /rdsdbdata/datapump

CREATE DIRECTORY dmpdir AS '/rdsdbdata/datapump'


DPUMP_DIR1
/rdsdbdata/userdirs/01

### 检查是否有写的权限
```
DECLARE
filehandle utl_file.file_type;begin
filehandle:= utl_file.fopen('DPUMP_DIR1','test.txt','w');
utl_file.put_line(filehandle,'test 1 write one.');
utl_file.put_line(filehandle,'你好!');
utl_file.fclose(filehandle);
end;
```
————————————————
版权声明：本文为CSDN博主「iqlife」的原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/java3344520/article/details/5260239



exec rdsadmin.rdsadmin_util.create_directory('dpump_dir1');


DECLARE
hdnl NUMBER;
BEGIN
hdnl:=DBMS_DATAPUMP.OPEN(operation=>'EXPORT',job_mode=>'SCHEMA');
DBMS_DATAPUMP.ADD_FILE(handle=>hdnl,filename=>'sample.dmp', directory=>'dpump_dir1');
DBMS_DATAPUMP.ADD_FILE(handle=>hdnl,filename=>'exp.log', directory =>'dpump_dir1');
DBMS_DATAPUMP.METADATA_FILTER(hdnl,'SCHEMA_EXPR','IN(''SCHEMA_1'')');
DBMS_DATAPUMP.START_JOB(hdnl);
END;
/ 

expdp felix/felix@13.228.121.188/ORACLE1 tables=S_AUDIT_ITEM_0 directory=dump_dir parallel=4 dumpfile=expdp_1.dmp,expdp_2.dmp,expdp_3.dmp,expdp_4.dmp logfile=expdp.log
```