# Buscar todos os clientes
Retorna uma lista de clientes separada por páginas. Cada página contém 20 clientes:

`GET /notafiscal/v1/clients.sdata`

retorna:
```javascript
    {
      "$totalResults": 1,
      "$startIndex": 0,
      "$itemsPerPage": 20,
      "$resources": [
        {
          "kind" => "organization",
          "name" => "Nome Fantasia",
          "legal_name" => "Razao Social",
          "cnpj" => "15522500000160",
          "email" => "email@server.com",
          "telephone" => "myphone",
          "blank_tax_number" => false,
          "tax_number" => "9471714027", // inscrição estadual
          "tax_county" => "234324", // inscrição municipal,
          "icms_contributor" => false,
          "address" => {
            "postal_code" => "83030540",
            "street" => "R. Candido De Abreu",
            "number" => "1234",
            "complement" => "e",
            "neighborhood" => "Silveira Da Motta",
            "city_ibge_code" => 125506,
            "city_name" => "Curitiba",
            "uf" => "PR",
            "country_ibge_code" => "1058"
          }
        },
        {...}
      ]
    }
```
## Buscando a próxima página

Para obter a próxima página, você pode enviar o índice da primeira ocorrência:

`GET /notafiscal/api/v1/clients.sdata&startIndex=20`

## Filtrando Clientes atualizados recentemente

É possíbel filtrar clientes atualizados a partir de uma data específica.

`GET /notafiscal/api/v1/clients.sdata&updated_after=2015-12-02T16:53:15-02:00`
