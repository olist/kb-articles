# Filtrar contas a receber por CPF ou CNPJ pela API

Na API v3 do ERP da Olist (versão 3.1), você filtra as contas a receber pelo CPF ou CNPJ do cliente. O parâmetro **cpfCnpj** da operação **GET /contas-receber** pesquisa as contas pelo documento informado.

## Pré-requisitos
- Autenticação Bearer, identificada na documentação como **bearerAuth** (HTTP Bearer).
- CPF ou CNPJ do cliente que você quer pesquisar.

## Importante
- O filtro por CPF ou CNPJ está na API v3. A documentação não traz esse filtro na API v2.
- **GET /contas-receber** não tem o parâmetro **idContato**. Na documentação, **idContato** aparece em outras operações, como a pesquisa de contas a pagar, e não neste filtro.

## Instruções
1. Acesse **Configurações > Configurações ERP > Geral > Token API**.
2. Acesse o link **documentação** no artigo **Aplicativos API V3 - Configurações e Utilização**, em **Ajuda > Central de Suporte**.
3. Localize a operação **GET /contas-receber**, descrita como **Listar contas a receber**.
4. Informe o parâmetro opcional **cpfCnpj** com o CPF ou o CNPJ do cliente. Na documentação, a descrição é **Pesquisa por CPF ou CNPJ do cliente**.

   ![Operação GET /contas-receber com o parâmetro cpfCnpj](screenshots/4.png)

5. Chame **GET /contas-receber** com autenticação Bearer e o parâmetro **cpfCnpj**. A resposta documentada é 200, com itens e paginação. Sem **limit** e **offset**, os padrões são 100 e 0.

## Resultado
Em cada item, o objeto **cliente** pode trazer **cpfCnpj**, **nome** e outros dados de contato. A conta também pode trazer **valor**, **dataVencimento** e **saldo**.
