## Referências

1. [Demo](https://demo.ckan.org/pt_BR/) do ckan 
2. [Documentação Oficial](https://docs.ckan.org/en/2.11/user-guide.html)

## Taxonomia do CKAN
Por taxonomia entende-se a estrutura conceitual que regimenta o registro, gestão e compartilhamento dos dados inseridos no CKAN

1. Organizações
As organizações são unidades estruturais no CKAN que permitem agrupar datasets. A organização ocupa um papel central na gestão de dados e metadados inseridos no CKAN, a medida em que ccontrolam

2. Datasets
Os datasets são os conjuntos de dados principais no CKAN. Eles servem como contêineres para informações e metadados associados, que incluem descrição, licenças, e links para os dados propriamente ditos, armazenados como recursos.

3. Recursos
Recursos são as entidades que armazenam os dados reais em um dataset. Eles podem ser arquivos de formatos variados, links para APIs, ou outras formas de disponibilização de dados. Cada recurso pode ter seus próprios metadados, como formato, tamanho, ou descrição.

3.1 Visualizações de Recursos
Visualizações de recursos são representações gráficas ou tabulares dos dados contidos em um recurso. 

## Metadados

### Metadados de Datasets

1. Grupos
Os grupos permitem categorizar datasets em coleções temáticas ou organizacionais. Eles são úteis para organizar datasets relacionados e facilitar a busca e o acesso baseado em temas comuns.

2. Tags
Tags são palavras-chave associadas a datasets para facilitar a busca e a categorização. Elas são usadas como metadados para descrever o conteúdo do dataset de maneira mais detalhada e intuitiva.

### Metadados de Recursos
Existem metadados comuns a todos formatos de recursos - ex. última atualização; formato (csv,pdf...) - e metadados específicos a certas varidades - ex. geometria para formatos de dados geoespaciais (wkt, shp).

## Outras categorias

1. [Extensões](https://docs.ckan.org/en/2.11/extensions/tutorial.html)

Do ponto de vista técnico, extensões são módulos python que permitem a adição de novas funcionalidades à aplicação. Existem catálogos de extensões construidas pela comunidade: [lista](https://extensions.ckan.org) geral e [lista curada](https://github.com/ckan/awesome-ckan) pelos mantenedores do projeto
