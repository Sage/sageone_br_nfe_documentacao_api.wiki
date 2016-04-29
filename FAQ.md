# Perguntas Frequentes

## Para quê posso usar a API do Sage One Brasil?

Hoje, você pode utilizar a API do Sage One Brasil para efetuar as seguintes operações:
- [Listar as **Categorias de ICMS** cadastradas na sua conta Sage One](https://github.com/Sage/sageone_br_nfe_documentacao_api/wiki/Categorias-de-ICMS)
- [Listar os **Clientes cadastrados** na sua conta Sage One](https://github.com/Sage/sageone_br_nfe_documentacao_api/wiki/Clientes)
- [Listar as **Configurações da sua Empresa**](https://github.com/Sage/sageone_br_nfe_documentacao_api/wiki/Minha-Empresa)
- [Listar os **Produtos cadastrados** na sua conta Sage One](https://github.com/Sage/sageone_br_nfe_documentacao_api/wiki/Produtos)
- [Emitir NFSes](https://github.com/Sage/sageone_br_nfe_documentacao_api/wiki/NFSe)
- [Emitir NFCes](https://github.com/Sage/sageone_br_nfe_documentacao_api/wiki/NFCe)\*
- [Emitir NFes](https://github.com/Sage/sageone_br_nfe_documentacao_api/wiki/NFe)\*


\* Conforme as configurações da sua empresa, você poderá enfrentar alguns erros ao emitir NFCes e NFes. Veja a seção de [[BUGs conhecidos|FAQ#bugs-conhecidos]] (abaixo).

Caso queira saber mais, visite as páginas listadas no menu localizado no canto superior direito desta página. Ali temos seções com informações específicas para cada uma das funcionalidades. O menu com estas funcionalidades se parece com esta imagem:

  ![Menu da Wiki](https://github.com/Sage/sageone_br_nfe_documentacao_api/blob/master/imagens/wiki_menu.png)
 
 _(imagem meramente ilustrativa)_

## BUGs conhecidos
Hoje, ao emitir uma NFe utilizando a API, você pode se deparar com o erro: `A Nota Fiscal deve ser Nova.`

Se isto acontecer, a nota ficará armazenada como rascunho no Sage One, e você poderá emiti-la utilizando o próprio navegador WEB. Este problema não deve persistir por muito tempo. Assim que estiver resolvido a presente documentação será atualizada.
***
Ao emitir uma NF, nem todos os campos do cliente são tratados pelo Sage One. Por exemplo, ao enviar dados sobre o endereço você poderá verificar que ao logar na sua conta Sage One através do navegador, o cadastro do cliente não ficou completo. Este problema está atualmente sob análise e deve ser corrigido em breve.
***

### As seguintes funcionalidades **NÃO** são suportadas atualmente pela API do Sage One Brasil
Abaixo estão listadas algumas das funcionalidades **ainda não implementadas** pela API do Sage One Brasil. Estamos cientes da necessidade de implementa-las, e elas serão incluídas em nosso fluxo de desenvolvimento conforme sua pertinência. Você pode nos ajudar a compreender melhor essas demandas enviando-nos comentários sobre o seu contexto e a sua necessidade abrindo uma [requisição de benfeitoria](https://github.com/Sage/sageone_br_nfe_documentacao_api/issues).


#### NFe
- Consulta de status;
- Cancelamento;
- Carta de Correção;

#### NFCe
- Consulta de status;
- Cancelamento;

#### NFSe
- Consulta de status;
- Cancelamento (somente para as Prefeituras que aceitam cancelamento por meios eletrônicos, claro);

#### DANFE
- Obtenção de uma DANFE em formato HTML de uma nota fiscal, seja ela de Produto, Serviço ou nota de Consumidor.

#### Cadastros
- Clientes;
- Produtos;
- Serviços;
- Transportadoras;
- Categorias de ICMS;
- Unidades de Medida;
- Naturezas de Operação;