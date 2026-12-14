# Atualizar custos de produtos em massa pela API

Para atualizar custos de produtos em massa, inclua os registros de custo pela API v3 do ERP da Olist. Você pode incluir custos de produtos distintos em uma chamada ou incluir o mesmo custo em todas as variações de um produto.

## Pré-requisitos
- Autenticação Bearer (HTTP Bearer) nas chamadas.
- Identificador do produto (**idProduto**).
- Preço de custo (**precoCusto**) e custo médio (**custoMedio**) do lançamento.

Para incluir custos pela API, é preciso a mesma permissão usada para custos do produto. Se você não tiver esse acesso, peça ao administrador da conta.

## Importante
- Não compartilhe o **Token** com terceiros: isso dá acesso aos dados da conta pela API. Consulte as políticas e os termos desses terceiros antes de enviar informações ou compartilhar o token.

## Instruções
### Incluir custos de produtos distintos

1. Acesse **Configurações > Configurações ERP > Geral > Token API**.
2. Acesse **Ajuda > Central de Suporte**.
3. Abra o artigo **Aplicativos API V3 - Configurações e Utilização**.
4. Acesse o link **documentação**.
5. Localize a operação **POST /produtos/custos**.
6. Preencha o corpo com um array JSON no modelo **IncluirCustosProdutosRequestModel**, usando um item para cada produto.

#### Campos obrigatórios

- **idProduto**: identificador inteiro do produto. Exemplo: 501.
- **precoCusto**: preço de custo, número decimal. Exemplo: 12.50.
- **custoMedio**: custo médio, número decimal. Exemplo: 11.80.

#### Campos opcionais

- **data**: data do custo. Exemplo: 2026-10-27.
- **saldoAtual**: saldo atual do custo, número decimal. Exemplo: 10.
- **saldoAnterior**: saldo anterior do custo, número decimal. Exemplo: 8.
- **impostosRecuperaveis**: impostos recuperáveis, número decimal. Exemplo: 1.20.
- **precoVenda**: preço de venda, número decimal. Exemplo: 29.90.

7. Envie **POST /produtos/custos** com autenticação Bearer. A resposta de sucesso é 201.

### Incluir o mesmo custo em todas as variações

1. Acesse **Configurações > Configurações ERP > Geral > Token API**.
2. Acesse **Ajuda > Central de Suporte**.
3. Abra o artigo **Aplicativos API V3 - Configurações e Utilização**.
4. Acesse o link **documentação**.
5. Localize a operação **POST /produtos/{idProduto}/variacoes/custos**.
6. Substitua **idProduto** no caminho pelo identificador do produto.
7. Preencha o corpo com um objeto JSON no modelo **IncluirVariacoesCustoEmLoteRequestModel**, e não com um array.
   - **precoCusto**: preço de custo, número decimal, obrigatório. Exemplo: 12.50.
   - **custoMedio**: custo médio, número decimal, obrigatório. Exemplo: 11.80.
8. Envie **POST /produtos/{idProduto}/variacoes/custos** com autenticação Bearer. A resposta de sucesso é 201.

## Informações adicionais
- A atualização do produto não usa os modelos de custo.
- O preço do produto fica na rota **PUT /produtos/{idProduto}/preco**.
