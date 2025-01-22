1. Documentação oficial da [API](https://docs.ckan.org/en/2.11/api/) CKAN

A API do CKAN é uma interface RESTful com endpoints que permitem manejar todo o ciclo de vida dos metadados e dos dados na plataforma. Ela oferece endpoints para criar, atualizar, excluir e consultar conjuntos de dados, recursos, grupos, organizações e usuários. 

2. Exemplo simplificado de como adicionar conjuntos de dados no CKAN

- Para criar um **Conjunto de Dados** (CD) do CKAN com recursos (tabelas; documentos de texto...) algumas etapas anteriores são necessárias:
1. Criação de uma organização;
2. Criação de metadados de conjuntos: grupos e tags;

```py
#url provisória do CKAN
CKAN_BASE_URL = "https://20.42.118.40"

#chave de teste
API_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJNMmpKVGpnbnphSEFfT21DLW1Ld3FFVjhQWWdJM1dWclZOVTVaNW9ESW40IiwiaWF0IjoxNzM2MzM3OTgwfQ.DewgVW46oKCvzvWRbR60QD7_rBHHqdDUxCrZMmt-iP4"

headers = {
    "Authorization": API_KEY,
}

#endpoint para criar datasets
endpoint_conjunto = f"{CKAN_BASE_URL}/api/3/action/package_create"

#endpoint para criar recursos
endpoint_recurso = f"{CKAN_BASE_URL}/api/3/action/resource_create"
```

- Exemplo para criar o conjunto de dados 'plano-diretor'

1. Criar JSON com metadados do conjunto e fazer chamada post no endpoint de criação de conjuntos

```py
metadados_conjuntos = {
  "name": "plano-diretor",
  "title": "Plano Diretor do Município de São Paulo",
  "owner_org": "sepep-sgm",
  "notes": "",
  "tags": ["legislacao-urbanistica"],
  "groups": [{"name": "urbanistico"}]
 }

requests.post(endpoint_conjunto , json=metadados_conjuntos , headers=headers, verify=False)
```

2.  Criar JSON com metadados do recurso  e fazer chamada post no endpoint de criação de recursos

```py
metadados_recurso = {
  "package_id": "plano-diretor", 
  "name": "zeis-(pde)", 
  "description": "", 
  "format": "GeoJSON"
}

arquivo = 'caminho-arquivo//endpoint-de-download'

requests.post(
     endpoint_recuso,
     data=metadados_recurso, 
     files=arquivo, 
     headers=headers,
     verify=False  
)
```


