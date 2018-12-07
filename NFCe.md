# Nota Fiscal de Consumidor Eletrônica

## Para criar um rascunho de uma NFCe

`POST /notafiscal/v1/nfces/new`

Com os seguintes parâmetros:

```javascript
'document' = 'ABC123'
'notes' = 'my nfe notes'
'expedited_at' = '2015-03-12T10:42:18-03:00' // ISO-8601 format
'nature' = 'new nature'
'carriage_modality' = '9'
'client[kind]' = 'organization' // person | organization
'client[name]' = 'Nome Fantasia'
'client[legal_name]' = 'Razao Social'
'client[cpf]' = '06087556990'
'client[cnpj]' = '15522500000160'
'client[email]' = 'email@server.com'
'client[telephone]' = 'myphone'
'client[blank_tax_number]' = false
'client[tax_number]' = '9471714027' // inscrição estadual
'client[tax_county]' = '15145102' // inscrição municipal
'client[icms_contributor]' = false
'client[address][postal_code]' = '82540000'
'client[address][street]' = 'Rua Ary Barroso'
'client[address][number]' = '1234'
'client[address][complement]' = 'Apto 20'
'client[address][neighborhood]' = 'Boa Vista' 
'client[address][city_ibge_code]' = '4106902'
'carrier[kind]' = 'organization' // person | organization
'carrier[name]' = 'Transportadora'
'carrier[cpf]' = '06087556990'
'carrier[cnpj]' = '15522500000160'
'carrier[tax_number]' = '9471714027' // inscrição estadual
'items[0][quantity]' = 1
'items[0][price]' = 15.43
'items[0][discount]' = 13.36
'items[0][product][code]' = 'CBA'
'items[0][product][name]' = 'odatropmI'
'items[0][product][unit]' = 'kg'
'items[0][product][barcode]' = '1234'
'items[0][product][price]' = 15.43
'items[1][quantity]' = 2
'items[1][price]' = 25.43
'items[1][discount]' = 23.36
'items[1][product][code]' = 'BBB'
'items[1][product][name]' = 'Segundo produto'
'items[1][product][unit]' = 'kg'
'items[1][product][barcode]' = '1234'
'items[1][product][price]' = 15.43
```

## Para emitir uma NFCe

Utilize os mesmos parâmetros, mas use esta URL:

`POST /notafiscal/v1/nfces/authorize`