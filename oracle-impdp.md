### 查看数据库信息 
- sqlplus / as sysdba
- show con_name
- show pdbs
- SELECT directory_name, directory_path FROM dba_directories


### 查询表空间
- select tablespace_name,file_id,file_name,round(bytes/(1024*1024),0) total_space from dba_data_files;
- select tablespace_name,file_id,round(bytes/(1024*1024),0) total_space from dba_data_files;
- select tablespace_name,file_name,round(bytes/(1024*1024),0) total_space from dba_data_files;

### 新建表空间
- create tablespace SDATA datafile '+DATA/DB1205_BOM1GJ/98F2BF3D2E590C53E0530300000AA88C/DATAFILE/SDATA.dbf' size 1000G ;
- create BIGFILE  tablespace SDATA datafile 'SDATA.dbf' size 100G REUSE AUTOEXTEND ON NEXT 5G MAXSIZE 1500G;

- create temporary tablespace SDATATemp tempfile 'SDATAtemp01.dbf'  size 10G autoextend on next 2G maxsize 20G extent management local  ;

### 新建用户
- create user siebel identified by siebel default tablespace SDATA temporary tablespace SDATATemp;

- grant connect, resource to siebel;

### 删除用户
- drop user siebel;
- drop user siebel cascade;



### Reference Link
- https://oracle-base.com/articles/10g/oracle-data-pump-10g
- https://docs.oracle.com/database/121/SQLRF/statements_7003.htm