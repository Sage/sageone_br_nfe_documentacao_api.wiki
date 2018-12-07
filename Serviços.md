# Listar Serviços

`GET /notafiscal/v1/services.sdata`

Retorna uma lista de serviços, ordenados em páginas contendo 20 ítens.

Exemplo de retorno:
```javascript
    {
      "$totalResults": 1,
      "$startIndex": 0,
      "$itemsPerPage": 20,
      "$resources": [
        {
          "id" => 1,
          "unique_code" => 1,
          "lc116_code" => 1.01,
          "city_tax_code" => 2,
          "description" => 'Service description',
          "unit" => 'un'
        },
        {...}
      ]
    }
```
## Buscar a próxima página

Para obter a próxima página, você pode enviar o índice da primeira ocorrência:

`GET /notafiscal/api/v1/services&startIndex=20`


## Filtrar os serviços atualizados recentemente

Você pode filtrar somente serviços atualizados a partir de uma data específica:

`GET /notafiscal/api/v1/services.sdata&updated_after=2015-12-02T16:53:15-02:00`

## Filtrar serviços por Categorias de ICMS

Você pode obter uma lista de serviços que usam uma categoria específica de ICMS:

`GET /notafiscal/api/v1/services.sdata&state_tax_rule_ids=1,5,34,65`