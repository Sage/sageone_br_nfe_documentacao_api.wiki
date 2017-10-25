# Listar Produtos

`GET /notafiscal/v1/products.sdata`

Retorna uma lista de produtos, ordenados em páginas contendo 20 ítens.

Exemplo de retorno:
```javascript
    {
      "$totalResults": 1,
      "$startIndex": 0,
      "$itemsPerPage": 20,
      "$resources": [
        {
          "id" => 1, 
          "name" => 'Product name', 
          "barcode" => '1234543', 
          "ipi_tax_rate" => 4.76, 
          "pis_tax_rate" => 7.34, 
          "icms_tax_rate" => 2.34, 
          "cofins_tax_rate" => 4.23, 
          "code" => 546, 
          "state_tax_rule_id" => 5, 
          "unit" => 'un', 
          "price_cents" => 16.99343, 
          "ipi_cst" => '10', 
          "icms_cst" => '20', 
          "pis_cst" => '30', 
          "cofins_cst" => '40', 
          "created_at" => '2015-12-02T16:53:15-02:00', 
          "updated_at" => '2015-12-02T16:53:15-02:00', 
          "ncm" => '1845697', 
        },
        {...}
      ]
    }
```
## Buscar a próxima página

Para obter a próxima página, você pode enviar o índice da primeira ocorrência:

`GET /notafiscal/api/v1/products&startIndex=20`


## Filtrar os produtos atualizados recentemente

Você pode filtrar somente produtos atualizados a partir de uma data específica:

`GET /notafiscal/api/v1/products.sdata&updated_after=2015-12-02T16:53:15-02:00`

## Filtrar produtos por Categorias de ICMS

Você pode obter uma lista de produtos que usam uma Categoria específica de ICMS:

`GET /notafiscal/api/v1/products.sdata&state_tax_rule_ids=1,5,34,65`