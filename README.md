# -Criando-um-Dashboard-corporativo-com-integra-o-com-MySQL-e-Azure

Este repositório apresenta um projeto de Dashboard Corporativo que integra dados de um banco MariaDB com o Power BI, com foco na transformação e análise visual de informações de uma empresa. A ideia principal foi demonstrar como coletar dados de um banco de dados, tratá-los e criar um dashboard interativo para apoio à tomada de decisões.

---

##  Observação:

Foi utilizada a operação de mesclar consultas, pois foi necessário combinar dados de tabelas diferentes a partir de uma chave em comum.

---

## O que foi usado: 

- MariaDB (no lugar do MySQL)
- Conector ODBC 3.1 do MariaDB
- Azure (opcional) – ambiente para hospedar o banco de dados na nuvem
- Power BI Desktop – ferramenta de análise de dados e criação de dashboards

---

## O que foi feito:

- Verificação de cabeçalhos e tipos de dados  
- Conversão de valores monetários para o tipo **Double**  
- Identificação e tratamento de valores nulos  
- Análise de funcionários sem gerente (`Super_ssn`)  
- Verificação de departamentos sem gerente  
- Preenchimento de dados ausentes quando necessário  
- Verificação das horas dos projetos  
- Separação de colunas complexas  
- Mescla entre as tabelas **employee** e **department**  
- Remoção de colunas desnecessárias  
- Associação de colaboradores aos seus respectivos gerentes  
- Combinação de nome e sobrenome em uma única coluna  
- Criação de combinações únicas entre departamento e localização  
- Agrupamento de colaboradores por gerente  
- Limpeza final das tabelas   
