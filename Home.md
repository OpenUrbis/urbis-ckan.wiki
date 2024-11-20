Sejá bem vindo a wiki do projeto ckan-codata!

## Introdução
Esta wiki tem 2 objetivos principais

1. Sistematizar e apresentar os processos de dados e metadados que serão desenvolvidos
2. Catálogo sobre as funcionalidades do CKAN e as extensões utilizadas no projeto


## Objetivos e Contexto do projeto

1. Objetivo geral do projeto

- Implementar 2 CKANs temáticos que servirão como hub de disponibilização de dados e metadados de projetos da prefeitura de São Paulo
	
2. Contexto

-  A Prefeitura de São Paulo está desenvolvendo aplicativos web voltados a facilitar o acesso da população a dados de controle urbanístico (como IPTU) e de saneamento. Esses aplicativos permitem consultas de dados tanto pela interface de usuário quanto por APIs, oferecendo uma experiência acessível para usuários finais.

- Contudo, as APIs dos aplicativos foram projetadas para consultas granulares e limitadas. O uso intensivo destes Endpoints poderia sobrecarregar as aplicações web, caso fossem empregadas para consultas e downloads em maior escala de forma recorrente.

- O CKAN foi escolhido como plataforma de referência para a publicação completa dos dados e metadados utilizados pelos aplicativos da prefeitura. O CKAN servirá para centralizar e divulgar tabelas e conjuntos de dados integrais, garantindo que as demandas de dados mais complexas e de maior volume sejam atendidas sem comprometer o desempenho dos aplicativos web.