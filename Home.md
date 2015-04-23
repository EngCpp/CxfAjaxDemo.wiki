Welcome to the CxfAjaxDemo wiki!


Esta e' uma aplicação em dois módulos, NetShoes (WebService) e NetShoesModulo (ORM)

A aplicação e' apenas uma demonstração da utilização de apache CxF usado para criar serviços web nos protocolos SOAP e JSON.

A pasta Client contem uma pagina para acesso ao serviços json:<br>
  index.html<br> 
  /js/ajaxFunctions.js<br>
  /js/jquery-1.11.0.min.js<br>


A pasta Database contem o banco de dados de CEP - desatualizado... of course.. 
a ordem de importação deve ser :<br>
 1 - CEP-ESQUEMA.sql<br>
 2 - ESTADO.sql<br>
 3 - Cidade.sql<br>
 4 - Bairro.sql<br>
 5 - CEP-DADOS.sql<br>


Building:
    Maven 3.2.5

Arquitetura :
    Hibernate 4.0.1.Final,<br>
    Spring 3.0.5,<br> 
    CxF 2.7.13<br>

Data Base:
    PostgreSQL 9.4.0<br>

Servidor de Aplicação:
    GlassFish 4<br>

OS:
   Ubuntu 14 - 64 bits<br>

IDE:
   NetBeans 8.0.2<br>

    