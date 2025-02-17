A customização do CKAN é feita pela adição de pacotes Python que extendem as funcionalidades básicas da aplicação.


## Extensões

### Extensões Implementadas

1. [Scheming](https://github.com/ckan/ckanext-scheming)

Permite configurar esquemas de metadados personalizados para datasets, recursos e organizações no CKAN. No contexto do projeto, ela viabiliza a criação de um modelo de metadados customizado além dos metadados de grupos e tags disponíveis na versão nativa.

2. [Spatial](https://github.com/ckan/ckanext-spatial)

Adiciona funcionalidades geoespaciais ao CKAN, incluindo suporte a metadados no formato ISO 19139 e integração com serviços como GeoServer e CSW. No projeto, ela possibilita a criação de metadados e validadores 'geoespaciais' a nível de recursos - ex. dado em geojson - além de permitir a indexação no backend para filtros geoespaciais no front-end e na API no CKAN.

3. [Geoview](https://github.com/ckan/ckanext-geoview)

Viabiliza a visualização de recursos geoespaciais diretamente na interface do CKAN, como shapefiles e GeoJSON, através de visualizadores integrados. Ela possibilita que os usuários explorem pré visualizações das camadas de dados sem precisar sair do ambiente CKAN.

4. [Pdfview](https://github.com/ckan/ckanext-pdfview)

A extensão Pdfview adiciona um visualizador de PDFs embutido ao CKAN, permitindo a visualização de documentos diretamente na interface web. No projeto, ela é útil para apresentar manuais e outros documentos metodológicos em formato PDF associados aos datasets, eliminando a necessidade de download para consulta. 

### Extensões mapeadas

1. [Cloudstorage](https://github.com/TkTech/ckanext-cloudstorage)
A Cloudstorage integra o CKAN a serviços de armazenamento em nuvem, como Amazon S3 e Google Cloud Storage. No projeto, será utilizada para linkar dados do MinIO diretamente com o CKAN.

2. [Extractor](https://github.com/stadt-karlsruhe/ckanext-extractor) 
Indexa descrições (conteúdo) dos datasets e recursos no Solr permitindo a busca para além dos metadados.


## Extensões customizadas

1. ckanext-codata

A ckanext-codata é uma extensão desenvolvida especificamente para os CKANs da SEPEP-PMSP. No projeto, ela desempenha um papel duplo: primeiro, ao abrigar validadores de metadados alinhados ao modelo customizado implementado, garantindo a consistência e a qualidade das informações inseridas; e, segundo, ao permitir a customização do front-end do CKAN para melhorias futuras dos portais.
