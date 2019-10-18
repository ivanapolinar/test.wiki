# Crear una schema de BD

### Crear un tablespaces

create tablespace nombre_tablespace datafile 'nombre_tablespace.dat' size 50M autoextend on;

### Creacion de tablespace temporal

create temporary tablespace nombre_tablespace_temp tempfile 'nombre_tablespace_temp.dat' size 7M autoextend on;

### Creacion usuario relacionado al tablespace creado anteriormente

create user nombreusuario<br>
identified by elpassword<br>
default tablespace nombre_tablespace<br>
temporary tablespace nombre_tablespace_temp;<br>
   
### privilegios

grant create session to nombreusuario;<br>
grant create table to nombreusuario;<br>
grant unlimited tablespace to nombreusuario;  