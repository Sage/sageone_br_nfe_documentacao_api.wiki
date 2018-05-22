## Para criar um rascunho de uma NFe:

`POST /notafiscal/v1/nfes/new`

Com os seguintes parâmetros:

```javascript
'document' = 'ABC123'
'notes' = 'my nfe notes'
'expedited_at' = '2015-03-12T10:42:18-03:00' // ISO-8601 format
'nature' = 'new nature'
'carriage_modality' = '9'
'client[kind]' = 'organization', // person | organization
'client[name]' = 'Nome Fantasia'
'client[legal_name]' = 'Razao Social'
'client[cpf]' = '06087556990'
'client[cnpj]' = '15522500000160'
'client[email]' = 'email@server.com'
'client[telephone]' = 'myphone'
'client[blank_tax_number]' = false
'client[tax_number]' = '9471714027' // Inscrição Estadual
'client[tax_county]' = '15145102' // Inscrição Municipal
'client[address][postal_code]' = '82540000'
'client[address][street]' = 'Rua Ary Barroso'
'client[address][number]' = '1234'
'client[address][complement]' = 'Apto 20'
'client[address][neighborhood]' = 'Boa Vista' 
'client[address][city_ibge_code]' = '4106902'
'carrier[name]' = 'Transportadora'
'carrier[cnpj]' = '15522500000160'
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

## Para criar e emitir uma NFe

Utilize os mesmos parâmetros, mas use esta URL:

`POST /notafiscal/v1/nfes/authorize`

### BUGs conhecidos: 

A emissão de NFes contém uma falha causada por uma alteração recente no fluxo de execução, resultando na falta de assinatura de uma nota antes de ser enviada à SEFAZ. Este erro provavelmente ocorre também na emissão de NFCes.