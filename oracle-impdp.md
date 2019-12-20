### 查看数据库信息 
- sqlplus / as sysdba
- show con_name
- show pdbs
- SELECT directory_name, directory_path FROM dba_directories


### 查询表空间
select tablespace_name,file_id,file_name,round(bytes/(1024*1024),0) total_space from dba_data_files;
select tablespace_name,file_id,round(bytes/(1024*1024),0) total_space from dba_data_files;
select tablespace_name,file_name,round(bytes/(1024*1024),0) total_space from dba_data_files;

create tablespace SDATA datafile '+DATA/DB1205_BOM1GJ/98F2BF3D2E590C53E0530300000AA88C/DATAFILE/SDATA.dbf' size 1000G ;

### Reference Link
- https://oracle-base.com/articles/10g/oracle-data-pump-10g