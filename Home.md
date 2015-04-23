Welcome to the CxfAjaxDemo wiki!


Esta e' uma aplicação em dois módulos, NetShoes (WebService) e NetShoesModulo (ORM)

A aplicação e' apenas uma demonstração da utilização de apache CxF usado para criar serviços web nos protocolos SOAP e JSON.

A pasta Client contem uma pagina para acesso ao serviços json:
  index.html 
  /js/ajaxFunctions.js
  /js/jquery-1.11.0.min.js


A pasta Database contem o banco de dados de CEP - desatualizado... of course.. 
a ordem de importação deve ser :
 1 - CEP-ESQUEMA.sql
 2 - ESTADO.sql
 3 - Cidade.sql
 4 - Bairro.sql
 5 - CEP-DADOS.sql


Building:
    Maven 3.2.5

Arquitetura :
    Hibernate 4.0.1.Final, 
    Spring 3.0.5, 
    CxF 2.7.13

Data Base:
    PostgreSQL 9.4.0

Servidor de Aplicação:
    GlassFish 4

OS:
   Ubuntu 14 - 64 bits

IDE:
   NetBeans 8.0.2

    