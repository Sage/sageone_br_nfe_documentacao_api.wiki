# Buscar todas as categorias de ICMS
Retorna uma lista de parâmetros de Categorias de ICMS paginada.

`GET /notafiscal/api/v1/state_tax_rule_params.sdata`

Retorna:
```javascript
    {
      "$totalResults": 1,
      "$startIndex": 0,
      "$itemsPerPage": 20,
      "$resources": [
        {
          "id" => 1,
          "state_tax_rule_id" => 2,
          "destination_ufs" => 'SP',
          "contributor_cst" => '10',
          "contributor_base_calculation_reduction" => 50,
          "contributor_tax_rate" => 3.56,
          "contributor_credit_tax_rate" => 2.56,
          "contributor_notes" => 'notes...',
          "contributor_cest" => '1234543',
          "not_contributor_cst" => '10',
          "not_contributor_base_calculation_reduction" => 50,
          "not_contributor_tax_rate" => 3.56,
          "not_contributor_credit_tax_rate" => 2.56,
          "not_contributor_notes" => 'notes...',
          "not_contributor_cest" => '1234543'
        },
        {...}
      ]
    }
```
## Buscar a próxima página

Para obter a próxima página, você pode enviar o índice da primeira ocorrência:

`GET /notafiscal/api/v1/state_tax_rule_params.sdata&startIndex=20`

## Filtrar categorias atualizadas recentemente

Você pode filtrar somente registros atualizados depois de uma data específica.

`GET /notafiscal/api/v1/state_tax_rule_params.sdata&updated_after=2015-12-02T16:53:15-02:00`

# Buscar Categoria para um Estado específico

Com esta URL você pode obter as categorias para um estado específico

`GET /state_tax_rules/:id/param/:uf.sdata`
onde:
* **:id** = A ID da Categoria de ICMS
* **:uf** = O Estado que deseja procurar, como `SP`

Retorna:
```javascript
    {
      "id" => 1,
      "state_tax_rule_id" => 2,
      "destination_ufs" => 'SP',
      "contributor_cst" => '10',
      "contributor_base_calculation_reduction" => 50,
      "contributor_tax_rate" => 3.56,
      "contributor_credit_tax_rate" => 2.56,
      "contributor_notes" => 'notes...',
      "contributor_cest" => '1234543',
      "not_contributor_cst" => '10',
      "not_contributor_base_calculation_reduction" => 50,
      "not_contributor_tax_rate" => 3.56,
      "not_contributor_credit_tax_rate" => 2.56,
      "not_contributor_notes" => 'notes...',
      "not_contributor_cest" => '1234543'
    }
```