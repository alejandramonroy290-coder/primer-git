create database mibasededatos;
use mibasededatos;
create table usuarios (
id int primary key auto_increment,
nombre varchar(100)
correo electronico varchar(100) unique, 
fecha registro DATE
); 
