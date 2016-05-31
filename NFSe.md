# Nota Fiscal de Serviço Eletrônica

## Para criar uma nova NFSe:

`POST /notafiscal/v1/rpss/new`

Parâmetros:

```javascript
{
  'emitted_at' = '2015-03-12T10:42:18-03:00' // ISO-8601 formar
  'client[kind]' = 'organization', // person | organization
  'client[name]' = 'Nome Fantasia'
  'client[legal_name]' = 'Razao Social'
  'client[cpf]' = '06087556990'
  'client[cnpj]' = '15522500000160'
  'client[email]' = 'email@server.com'
  'client[telephone]' = 'myphone'
  'client[tax_number]' = 'Inscrição Estadual'
  'client[address][postal_code]' = '82540000'
  'client[address][street]' = 'Rua Ary Barroso'
  'client[address][number]' = '1234'
  'client[address][complement]' = 'Apto 20'
  'client[address][neighborhood]' = 'Boa Vista' 
  'client[address][city_ibge_code]' = '4106902'
  'client[address][city_name]' = 'curitiba'
  'client[address][uf]' = 'PR'
  'service[unique_code]' = '1'
  'service[lc116_code]' = '1.01'
  'service[city_tax_code]' = '2'
  'service[description]' = 'asdfasdfasdf'
  'service[unit]' = 'un'
  'value' = 45.67
  'description' = 'lorem ipsum....'
  'iss_tax_rate' = 1.11
  'ir_tax_rate' = 2.22
  'csll_tax_rate' = 3.33
  'pis_tax_rate' = 4.44
  'cofins_tax_rate' = 5.55
  'inss_tax_rate' = 6.66
  'deductions' = 7.77
  'discount' = 8.88
  'iss_retained' = true
  'inss_retained' = true
  'ir_retained' = true
  'csll_retained' = true
  'pis_retained' = true
  'cofins_retained' = true
}
```

A resposta de uma requisição para criar uma RPS segue o formato:
```javascript
{
  "success"=>true, 
  "url"=>"http://app.br.sageone.com/notafiscal/rpss/998"
}
```
***

## Para criar e autorizar uma nova NFSe:

`POST /notafiscal/v1/rpss/authorize`

Parâmetros:

```javascript
{
  'emitted_at' = '2015-03-12T10:42:18-03:00' // ISO-8601 formar
  'client[kind]' = 'organization', // person | organization
  'client[name]' = 'Nome Fantasia'
  'client[legal_name]' = 'Razao Social'
  'client[cpf]' = '06087556990'
  'client[cnpj]' = '15522500000160'
  'client[email]' = 'email@server.com'
  'client[telephone]' = 'myphone'
  'client[tax_number]' = 'Inscrição Estadual'
  'client[address][postal_code]' = '82540000'
  'client[address][street]' = 'Rua Ary Barroso'
  'client[address][number]' = '1234'
  'client[address][complement]' = 'Apto 20'
  'client[address][neighborhood]' = 'Boa Vista' 
  'client[address][city_ibge_code]' = '4106902'
  'client[address][city_name]' = 'curitiba'
  'client[address][uf]' = 'PR'
  'service[unique_code]' = '1'
  'service[lc116_code]' = '1.01'
  'service[city_tax_code]' = '2'
  'service[description]' = 'asdfasdfasdf'
  'service[unit]' = 'un'
  'value' = 45.67
  'description' = 'lorem ipsum....'
  'iss_tax_rate' = 1.11
  'ir_tax_rate' = 2.22
  'csll_tax_rate' = 3.33
  'pis_tax_rate' = 4.44
  'cofins_tax_rate' = 5.55
  'inss_tax_rate' = 6.66
  'deductions' = 7.77
  'discount' = 8.88
  'iss_retained' = true
  'inss_retained' = true
  'ir_retained' = true
  'csll_retained' = true
  'pis_retained' = true
  'cofins_retained' = true
}
```


A resposta de uma requisição para criar e autorizar uma RPS segue o formato:
```javascript
{
  "success"=>true,
  "url"=>"http://app.br.sageone.com/notafiscal/rpss/999"
}
```

***

## Tratamento de erros

Quando erros ocorrem a resposta também é enviada no formato JSON. Como exemplo, um erro de autenticação gera a seguinte mensagem:
```javascript
{
  "error":"invalid_grant"
}
```

***

### NOTAS:
 - O campo `Regime Especial de Tributação` está sendo implementado;
 - Ainda não existe uma URL para consulta de status de uma RPS.