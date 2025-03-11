## Definição de modelos de metadados

Um modelo de metadados é uma estrutura organizada que define as informações (ou atributos) necessárias para descrever datasets e recursos de maneira consistente e padronizada. No CKAN, os metadados desempenham um papel essencial na catalogação, organização e descoberta de dados, fornecendo informações detalhadas sobre o conteúdo, origem, contexto e características técnicas de datasets e seus respectivos recursos.

## Metadados e a taxonomia do CKAN
No CKAN, os metadados desempenham uma função central, permitindo que usuários naveguem, busquem e compreendam os datasets e recursos disponíveis.
Existem dois grandes grupos de metadados: metadados de Datasets e Metadados de Recurso

- Metadados de Datasets
Os metadados de datasets são atributos que descrevem o conjunto de dados como um todo. Ex. Título, Descrição, Organização, Licença, Tags, Grupos (...)

- Metadados de Recursos 
Os recursos no CKAN representam os arquivos ou links que contêm os dados reais associados a um dataset. Seus metadados complementam os metadados do dataset, fornecendo informações específicas sobre cada arquivo ou fonte de dados.


## O modelo de Metadados customizado

### Propriedades

- Customização de campos
As extensões Scheming e Spatial permitem a customização de metadados a nível de datasets e recursos, que serão indexados pelo Solr (backend) e permitirão a navegação pelos dados inseridos

> Com Scheming, podemos criar um metadado de 'Unidade Geográfica' a nível do dataset que pode aceitar valores como 'Distritos Administrativos de São Paulo', 'Lotes' (...)

> Com Spatial, podemos criar metadados de 'Projeção Cartográfica' e 'Bounding Box' a nível dos recursos, que podem, respectivamente, especificar valores como sistema de projeção (Ex. SIRGAS 2000) e a área geográfica abrangida pelo recurso.

-  Validação dos metadados preenchidos
No momento de criação de metadados de recursos e datasets, alguns campos terão validação de valores aceitos para assegurar a consistência no preenchimento e a catalogação em acordo com as definições estipuladas.


### Implementação em Detalhe
TODO: Descrever uso do ckanext-codata + scheming para sistema de validação
TODO: Descrever processos de registro dos metadados

O modelo de metadados customizados é feito usando a extensão [ckan-scheming](https://github.com/ckan/ckanext-scheming) que fornece um método que definir os schemas de datasets/recursos/groups usando YAML ou JSON.

O arquivo `ckan/ckan_dataset_schema.yaml` define os campos para datasets e recursos. Cada campo tem um `field_name`, `label` e outros campos como validadores.

O `field_name` é o nome do campo que será adicionado por exemplo na API do CKAN. Ao adicionar um campo é importante atualizar o módulo CKAN API no repositório `siiau`