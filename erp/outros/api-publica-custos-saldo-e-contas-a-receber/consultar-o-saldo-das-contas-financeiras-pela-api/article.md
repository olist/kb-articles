# Consultar o saldo das contas financeiras pela API

## Pré-requisitos
- Token da conta para a autenticação Bearer (HTTP Bearer) exigida por **GET /caixa/saldos**.

## Importante
- Antes de enviar informações ou compartilhar o token, consulte as políticas e os termos dos terceiros. Compartilhar o token dá a eles acesso aos dados da conta pela API.

## Instruções
1. Acesse **Configurações > Configurações ERP > Geral > Token API**.

   ![Tela Token API com o campo Token, o texto de identificação da conta e o aviso de compartilhamento](screenshots/1.png)

2. Confira o campo **Token**. Ele é o identificador único da sua conta e permite operações nesta conta através das APIs.
3. Clique em **gerar token API** se a conta ainda não tiver token.
4. Na tela **Token API**, acesse **Ajuda > Central de Suporte**.
5. Abra o artigo **Aplicativos API V3 - Configurações e Utilização**.
6. Acesse o link **documentação** para abrir a documentação da API v3.
7. Localize a operação **GET /caixa/saldos** (**Listar saldos das contas financeiras**). A descrição informa os mesmos totais por conta da tela do Caixa.

   ![Operação GET /caixa/saldos com os totais da tela do Caixa e os parâmetros de período](screenshots/3.png)

8. Autentique a chamada com Bearer (HTTP Bearer), usando o token da conta.

#### Período

**dataInicial** e **dataFinal** são opcionais, mas precisam ir juntas. A descrição de **dataInicial** exige **dataFinal**, e a de **dataFinal** exige **dataInicial**.

- **dataInicial**: exemplo 2024-01-01.
- **dataFinal**: exemplo 2024-01-31.

Sem as duas datas, cada item traz **id**, **descricao** e **saldoAtual** (saldo na data de hoje).

Com as duas datas, o item traz **periodo**, com **saldoInicial** (saldo no dia anterior à data inicial), **entradas**, **saidas** e **saldoFinal** (saldo na data final).

#### Filtros opcionais

- **idContaFinanceira**: número inteiro. Exemplo: 3.
- **descricao**: pesquisa pela descrição da conta.
- **situacao**: informe **A** para Ativa ou **I** para Inativa.
- **orderBy**: informe **asc** para Crescente ou **desc** para Decrescente.
- **limit**: quantidade de itens. Sem esse parâmetro, a documentação usa 100.
- **offset**: início da página. Sem esse parâmetro, a documentação usa 0.

9. Envie **GET /caixa/saldos**. A resposta documentada é 200, com **itens** e **paginacao**. Cada item traz o saldo atual e, quando você envia as duas datas, o objeto **periodo**.

## Informações adicionais
### O saldo não vem na listagem de contas financeiras

**GET /contas-financeiras** lista contas com **id** e **descricao** e aceita os filtros **descricao**, **situacao**, **orderBy**, **limit** e **offset**. Essa listagem não traz saldo. O saldo atual e o saldo do período vêm de **GET /caixa/saldos**.
