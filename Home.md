## Como criar uma aplicação para conversar com a API do Sage One Brasil

É necessário ter uma conta no [github](https://github.com), e registrar ao menos uma aplicação junto à [API do Sage One](https://developers.sageone.com/).

Uma vez atendidos estes requisitos, siga o procedimento abaixo:

1. Acesse sua conta do [github](https://github.com);

2. Acesse a URL da [API do Sage One](https://developers.sageone.com/);

  - É necessario que você aceite que [developers.sageone.com](https://developers.sageone.com/) acesse algumas informações de sua conta do github.

3. Depois de permitir o acesso, o navegador redireciona para uma tela como esta:
![Passo 1](https://github.com/cenize/sageone_br_nfe_documentacao_api/raw/master/imagens/passo1.png)

4. No campo intitulado `Registered Applications`, clique no botão `Register an app`:
![Passo 2](https://github.com/cenize/sageone_br_nfe_documentacao_api/raw/master/imagens/passo2.png)

5. Aceite os termos de uso:
![Passo 3](https://github.com/cenize/sageone_br_nfe_documentacao_api/raw/master/imagens/passo3.png)

6. Repita o passo 4 (clicando em `Register an app`):

    ![Passo 2](https://github.com/cenize/sageone_br_nfe_documentacao_api/raw/master/imagens/passo2.png)

7. Preencha o formulário com informações referentes à aplicação a ser cadastrada:
![Passo 4](https://github.com/cenize/sageone_br_nfe_documentacao_api/raw/master/imagens/passo4.png)

  - Favor notar o que campo `Callback URL` é de preenchimento obrigatório;
  - Este campo pode conter uma URL qualquer, desde que a mesma comece com `https`.
    Caso a aplicação sendo cadastrada possua uma URL capaz de tratar o retorno, tal URL poderá ser informada.

8. Clique no botão `Register Application`;

9. O navegador vai redirecionar para a página listando as aplicações disponíveis:
![Passo 5](https://github.com/cenize/sageone_br_nfe_documentacao_api/raw/master/imagens/passo5.png)

10. Todas as aplicações que estiverem sendo mostradas nesta página serão reconhecidas pela [API do Sage One](https://developers.sageone.com/).

11. Ao clicar na aplicação, uma página com informações detalhadas da mesma será carregada. Dentre essas informações destacam-se: `client_id`, `client_secret` e `signing_secret`, que são os dados que a aplicação deve informar à API afim de autenticar-se:
![Passo 6](https://github.com/cenize/sageone_br_nfe_documentacao_api/raw/master/imagens/passo6.png)

#  **`ATENÇÃO: Esses dados são altamente sigilosos! Proteja-os da melhor maneira possível!`**


***


## Permitindo que uma conta Sage One seja acessível pela aplicação recém cadastrada

Para tanto, é necessário utilizar uma biblioteca de autenticação. Através desta biblioteca é possível gerar
uma URL de autorização, responsável por gerar um código de acesso para que a aplicação possa manipular a conta
Sage One através da API.


A documentação oficial da API pode ser encontrada em:
 - https://developers.sageone.com/docs/en/v1

As seções mais relevantes são `Authentication`, `Signing your requests`, `Making an API call` e `Code Samples`, conforme pode ser observado na seguinte imagem:

![Seções Relevantes](https://github.com/cenize/sageone_br_nfe_documentacao_api/raw/master/imagens/secoes_relevantes_do_menu_da_api.png)


Temos uma biblioteca de acesso escrita em ruby. Você pode usa-la se quiser. Ela pode ser encontrada neste link:
 - https://github.com/Sage/sageone_api_ruby_sdk


Seguem ainda alguns exemplos de aplicações que conversam com a [API do Sage One](https://developers.sageone.com/) podem ser encontrados nos seguintes links:

Ruby:
 - https://github.com/Sage/sageone_api_ruby_sample

PHP:
 - https://github.com/Sage/sageone_api_php_sample

Java:
 - https://github.com/Sage/sageone_api_java_sample

C#:
 - https://github.com/Sage/sageone_api_csharp_sample



Depois que sua aplicação estiver pronta, é necessário que ela forneça uma URL para habilitar
uma conexão com o Sage One. Por exemplo:

`https://app.br.sageone.com/oauth2/auth?client_id=aaaaaaaaaaaaaaaaeeee&redirect_uri=https%3A%2F%2Fdevs.s1.br%2Fcallback&response_type=code`

De posse de uma URL como esta, fornecida pela aplicação recém registrada, é necessário acessar a conta do Sage One que será manipulada pela aplicação. Depois de ter logado na conta Sage One que será manipulada pela aplicação, deve-se inserir a URL na barra de endereços, e uma página semelhante a esta:

![Passo 7](https://github.com/cenize/sageone_br_nfe_documentacao_api/raw/master/imagens/passo7.png)

deverá aparecer na tela, pedido ao usuário para permitir que a aplicação em questão acesse a conta Sage One.

###**Este passo é muito importante, pois garante que o cliente está ciente de que sua conta Sage One será acessada por uma aplicação devidamente registrada junto à API. É através deste procedimento que o cliente expressa seu consentimento com o acesso à sua conta por uma aplicação. Isso é um requisito fundamental para os padrões de segurança da Sage.**

Ao permitir este acesso, a aplicação registrada em https://developers.sageone.com/ e autorizada através da URL citada acima, será capaz de manipular a conta Sage One associada, emitindo notas, cadastrando produtos, clientes, etc. Para mais detalhes das operações suportadas atualmente pela API do Sage One Brasil, utilize as páginas ao lado.