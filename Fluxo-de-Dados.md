## O que é necessário para inserir um recurso no CKAN?

Bora pensar num arquivo Geojson com dados lotes do município de São Paulo. Para este recurso ser inserido no CKAN é obrigatório que ele seja relacionado a uma organização e a um dataset. Para tal, é necessário que uma organização e um dataset estejam previamente registrados no CKAN.


## Como o CKAN será alimentado?
*Supondo a existência de uma organização e um dataset*

### Em grandes linhas

- Preparação dos Metadados
Os responsáveis pelas pipelines preenchem um arquivo JSON (ou YAML) com os metadados do recurso, seguindo os campos e valores de metadados definidos na extensão ckanext-codata. 


- Extração e Processamento de Recursos
O Dagster consome os dados armazenados no bucket (MinIO), acessa a API do CKAN para criar ou atualizar os metadados do recurso e insere os dados correspondentes no CKAN.


### De forma específica
**TODO**


